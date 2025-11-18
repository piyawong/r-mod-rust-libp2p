# Gossipsub Peer Scoring Implementation Analysis
## rust-libp2p Project

### Executive Summary
The Gossipsub peer scoring system in rust-libp2p is a sophisticated mechanism for evaluating peer behavior and reputation within the protocol. It implements a multi-dimensional scoring model with both positive and negative scoring factors, decay mechanisms, and threshold-based peer filtering.

---

## 1. Location of Peer Scoring Logic Files

### Primary Files:
- **`/protocols/gossipsub/src/peer_score.rs`** (975 lines)
  - Core peer scoring implementation
  - Manages PeerScore state, statistics collection
  - Scoring calculations and report generation
  
- **`/protocols/gossipsub/src/peer_score/params.rs`** (410 lines)
  - Peer scoring parameters and configuration
  - Topic-specific scoring parameters
  - Score thresholds and validation logic
  - Decay factor calculations

- **`/protocols/gossipsub/src/behaviour.rs`** (3400+ lines)
  - Integration of peer scoring with protocol behavior
  - Applies scoring in message handling, mesh management
  - Triggers penalties and scoring updates

- **`/protocols/gossipsub/src/metrics.rs`** (760 lines)
  - Metrics collection for scoring penalties
  - Score histograms and monitoring

---

## 2. Current Scoring Parameters and Configuration

### Global Peer Score Parameters (PeerScoreParams - Default Values):

```rust
pub struct PeerScoreParams {
    // Topic-specific parameters
    pub topics: HashMap<TopicHash, TopicScoreParams>,
    
    // Aggregate topic score cap (limits positive contribution)
    pub topic_score_cap: f64,                          // Default: 3600.0
    
    // P5: Application-specific peer scoring
    pub app_specific_weight: f64,                      // Default: 10.0
    
    // P6: IP-colocation factor
    pub ip_colocation_factor_weight: f64,              // Default: -5.0 (NEGATIVE)
    pub ip_colocation_factor_threshold: f64,           // Default: 10.0
    pub ip_colocation_factor_whitelist: HashSet<IpAddr>, // Can whitelist IPs
    
    // P7: Behavioral pattern penalties
    pub behaviour_penalty_weight: f64,                 // Default: -10.0 (NEGATIVE)
    pub behaviour_penalty_threshold: f64,              // Default: 0.0
    pub behaviour_penalty_decay: f64,                  // Default: 0.2
    
    // Decay and retention
    pub decay_interval: Duration,                      // Default: 1 second
    pub decay_to_zero: f64,                            // Default: 0.1
    pub retain_score: Duration,                        // Default: 3600 seconds (1 hour)
    
    // Slow peer penalties
    pub slow_peer_weight: f64,                         // Default: -0.2
    pub slow_peer_threshold: f64,                      // Default: 0.0
    pub slow_peer_decay: f64,                          // Default: 0.2
}
```

### Score Thresholds (PeerScoreThresholds - Default Values):

```rust
pub struct PeerScoreThresholds {
    pub gossip_threshold: f64,                 // Default: -10.0
    pub publish_threshold: f64,                // Default: -50.0
    pub graylist_threshold: f64,               // Default: -80.0
    pub accept_px_threshold: f64,              // Default: 10.0
    pub opportunistic_graft_threshold: f64,    // Default: 20.0
}
```

**Threshold Interpretation:**
- **gossip_threshold (-10.0)**: Below this, peer is excluded from IHAVE/IWANT gossip
- **publish_threshold (-50.0)**: Below this, messages won't be published to peer
- **graylist_threshold (-80.0)**: Below this, peer is ignored completely
- **accept_px_threshold (10.0)**: Above this, peer can receive peer exchange info
- **opportunistic_graft_threshold (20.0)**: Median mesh score threshold for opportunistic grafting

### Topic-Specific Score Parameters (TopicScoreParams - Default Values):

```rust
pub struct TopicScoreParams {
    pub topic_weight: f64,                                  // Default: 0.5
    
    // P1: Time in mesh
    pub time_in_mesh_weight: f64,                          // Default: 1.0
    pub time_in_mesh_quantum: Duration,                    // Default: 1 millisecond
    pub time_in_mesh_cap: f64,                             // Default: 3600.0 (1 hour)
    
    // P2: First message deliveries
    pub first_message_deliveries_weight: f64,              // Default: 1.0
    pub first_message_deliveries_decay: f64,               // Default: 0.5
    pub first_message_deliveries_cap: f64,                 // Default: 2000.0
    
    // P3: Mesh message deliveries
    pub mesh_message_deliveries_weight: f64,               // Default: -1.0 (NEGATIVE)
    pub mesh_message_deliveries_decay: f64,                // Default: 0.5
    pub mesh_message_deliveries_cap: f64,                  // Default: 100.0
    pub mesh_message_deliveries_threshold: f64,            // Default: 20.0
    pub mesh_message_deliveries_window: Duration,          // Default: 10 milliseconds
    pub mesh_message_deliveries_activation: Duration,      // Default: 5 seconds
    
    // P3b: Sticky mesh propagation failures
    pub mesh_failure_penalty_weight: f64,                  // Default: -1.0 (NEGATIVE)
    pub mesh_failure_penalty_decay: f64,                   // Default: 0.5
    
    // P4: Invalid messages
    pub invalid_message_deliveries_weight: f64,            // Default: -1.0 (NEGATIVE)
    pub invalid_message_deliveries_decay: f64,             // Default: 0.3
}
```

---

## 3. How Peers Are Scored Based on Behavior

### Scoring Model Overview

The peer score is a weighted sum of multiple scoring parameters (P1-P7):

```
Total Score = (Topic-specific scores) + P5 + P6 + P7 + Slow Peer Penalty

Topic Score = P1 + P2 + P3/P3b + P4
```

### Seven Scoring Parameters Explained:

#### **P1: Time in Mesh (Positive)**
- **What it measures:** How long a peer has been in the mesh for a topic
- **Formula:** `value = mesh_time / time_in_mesh_quantum`, capped at `time_in_mesh_cap`
- **Score contribution:** `P1 * time_in_mesh_weight`
- **Purpose:** Reward stable, long-term mesh participants
- **Implementation:** Tracked in `TopicStats.mesh_status` with GRAFT/PRUNE events

#### **P2: First Message Deliveries (Positive)**
- **What it measures:** Number of unique messages peer delivered before others
- **Formula:** Counter capped at `first_message_deliveries_cap`
- **Decay:** Applied every heartbeat with `first_message_deliveries_decay`
- **Score contribution:** `P2 * first_message_deliveries_weight`
- **Purpose:** Reward peers that reliably originate/propagate novel messages
- **Implementation:** Incremented in `mark_first_message_delivery()`

#### **P3: Mesh Message Deliveries (Negative/Penalty)**
- **What it measures:** Whether peer delivers expected messages when in mesh
- **Threshold:** `mesh_message_deliveries_threshold` (default: 20 messages)
- **Activation:** Only after peer in mesh for `mesh_message_deliveries_activation` duration
- **Formula:** 
  - If delivered >= threshold: score = 0
  - If delivered < threshold: `deficit = threshold - delivered`, penalty = `deficit²`
- **Score contribution:** `-(penalty * mesh_message_deliveries_weight)`
- **Window:** Messages must be delivered within `mesh_message_deliveries_window` of validation
- **Purpose:** Penalize peers that don't propagate sufficient messages from mesh
- **Implementation:** Tracked in `TopicStats.mesh_message_deliveries` with validation timing

#### **P3b: Sticky Mesh Propagation Failures (Negative/Penalty)**
- **What it measures:** Accumulating penalty when peer leaves mesh with active P3 deficit
- **When applied:** When peer PRUNEs from topic with active mesh delivery penalty
- **Formula:** `deficit² * mesh_failure_penalty_weight`
- **Decay:** With `mesh_failure_penalty_decay`
- **Purpose:** Long-term penalty for repeated mesh performance failures
- **Implementation:** Sticky counter in `TopicStats.mesh_failure_penalty`

#### **P4: Invalid Messages (Negative/Penalty)**
- **What it measures:** Number of invalid/rejected messages peer forwarded
- **Formula:** `(invalid_count)² * invalid_message_deliveries_weight`
- **Decay:** With `invalid_message_deliveries_decay`
- **Purpose:** Penalize peers sending malicious or broken content
- **Implementation:** Incremented in `mark_invalid_message_delivery()`

#### **P5: Application-Specific Score (Custom)**
- **What it measures:** Application-defined peer reputation
- **How set:** Via `set_application_score(&peer_id, score)` method
- **Score contribution:** `application_score * app_specific_weight`
- **Purpose:** Allow applications to influence scoring based on domain-specific criteria
- **Implementation:** Manually managed by application code

#### **P6: IP Colocation Factor (Negative/Penalty)**
- **What it measures:** Multiple peers from same IP address
- **Threshold:** `ip_colocation_factor_threshold` (default: 10 peers)
- **Formula:** 
  - If peers_from_ip <= threshold: score = 0
  - If peers_from_ip > threshold: `surplus = peers_from_ip - threshold`, penalty = `surplus²`
- **Whitelist:** IPs in `ip_colocation_factor_whitelist` are excluded
- **Score contribution:** `-(penalty * ip_colocation_factor_weight)`
- **Purpose:** Prevent sybil attacks using multiple nodes from same IP
- **Implementation:** `peer_ips` HashMap tracking `IpAddr -> HashSet<PeerId>`

#### **P7: Behavioral Pattern Penalty (Negative/Penalty)**
- **What it measures:** Misbehavior like premature regrafting
- **Penalty triggers:**
  - Attempting GRAFT within prune backoff time: +1 penalty
  - Rapid regrafting (flood): +1 additional penalty
  - Not responding to IWANT requests (broken promises): +count penalties
- **Formula:** 
  - If penalty_counter > threshold: `excess = counter - threshold`, penaltyscore = `excess²`
- **Decay:** With `behaviour_penalty_decay`
- **Score contribution:** `-(penalty_score * behaviour_penalty_weight)`
- **Implementation:** `peer_stats.behaviour_penalty` counter

#### **Slow Peer Penalty (Negative)**
- **What it measures:** Peers too slow to consume messages
- **When applied:** When messages expire from memcache before peer processes them
- **Score contribution:** `slow_peer_penalty * slow_peer_weight` (if exceeds threshold)
- **Decay:** With `slow_peer_decay`
- **Implementation:** `peer_stats.slow_peer_penalty` counter

### Score Calculation Flow:

```rust
fn score_report(&self, peer_id: &PeerId) -> PeerScoreReport {
    1. Get peer statistics
    2. For each topic peer is in:
        a. Calculate P1 (time in mesh) + add to topic_score
        b. Calculate P2 (first message deliveries) + add to topic_score
        c. Calculate P3 (mesh delivery deficit as P3² if below threshold)
        d. Calculate P3b (sticky penalty)
        e. Calculate P4 (invalid messages as count²)
    3. Apply topic_weight multiplier
    4. Apply topic_score_cap limit
    5. Add P5 (application-specific)
    6. Apply P6 (IP colocation)
    7. Apply P7 (behavior penalty as excess²)
    8. Apply slow peer penalty
    9. Return final score + penalties list
}
```

---

## 4. Message Validation and Propagation Scoring

### Message Lifecycle and Scoring Points:

#### **Phase 1: Message Reception**
```
handle_raw_message()
├─ validate_message() → Tells peer_score message started validation
└─ duplicated_message() → If duplicate, calls peer_score.duplicated_message()
```

**Code Location:** `behaviour.rs:1810-1825`

#### **Phase 2: Message Validation**
When application calls `report_message_validation_result()`:

```
Accept:
├─ forward_msg() 
│  └─ peer_score.deliver_message() → P2/P3 rewards for source peer
└─ Score mesh peers that get message

Reject/Ignore:
├─ peer_score.reject_message() 
│  ├─ Mark invalid message delivery → P4 penalty
│  └─ Penalize all peers who forwarded it
└─ reject_reason determines if peer is penalized

ValidationError/SelfOrigin:
└─ peer_score.reject_invalid_message() → Immediate P4 penalty
```

**Code Location:** `behaviour.rs:800-866, 2690-2703`

### Scoring Events:

#### **1. First Message Delivery (P2 Reward)**
- **Trigger:** When peer is first to deliver valid message
- **Action:** `peer_score.deliver_message(peer, msg_id, topic)`
- **Tracking:** Message cache tracks first delivery per peer
- **Score impact:** +P2 (can reach 2000 points per topic cap)
- **Code:** `peer_score.rs:876-911` (mark_first_message_delivery)

#### **2. Mesh Message Delivery (P3 Tracking)**
- **Trigger:** Peer in mesh delivers message within window
- **Action:** Retroactively applied when message validates
- **Window:** `mesh_message_deliveries_window` (default: 10ms)
- **Activation:** Only after peer in mesh for `mesh_message_deliveries_activation` (default: 5s)
- **Score impact:** Counted toward threshold, quadratic penalty if insufficient
- **Code:** `peer_score.rs:915-966` (mark_duplicate_message_delivery)

#### **3. Invalid Message Penalty (P4)**
- **Trigger 1:** Message fails validation
  ```
  report_message_validation_result(Accept::Reject)
  └─ peer_score.reject_message(peer, msg_id, topic, ValidationFailed)
  ```
  
- **Trigger 2:** Peer sent message that was later invalidated
  ```
  Subsequent duplicates from other peers
  └─ Those peers also penalized
  ```

- **Trigger 3:** Self-originated or validation error
  ```
  reject_invalid_message() → Immediate +1 to invalid_message_deliveries
  ```

- **Score impact:** `-(invalid_count² * weight)` where weight default is -1.0
- **Code:** `peer_score.rs:694-750, 857-871`

#### **4. Duplicate Message Handling**
- **Action:** `peer_score.duplicated_message(peer, msg_id, topic)`
- **Effect:** 
  - If message Unknown: Track peer in delivery record
  - If message Valid: Count as delivery if within window
  - If message Invalid: Penalize with P4
  - If message Ignored: Do nothing
- **Code:** `peer_score.rs:753-802`

### Message Delivery Tracking Data Structure:

```rust
struct DeliveryRecord {
    status: DeliveryStatus,           // Unknown, Valid, Invalid, Ignored
    first_seen: Instant,              // When we first saw it
    peers: HashSet<PeerId>,           // Peers who sent us this message
}

enum DeliveryStatus {
    Unknown,                          // Validating
    Valid(Instant),                   // Validated time
    Invalid,                          // Failed validation
    Ignored,                          // Validator said ignore
}
```

**Cache Duration:** 120 seconds (TIME_CACHE_DURATION)

---

## 5. Penalty and Reward Mechanisms

### Reward Mechanisms (Positive Score Contributors):

#### **P1: Time in Mesh (Passive Reward)**
```rust
// Accumulates automatically as peer remains in mesh
// Formula: (mesh_time_seconds / time_in_mesh_quantum_ms) * weight
// Default: 1 millisecond quantum means ~1 point per millisecond (1000 points/sec)
// Capped at 3600 seconds = 3600 points max

graft(peer_id, topic) {
    mesh_status = MeshStatus::Active {
        graft_time: now(),
        mesh_time: 0,
    }
}

refresh_scores() {
    for each peer in mesh:
        mesh_time = now - graft_time
        // Accumulates to cap
}
```

#### **P2: First Message Deliveries (Active Reward)**
```rust
deliver_message(from, msg_id, topic) {
    mark_first_message_delivery(from, topic)
    // Increments counter, capped at 2000
    // Each message = +1 point (weighted by weight = 1.0)
    // Decays with factor 0.5 each second
    
    // Also counts for mesh peers:
    for peer in record.peers.iter() {
        mark_duplicate_message_delivery(peer, topic, None)
    }
}
```

#### **P5: Application-Specific Score**
```rust
// Manual application control
set_application_score(peer_id, score) {
    peer_stats.application_score = score
    // Applied with weight 10.0 by default
}
```

### Penalty Mechanisms (Negative Score Contributors):

#### **P3: Mesh Message Delivery Deficit (Quadratic)**
```rust
// Quadratic penalty if peer doesn't deliver minimum expected messages
deficit_penalty = max(0, (threshold - delivered)²) * weight

// Example: threshold=20, delivered=10
// deficit_penalty = (20-10)² = 100
// score -= 100 * (-1.0) = -100

// Activated only after peer in mesh > 5 seconds
// Window: Must count within 10ms of message validation
```

#### **P3b: Sticky Mesh Failure (Persistent)**
```rust
// Applied when peer pruned with active mesh delivery penalty
prune(peer_id, topic) {
    if mesh_message_deliveries_active && delivered < threshold:
        deficit = threshold - delivered
        mesh_failure_penalty += deficit²
    mesh_status = InActive
}

// This penalty persists and decays slowly (0.5 factor per second)
// So poorly performing mesh peers accumulate negative history
```

#### **P4: Invalid Messages (Quadratic)**
```rust
// Quadratic penalty for sending invalid content
invalid_penalty = invalid_message_count² * weight

// Example: 5 invalid messages
// invalid_penalty = 25 * (-1.0) = -25
// Decays slower (0.3 factor per second)
// Accumulates quickly for bad actors
```

#### **P6: IP Colocation (Sybil Protection - Quadratic)**
```rust
// Quadratic penalty for multiple nodes from same IP
if peers_from_ip > threshold (10):
    surplus = peers_from_ip - 10
    colocation_penalty = surplus² * weight
    
// Example: 15 peers from same IP
// surplus = 5, penalty = 25 * (-5.0) = -125
// Whitelist allows exceptions (e.g., for cloud deployments)
```

#### **P7: Behavioral Penalty (Quadratic + Counter)**
```rust
// Applied for protocol violations
add_penalty(peer_id, count) {
    peer_stats.behaviour_penalty += count as f64
}

// Then in score calculation:
if behaviour_penalty > threshold (0):
    excess = behaviour_penalty - 0
    behaviour_penalty_score = excess² * weight
    
// Example: 3 penalties
// excess = 3, score = 9 * (-10.0) = -90

// Triggers:
// 1. GRAFT before backoff expires: +1
// 2. Rapid regraft (flood threshold): +1 more
// 3. Broken IWANT promise: +count per broken promise
```

#### **Slow Peer Penalty**
```rust
// When message expires from memcache before peer processes
failed_message_slow_peer(peer_id) {
    peer_stats.slow_peer_penalty += 1.0
}

// Applied in scoring:
if slow_peer_penalty > threshold:
    excess = slow_peer_penalty - threshold
    slow_score = excess * weight  // NOT quadratic
    
// Example: 10 slow messages
// excess = 10, score = 10 * (-0.2) = -2 (much lighter than P7)
// This is ~50x lighter than behavior penalty
```

### Decay System:

All counters are decayed regularly (default: every 1 second):

```rust
refresh_scores() {
    for each peer:
        for each topic:
            first_message_deliveries *= 0.5
            mesh_message_deliveries *= 0.5
            mesh_failure_penalty *= 0.5
            invalid_message_deliveries *= 0.3
        
        behaviour_penalty *= 0.2
        slow_peer_penalty *= 0.2
        
        // Decay to zero threshold (0.1)
        if value < 0.1:
            value = 0.0
}
```

**Decay Calculation:**
```rust
factor = decay_to_zero.powf(1 / (duration_seconds / interval_seconds))
// Example: 0.1^(1 / 1) = 0.1 means 90% reduction per second
// After 10 seconds: 0.1^10 ≈ 0 (effectively zero)
```

### Disconnection and Score Retention:

```rust
remove_peer(peer_id) {
    if score > 0.0:
        // Positive score: completely removed
        remove_all_stats(peer_id)
    else:
        // Non-positive score: retained for up to 1 hour (retain_score)
        peer_stats.status = Disconnected {
            expire: now + 3600 seconds
        }
        // Scores NOT decayed while disconnected
        // Prevents peers from resetting negative scores by disconnecting
}
```

---

## 6. Topic-Specific Scoring Configurations

### How Topic Scores Are Isolated:

```rust
struct TopicStats {
    mesh_status: MeshStatus,                  // Active or Inactive
    first_message_deliveries: f64,            // P2 per-topic counter
    mesh_message_deliveries_active: bool,     // P3 activation flag
    mesh_message_deliveries: f64,             // P3 per-topic counter
    mesh_failure_penalty: f64,                // P3b per-topic counter
    invalid_message_deliveries: f64,          // P4 per-topic counter
}

// Each peer has HashMap<TopicHash, TopicStats>
// So every parameter is tracked per-peer per-topic
```

### Dynamic Topic Parameter Updates:

```rust
set_topic_params(topic_hash, new_params) {
    if topic_params_changed:
        // Adjust existing counters to fit new caps
        if old_cap > new_cap:
            for peer in all_peers:
                peer.topic_stats.first_message_deliveries 
                    = min(value, new_cap)
}

get_topic_params(topic_hash) -> Option<&TopicScoreParams>
```

### Topic Weight Application:

```rust
// Each topic's score is multiplied by its topic_weight
topic_score = (P1 + P2 + P3 + P3b + P4) * topic_weight

// Default: 0.5, meaning topic scores are half-weighted
// This allows calibration by topic importance
```

### Configuration for Different Scenarios:

**High-Volume Topic:**
```rust
TopicScoreParams {
    topic_weight: 0.2,  // Lower weight to not dominate
    mesh_message_deliveries_threshold: 50.0,  // Higher threshold
    first_message_deliveries_decay: 0.7,  // Decay slower
    ..
}
```

**Critical Topic:**
```rust
TopicScoreParams {
    topic_weight: 2.0,  // Higher weight
    mesh_message_deliveries_threshold: 10.0,  // Lower threshold
    first_message_deliveries_decay: 0.3,  // Decay faster
    invalid_message_deliveries_weight: -5.0,  // Harsher invalid penalty
    ..
}
```

---

## 7. Integration Points with Gossipsub Protocol

### Scoring in Mesh Management (Heartbeat):

```rust
heartbeat() {
    // 1. Collect scores
    for peer in connected_peers:
        scores[peer] = peer_score.score_report(peer)
    
    // 2. Remove bad peers from mesh
    for peer in mesh:
        if scores[peer] < 0.0:
            prune_peer(peer)  // P7: Behavior penalty applied here
    
    // 3. Add missing peers
    if mesh.size < mesh_n_low:
        new_peers = select_from_candidates(
            filter: score >= 0.0  // Only non-negative score peers
        )
        for peer in new_peers:
            peer_score.graft(peer, topic)
    
    // 4. Opportunistic grafting
    if median_mesh_score > opportunistic_graft_threshold:
        // Add better peers
        best_peer = select_highest_score_peer()
        graft(best_peer)
}
```

### Scoring in GRAFT/PRUNE Handling:

```rust
handle_graft(peer_id, topics) {
    for topic in topics:
        // Check if peer score is negative
        (below_zero, score) = peer_score.below_threshold(peer_id, |_| 0.0)
        if below_zero:
            send_prune(peer_id)  // Reject negative score peers
            continue
        
        // Check if within backoff
        if backoff_active:
            peer_score.add_penalty(peer_id, 1)  // P7 penalty
            if rapid_graft:
                peer_score.add_penalty(peer_id, 1)  // Extra P7
            send_prune(peer_id)
            continue
        
        // Accept graft
        add_to_mesh(peer_id, topic)
        peer_score.graft(peer_id, topic)  // Start P1 and P3 tracking
}

handle_prune(peer_id, topics, backoff) {
    for topic in topics:
        remove_from_mesh(peer_id, topic)
        peer_score.prune(peer_id, topic)  // Apply P3b if needed
        set_backoff(peer_id, topic, backoff)
}
```

### Scoring in Message Propagation:

```rust
forward_msg(msg_id, message, propagation_source, originating_peers) {
    // Reward source peer
    peer_score.deliver_message(propagation_source, msg_id, topic)
    
    // Select mesh recipients (all except source)
    for peer in mesh[topic]:
        if peer != propagation_source:
            send_message(peer, message)  // Will be counted as delivery
}
```

### Scoring in IWANT/IHAVE Handling:

```rust
handle_ihave(peer_id, ihave_messages) {
    // Peer is promising to send messages
    for msg_id in ihave_messages:
        gossip_promises.add(peer_id, msg_id)
}

handle_iwant(peer_id, iwant_messages) {
    // Peer requested messages - track if they follow up
    for msg_id in iwant_messages:
        send_message_if_have(peer_id, msg_id)
}

apply_iwant_penalties() {
    // Applied in heartbeat
    for (peer_id, broken_count) in gossip_promises.get_broken_promises():
        peer_score.add_penalty(peer_id, broken_count)  // P7 penalties
}
```

### Scoring in Publishing:

```rust
publish(topic, message) {
    // Only send to peers above publish_threshold
    for peer in connected_peers[topic]:
        (below_threshold, score) = peer_score.below_threshold(
            peer, |ts| ts.publish_threshold
        )
        if !below_threshold:
            queue_message(peer, message)
}

// Floodsub peers use publish_threshold
// Gossipsub peers use mesh (which already filters by score in heartbeat)
```

---

## 8. Key Data Structures

### PeerStats (Per-Peer Global):
```rust
struct PeerStats {
    status: ConnectionStatus,      // Connected/Disconnected(expire)
    topics: HashMap<TopicHash, TopicStats>,  // Per-topic stats
    known_ips: HashSet<IpAddr>,    // For P6 IP colocation
    behaviour_penalty: f64,        // P7 counter
    application_score: f64,        // P5 value
    slow_peer_penalty: f64,        // Slow peer counter
}
```

### PeerScore (Manager):
```rust
pub struct PeerScore {
    params: PeerScoreParams,
    thresholds: PeerScoreThresholds,
    decay_interval: Delay,         // Timer for refresh_scores
    peer_stats: HashMap<PeerId, PeerStats>,  // All peer stats
    peer_ips: HashMap<IpAddr, HashSet<PeerId>>,  // IP tracking
    deliveries: TimeCache<MessageId, DeliveryRecord>,  // 120s cache
    message_delivery_time_callback: Option<fn(...)>,  // Metrics hook
}
```

### PeerScoreState (Enable/Disable):
```rust
enum PeerScoreState {
    Active(Box<PeerScore>),  // Scoring enabled
    Disabled,                 // Scoring disabled
}
```

---

## 9. Configuration Example

### Setting Up Peer Scoring:

```rust
use libp2p_gossipsub::{PeerScoreParams, PeerScoreThresholds, TopicScoreParams};

let mut peer_score_params = PeerScoreParams::default();
let mut thresholds = PeerScoreThresholds::default();

// Add topic-specific params
let topic_hash = my_topic.hash();
peer_score_params.topics.insert(
    topic_hash.clone(),
    TopicScoreParams {
        topic_weight: 1.0,
        time_in_mesh_weight: 1.0,
        time_in_mesh_quantum: Duration::from_millis(1),
        time_in_mesh_cap: 3600.0,
        first_message_deliveries_weight: 1.0,
        first_message_deliveries_decay: 0.5,
        first_message_deliveries_cap: 2000.0,
        mesh_message_deliveries_weight: -1.0,
        mesh_message_deliveries_decay: 0.5,
        mesh_message_deliveries_cap: 100.0,
        mesh_message_deliveries_threshold: 20.0,
        mesh_message_deliveries_window: Duration::from_millis(10),
        mesh_message_deliveries_activation: Duration::from_secs(5),
        mesh_failure_penalty_weight: -1.0,
        mesh_failure_penalty_decay: 0.5,
        invalid_message_deliveries_weight: -1.0,
        invalid_message_deliveries_decay: 0.3,
    }
);

gossipsub_config
    .with_peer_score(peer_score_params, thresholds)
    .expect("valid config");
```

---

## 10. Monitoring and Metrics

### Penalty Types Tracked:

```rust
enum Penalty {
    GraftBackoff,          // Grafted before backoff
    BrokenPromise,         // Didn't respond to IWANT
    MessageDeficit,        // P3: Insufficient mesh deliveries
    IPColocation,          // P6: Too many peers on same IP
}
```

### Key Metrics:

1. **score_per_mesh**: Histogram of peer scores per topic mesh
2. **scoring_penalties**: Counter of penalty types applied
3. **mesh_peer_churn_events**: Peers removed for BadScore
4. **peers_per_protocol**: Connected peers by protocol
5. **heartbeat_duration**: Time spent on scoring/mesh updates

---

## Summary

The Gossipsub peer scoring implementation is a comprehensive reputation system featuring:

1. **Seven dimensions** of scoring (P1-P7)
2. **Quadratic penalties** for fairness (deficits and invalid messages)
3. **Automatic decay** preventing permanent damage from temporary issues
4. **Score retention** for disconnected peers to prevent reputation reset
5. **Dynamic thresholding** controlling message flow and mesh participation
6. **Per-topic isolation** allowing different scoring for different topics
7. **IP colocation protection** against sybil attacks
8. **Application integration** allowing domain-specific scoring
9. **Comprehensive metrics** for monitoring and debugging

The system is designed to be highly configurable for different network characteristics and security requirements.

# Optimized Peer Scoring Design for Ethereum Block Propagation
## Fast Block Reception Optimization for Main ETH Node

### Executive Summary
This document presents an optimized peer scoring configuration for rust-libp2p's Gossipsub protocol, specifically tailored for Ethereum block propagation. The goal is to prioritize peers that consistently deliver new blocks quickly and reliably to the main node.

---

## 1. Use Case Analysis

### Current Setup
- **Architecture:** Multiple relay nodes distributed globally
- **Flow:** Relays → Gateway → Main Node
- **Goal:** Main ETH node receives block updates as fast as possible
- **Current Implementation:** Relays are configured to peer with each other to increase average block coverage

### Key Requirements
1. **Speed Priority:** First block delivery is critical
2. **Reliability:** Consistent block delivery from trusted relays
3. **Network Topology:** Optimize for relay→main node communication
4. **Block Validation:** All blocks are valid (Ethereum consensus validates)
5. **Geographic Distribution:** Leverage global relay positioning

---

## 2. Current Scoring System Analysis

### Default Configuration Issues for Your Use Case

| Parameter | Default Value | Issue for Block Propagation |
|-----------|--------------|----------------------------|
| **P1: Time in Mesh** | weight: 1.0, cap: 3600 | Over-rewards long connections vs. performance |
| **P2: First Deliveries** | weight: 1.0, decay: 0.5 | Decay too fast (50%/sec), doesn't reward speed enough |
| **P3: Mesh Deficit** | weight: -1.0, threshold: 20 | Generic penalty, not block-specific |
| **P4: Invalid Messages** | weight: -1.0 | Less relevant (Ethereum validates blocks) |
| **P5: App-Specific** | weight: 10.0 | Underutilized for block timing |
| **P6: IP Colocation** | weight: -5.0 | May penalize co-located relays |
| **P7: Behavioral** | weight: -10.0 | Generic violations, not speed-focused |
| **Topic Weight** | 0.5 | Too low for critical block topics |
| **Decay Interval** | 1 second | Too frequent for block intervals (~12 sec) |

---

## 3. Optimized Scoring Configuration

### Design Philosophy
1. **Speed-First Scoring:** Heavily reward first block deliveries
2. **Latency Tracking:** Measure and score block propagation time
3. **Relay Optimization:** Prioritize known relay peers
4. **Dynamic Adaptation:** Adjust to network conditions

### Recommended Configuration

```rust
// Global Parameters
PeerScoreParams {
    // Topic configuration for block propagation
    topics: {
        "eth-blocks": TopicScoreParams {
            topic_weight: 2.0,  // INCREASE from 0.5 - blocks are critical

            // P1: Time in Mesh - reduce importance
            time_in_mesh_weight: 0.2,  // REDUCE from 1.0 - stability less important than speed
            time_in_mesh_quantum: Duration::from_millis(100),  // INCREASE from 1ms
            time_in_mesh_cap: 600.0,  // REDUCE from 3600 - cap at 10 minutes

            // P2: First Message Deliveries - maximize importance
            first_message_deliveries_weight: 5.0,  // INCREASE from 1.0 - critical metric
            first_message_deliveries_decay: 0.95,  // INCREASE from 0.5 - slower decay
            first_message_deliveries_cap: 100.0,  // REDUCE from 2000 - focus recent blocks

            // P3: Mesh Message Deliveries - adjust for blocks
            mesh_message_deliveries_weight: -2.0,  // INCREASE penalty from -1.0
            mesh_message_deliveries_decay: 0.97,  // INCREASE from 0.5 - slower decay
            mesh_message_deliveries_threshold: 1.0,  // REDUCE from 20 - expect every block
            mesh_message_deliveries_window: Duration::from_secs(15),  // INCREASE from 10ms
            mesh_message_deliveries_activation: Duration::from_secs(30),  // INCREASE from 5s

            // P3b: Mesh Failure - increase penalty
            mesh_failure_penalty_weight: -5.0,  // INCREASE from -1.0
            mesh_failure_penalty_decay: 0.98,  // INCREASE from 0.5 - persistent penalty

            // P4: Invalid Messages - reduce weight (Ethereum validates)
            invalid_message_deliveries_weight: -0.1,  // REDUCE from -1.0
            invalid_message_deliveries_decay: 0.99,  // INCREASE from 0.3
        }
    },

    // P5: Application-specific scoring for block latency
    app_specific_weight: 20.0,  // INCREASE from 10.0 - use for latency scoring

    // P6: IP colocation - whitelist relay IPs
    ip_colocation_factor_weight: -1.0,  // REDUCE from -5.0
    ip_colocation_factor_threshold: 50.0,  // INCREASE from 10.0 - allow more colocation
    ip_colocation_factor_whitelist: [relay_ips],  // ADD relay IPs

    // P7: Behavioral penalties
    behaviour_penalty_weight: -5.0,  // REDUCE from -10.0
    behaviour_penalty_threshold: 5.0,  // INCREASE from 0.0 - more tolerance
    behaviour_penalty_decay: 0.95,  // INCREASE from 0.2 - slower decay

    // Decay and retention
    decay_interval: Duration::from_secs(12),  // INCREASE from 1s - match block time
    decay_to_zero: 0.001,  // REDUCE from 0.1 - keep history longer
    retain_score: Duration::from_secs(7200),  // INCREASE from 3600 - 2 hours

    // Slow peer penalties
    slow_peer_weight: -10.0,  // INCREASE from -0.2 - heavily penalize slow peers
    slow_peer_threshold: 0.5,  // INCREASE from 0.0
    slow_peer_decay: 0.9,  // INCREASE from 0.2 - persistent penalty
}

// Score Thresholds
PeerScoreThresholds {
    gossip_threshold: -5.0,  // INCREASE from -10.0 - more lenient
    publish_threshold: -25.0,  // INCREASE from -50.0 - more lenient
    graylist_threshold: -50.0,  // INCREASE from -80.0 - more lenient
    accept_px_threshold: 5.0,  // REDUCE from 10.0 - easier peer exchange
    opportunistic_graft_threshold: 15.0,  // REDUCE from 20.0 - easier grafting
}
```

---

## 4. Custom Application-Specific Scoring (P5)

### Block Latency Scoring Algorithm

```rust
// Custom scoring function for P5
fn calculate_block_latency_score(peer: &PeerId, block_stats: &BlockStats) -> f64 {
    let base_score = 0.0;

    // 1. Average block delivery latency (last 10 blocks)
    let avg_latency = block_stats.get_avg_latency(peer, 10);
    let latency_score = match avg_latency {
        Some(latency_ms) if latency_ms < 100 => 10.0,   // Excellent: <100ms
        Some(latency_ms) if latency_ms < 500 => 5.0,    // Good: <500ms
        Some(latency_ms) if latency_ms < 1000 => 2.0,   // OK: <1s
        Some(latency_ms) if latency_ms < 2000 => 0.0,   // Acceptable: <2s
        _ => -5.0,  // Poor: >2s or no data
    };

    // 2. First block delivery rate (% of blocks delivered first)
    let first_delivery_rate = block_stats.get_first_delivery_rate(peer);
    let first_delivery_score = first_delivery_rate * 20.0;  // Max 20 points

    // 3. Relay node bonus
    let relay_bonus = if is_known_relay(peer) { 5.0 } else { 0.0 };

    // 4. Geographic diversity bonus
    let geo_bonus = calculate_geo_diversity_bonus(peer);  // 0-5 points

    base_score + latency_score + first_delivery_score + relay_bonus + geo_bonus
}

// Track block delivery metrics
struct BlockStats {
    peer_deliveries: HashMap<PeerId, Vec<BlockDelivery>>,
}

struct BlockDelivery {
    block_number: u64,
    timestamp: Instant,
    was_first: bool,
    latency_ms: u64,  // Time from block creation to receipt
}
```

---

## 5. Implementation Strategy

### Phase 1: Relay Identification (Week 1)
1. Create whitelist of relay peer IDs
2. Implement relay detection mechanism
3. Configure IP colocation whitelist

### Phase 2: Metric Collection (Week 2)
1. Implement BlockStats tracking
2. Add latency measurement hooks
3. Create first-delivery detection

### Phase 3: Scoring Integration (Week 3)
1. Implement custom P5 scoring function
2. Configure topic-specific parameters
3. Adjust global thresholds

### Phase 4: Testing & Tuning (Week 4)
1. Deploy to test network
2. Monitor score distributions
3. Fine-tune parameters based on data

---

## 6. Monitoring & Metrics

### Key Performance Indicators

```rust
// Metrics to track
struct BlockPropagationMetrics {
    // Speed metrics
    avg_block_latency: Histogram,           // Target: <500ms
    p95_block_latency: Histogram,           // Target: <1000ms
    first_delivery_rate: Gauge,             // Target: >80% from relays

    // Peer scoring metrics
    peer_score_distribution: Histogram,
    high_score_peer_count: Gauge,           // Peers with score >50
    relay_peer_scores: HashMap<PeerId, Gauge>,

    // Network health
    mesh_peer_count: Gauge,                 // Target: 8-12
    gossip_peer_count: Gauge,               // Target: 20-30
    graylisted_peer_count: Gauge,           // Should be low

    // Block reception
    blocks_received_per_peer: Counter,
    duplicate_blocks_received: Counter,
    missed_blocks: Counter,
}
```

### Alerting Thresholds
- Average block latency > 1 second
- First delivery rate < 70%
- Less than 5 high-score peers
- Any relay peer score < 20

---

## 7. Configuration Code Example

```rust
use libp2p_gossipsub::{
    PeerScoreParams, PeerScoreThresholds, TopicScoreParams,
    Behaviour as Gossipsub, ConfigBuilder, MessageAuthenticity,
};
use std::time::Duration;
use std::collections::HashMap;

fn create_optimized_gossipsub_config() -> Gossipsub {
    // Create peer score parameters
    let mut peer_score_params = PeerScoreParams::default();

    // Configure block topic scoring
    let block_topic = TopicHash::from_raw("eth-blocks");
    let mut topic_params = TopicScoreParams::default();

    // Optimize for fast block delivery
    topic_params.topic_weight = 2.0;
    topic_params.time_in_mesh_weight = 0.2;
    topic_params.first_message_deliveries_weight = 5.0;
    topic_params.first_message_deliveries_decay = 0.95;
    topic_params.first_message_deliveries_cap = 100.0;
    topic_params.mesh_message_deliveries_threshold = 1.0;
    topic_params.mesh_message_deliveries_window = Duration::from_secs(15);
    topic_params.mesh_failure_penalty_weight = -5.0;

    peer_score_params.topics.insert(block_topic, topic_params);

    // Configure global parameters
    peer_score_params.app_specific_weight = 20.0;
    peer_score_params.ip_colocation_factor_weight = -1.0;
    peer_score_params.decay_interval = Duration::from_secs(12);
    peer_score_params.slow_peer_weight = -10.0;

    // Configure thresholds
    let peer_score_thresholds = PeerScoreThresholds {
        gossip_threshold: -5.0,
        publish_threshold: -25.0,
        graylist_threshold: -50.0,
        accept_px_threshold: 5.0,
        opportunistic_graft_threshold: 15.0,
    };

    // Create Gossipsub configuration
    let config = ConfigBuilder::default()
        .heartbeat_interval(Duration::from_secs(1))
        .validation_mode(ValidationMode::Strict)
        .duplicate_cache_time(Duration::from_secs(60))
        .max_transmit_size(1024 * 1024)  // 1MB for blocks
        .mesh_n(8)  // Target mesh size
        .mesh_n_low(6)
        .mesh_n_high(12)
        .gossip_lazy(3)  // Gossip to 3 peers outside mesh
        .fanout_ttl(Duration::from_secs(60))
        .history_length(12)  // Keep 12 heartbeats history
        .history_gossip(6)   // Gossip about last 6 heartbeats
        .peer_score(peer_score_params, peer_score_thresholds)
        .build()
        .expect("Valid configuration");

    // Create Gossipsub behaviour
    Gossipsub::new(MessageAuthenticity::Signed(local_key), config)
        .expect("Valid gossipsub")
}

// Custom P5 scoring implementation
fn set_application_score(
    gossipsub: &mut Gossipsub,
    peer: &PeerId,
    block_stats: &BlockStats,
) {
    let score = calculate_block_latency_score(peer, block_stats);
    gossipsub.set_application_score(peer, score);
}
```

---

## 8. Expected Improvements

### Performance Gains

| Metric | Current (Estimated) | Optimized (Target) | Improvement |
|--------|--------------------|--------------------|------------|
| **Avg Block Latency** | 800-1200ms | 300-500ms | 60% reduction |
| **P95 Block Latency** | 2000-3000ms | 800-1000ms | 65% reduction |
| **First Delivery Rate** | 40-60% | 80-90% | 40% increase |
| **Relay Peer Retention** | 70-80% | 95-99% | 20% increase |
| **Duplicate Blocks** | 15-20/block | 5-8/block | 60% reduction |

### Network Efficiency
- **Reduced bandwidth:** Less duplicate block propagation
- **Stable mesh:** Higher quality peer connections
- **Faster convergence:** Quick identification of best peers
- **Relay optimization:** Direct prioritization of relay nodes

---

## 9. Risk Mitigation

### Potential Risks & Solutions

| Risk | Mitigation Strategy |
|------|-------------------|
| **Over-optimization for speed** | Maintain minimum peer diversity requirements |
| **Relay failure cascades** | Keep backup non-relay high-score peers |
| **Gaming the scoring system** | Implement rate limits and validation |
| **Network partitioning** | Monitor connectivity metrics, adjust thresholds |
| **Score manipulation** | Use signed scores, verify block timestamps |

---

## 10. Conclusion

This optimized peer scoring design specifically targets the requirements of fast Ethereum block propagation. By prioritizing speed, rewarding consistent first deliveries, and leveraging application-specific scoring for latency tracking, the system can achieve significant improvements in block reception times while maintaining network stability and security.

The key innovations include:
1. **Speed-focused P2 parameter tuning** with slower decay
2. **Custom P5 latency scoring** for precise performance tracking
3. **Relay node prioritization** through whitelisting and bonuses
4. **Block-time aligned decay intervals** for natural scoring rhythm
5. **Aggressive slow peer penalties** to maintain high-performance mesh

Implementation should be phased, with careful monitoring and parameter adjustment based on real-world performance data.
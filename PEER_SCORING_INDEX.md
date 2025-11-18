# Gossipsub Peer Scoring Implementation - Complete Analysis Index

## Overview
This directory contains comprehensive documentation of the Gossipsub peer scoring system in rust-libp2p. The system implements a sophisticated 7-dimensional reputation model for evaluating peer behavior in decentralized networks.

## Documentation Files

### 1. **PEER_SCORING_ANALYSIS.md** (Primary Reference)
Comprehensive 833-line technical analysis covering:
- Location of all peer scoring logic files
- Complete parameter documentation with defaults
- Detailed explanation of all 7 scoring dimensions (P1-P7)
- Message validation and propagation scoring flow
- Penalty and reward mechanisms with formulas
- Topic-specific scoring configurations
- Integration points with gossipsub protocol
- Key data structures
- Configuration examples
- Monitoring and metrics

**Best for:** In-depth technical understanding, implementation details

### 2. **PEER_SCORING_INDEX.md** (This File)
Navigation guide and summary of all analysis documents.

### 3. **ANALYSIS_SUMMARY.txt**
Quick-reference summary with:
- File locations and line numbers
- Parameter defaults at a glance
- Penalty triggers and scoring events
- Data structure definitions
- Integration point locations
- Configuration best practices
- Metrics available

**Best for:** Quick lookups, finding specific implementations

### 4. **PEER_SCORING_DIAGRAM.txt**
Visual architecture diagrams showing:
1. Scoring components and flow
2. Message lifecycle with scoring points
3. 7 scoring dimensions table
4. Threshold gates
5. Heartbeat cycle
6. Decay cycle
7. GRAFT/PRUNE scoring
8. Data flow diagram
9. Configuration hierarchy
10. Complete scoring formula

**Best for:** Understanding architecture visually, process flows

## Source Code Files Referenced

### Primary Implementation Files

```
protocols/gossipsub/src/
├── peer_score.rs                    (975 lines) - Core implementation
│   ├── PeerScore struct            - Main manager
│   ├── PeerStats struct            - Per-peer statistics
│   ├── TopicStats struct           - Per-topic statistics
│   ├── score_report()              - Score calculation (lines 270-405)
│   ├── refresh_scores()            - Decay mechanism (lines 430-502)
│   ├── graft/prune()               - Mesh tracking (lines 601-636)
│   ├── deliver_message()           - Reward on validation (lines 660-690)
│   ├── reject_message()            - Penalize (lines 704-751)
│   └── duplicated_message()        - Duplicate tracking (lines 753-802)
│
├── peer_score/params.rs            (410 lines) - Configuration
│   ├── PeerScoreParams             - Global parameters
│   ├── PeerScoreThresholds         - Filtering thresholds
│   ├── TopicScoreParams            - Per-topic parameters
│   └── Validation functions
│
├── behaviour.rs                    (3400+ lines) - Protocol integration
│   ├── handle_raw_message()        - Reception (lines 1750-1850)
│   ├── report_message_validation_result() - Validation (lines 800-866)
│   ├── forward_msg()               - Propagation scoring (lines 2690-2750)
│   ├── handle_graft()              - GRAFT with penalties (lines 1358-1500)
│   ├── make_prune()                - PRUNE with scoring (lines 1082-1130)
│   ├── heartbeat()                 - Score collection/mesh update (lines 2076-2300)
│   ├── poll()                      - Decay trigger (lines 3354-3380)
│   ├── on_connection_established() - Peer registration (lines 2920-2954)
│   ├── on_connection_closed()      - Peer removal (lines 2956-3053)
│   └── on_address_change()         - IP tracking (lines 3056-3086)
│
└── metrics.rs                      (760 lines) - Metrics
    ├── Penalty enum                - Penalty types
    ├── Metrics struct              - Metrics collection
    └── Score histogram tracking
```

## Key Concepts

### Scoring Model
- **7 Dimensions**: P1 (Time), P2 (Delivery), P3 (Mesh Deficit), P3b (Sticky), P4 (Invalid), P5 (App), P6 (IP), + Slow Peer
- **Quadratic Penalties**: Most negative scores use quadratic formula for fairness
- **Per-Topic Isolation**: Each topic has independent scoring parameters
- **Weighted Aggregation**: Final score = weighted sum of topic scores + global factors
- **Automatic Decay**: All counters decay exponentially (90% reduction per second by default)

### Peer States
- **Connected**: Active peer with statistics being tracked
- **Disconnected**: Peer that left but scores retained for up to 3600 seconds
- **Removed**: Peer with positive score is completely removed

### Message States in Delivery Cache
- **Unknown**: Message being validated
- **Valid**: Passed validation, rewards applied
- **Invalid**: Failed validation, penalties applied
- **Ignored**: Validator said to ignore (no penalties)

## Quick Reference

### Default Thresholds
- Gossip threshold: -10.0 (exclude from IHAVE/IWANT)
- Publish threshold: -50.0 (don't publish)
- Graylist threshold: -80.0 (ignore)
- Accept PX threshold: 10.0 (accept peer exchange)
- Opportunistic graft threshold: 20.0

### Default Weights
- P1 (time): 1.0
- P2 (delivery): 1.0
- P3 (deficit): -1.0
- P3b (sticky): -1.0
- P4 (invalid): -1.0
- P5 (app): 10.0
- P6 (IP): -5.0
- P7 (behavior): -10.0
- Slow peer: -0.2

### Default Decay Factors
- P2, P3, P3b: 0.5 (50% retention per second)
- P4: 0.3 (30% retention per second)
- P7, slow peer: 0.2 (20% retention per second)
- Decay to zero: 0.1 (values < 0.1 become 0)

## Finding Information

### By Topic

**To understand message scoring:**
→ See PEER_SCORING_ANALYSIS.md sections 4-5
→ See PEER_SCORING_DIAGRAM.txt section 2

**To understand penalty mechanisms:**
→ See PEER_SCORING_ANALYSIS.md section 5
→ See ANALYSIS_SUMMARY.txt "Penalty Triggers" section

**To understand mesh integration:**
→ See PEER_SCORING_ANALYSIS.md section 7
→ See PEER_SCORING_DIAGRAM.txt section 5

**To understand configuration:**
→ See PEER_SCORING_ANALYSIS.md sections 2, 6, 9
→ See ANALYSIS_SUMMARY.txt "Configuration Best Practices"

**To understand data structures:**
→ See PEER_SCORING_ANALYSIS.md section 8
→ See PEER_SCORING_DIAGRAM.txt section 8

### By File Location

**behaviour.rs scoring calls:**
- Line 507: Get peer score
- Lines 636, 661, 691, 718: Check publish_threshold
- Lines 851, 858: Reject invalid message
- Line 1051: GRAFT scoring
- Lines 1090, 1546: PRUNE scoring
- Line 1191, 1307: Check gossip_threshold
- Line 1419: Add P7 penalty
- Lines 1799: Duplicate message
- Line 1822: Validate message
- Lines 2067: IWANT penalties
- Lines 2125-2126: Record penalties
- Line 2701: Deliver message
- Line 3366: Refresh scores

**peer_score.rs methods:**
- 270-405: score_report() - Final calculation
- 430-502: refresh_scores() - Decay
- 601-636: graft/prune - Mesh tracking
- 638-690: validate/deliver - Rewards
- 704-751: reject - Penalties
- 753-802: duplicated - Duplicates
- 876-911: mark_first_message_delivery() - P2
- 915-966: mark_duplicate_message_delivery() - P3

## Configuration Scenarios

### High-Volume Topics
```rust
TopicScoreParams {
    topic_weight: 0.2,
    mesh_message_deliveries_threshold: 50.0,
    first_message_deliveries_decay: 0.7,
    // Slower decay, higher threshold
}
```

### Critical Topics
```rust
TopicScoreParams {
    topic_weight: 2.0,
    mesh_message_deliveries_threshold: 10.0,
    first_message_deliveries_decay: 0.2,
    invalid_message_deliveries_weight: -5.0,
    // Faster decay, lower threshold, harsh invalid penalty
}
```

### Sybil-Resistant Networks
```rust
PeerScoreParams {
    ip_colocation_factor_threshold: 5,
    ip_colocation_factor_weight: -10.0,
    ip_colocation_factor_whitelist: HashSet::new(),
    // Lower threshold, higher weight, no whitelist
}
```

## Metrics Available

When feature "metrics" is enabled:
- `score_per_mesh`: Histogram of peer scores per topic
- `scoring_penalties`: Counter of penalty types (Graft, Promise, Deficit, IP)
- `mesh_peer_churn_events`: Peers removed with reason
- `peers_per_protocol`: Connected peer counts
- `heartbeat_duration`: Time for scoring/mesh updates

## Common Tasks

### To find where a penalty is applied:
1. Search PEER_SCORING_DIAGRAM.txt for penalty name
2. Check ANALYSIS_SUMMARY.txt "Penalty Triggers" section
3. Look in behaviour.rs for add_penalty() calls

### To understand a scoring parameter:
1. Look up parameter name in section 2 of PEER_SCORING_ANALYSIS.md
2. Check TopicScoreParams definition for defaults
3. See formula in PEER_SCORING_DIAGRAM.txt section 10

### To trace message scoring:
1. Start with PEER_SCORING_DIAGRAM.txt section 2
2. Follow message lifecycle in PEER_SCORING_ANALYSIS.md section 4
3. Look up specific methods in peer_score.rs

### To modify scoring behavior:
1. Review current defaults in peer_score/params.rs
2. Understand impact in PEER_SCORING_ANALYSIS.md sections 3-5
3. Consider configuration scenarios above
4. Check validation rules in peer_score/params.rs

## Related Code

### Message Cache
- `mcache.rs`: Message caching with validation tracking
- `time_cache.rs`: Time-based cache (used for deliveries)

### Mesh Management
- `behaviour.rs`: Mesh updates based on scores
- `backoff.rs`: Backoff tracking for GRAFT attempts

### Gossip Tracking
- `gossip_promises.rs`: IHAVE/IWANT promise tracking

## Testing

Test file: `peer_score/tests.rs`
Key tests include:
- `test_score_time_in_mesh`: P1 scoring
- Various penalty and reward mechanisms

## Document Maintenance

Last updated: 2025-11-14
Analysis based on rust-libp2p v0.56.1

### How to Update
1. Track changes in peer_score.rs and params.rs
2. Update PEER_SCORING_ANALYSIS.md with new features
3. Update ANALYSIS_SUMMARY.txt with new defaults
4. Update diagrams if flow changes
5. Update this index with new line numbers

---

For complete implementation details, start with **PEER_SCORING_ANALYSIS.md**.
For architecture overview, start with **PEER_SCORING_DIAGRAM.txt**.
For quick lookups, use **ANALYSIS_SUMMARY.txt**.

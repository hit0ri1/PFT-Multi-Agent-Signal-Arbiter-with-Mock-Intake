# pf_signal_arbiter — Post Fiat Multi-Agent Signal Arbiter

> **Status:** testnet-ready, all live endpoints are `INTEGRATION STUB`  
> **Protocol position:** bridges Task Node Signal Consumer ↔ Hive Mind Coordinator

---

## Overview

`pf_signal_arbiter.py` resolves conflicts across multiple competing inbound `pf-signal-v1`
payloads and emits a single `pf-consensus-action-v1` JSON payload for downstream routing.

```
┌─────────────────┐   pf-signal-v1   ┌───────────────────────┐
│  Yield Sentinel │ ────────────────► │                       │
│  Hive Mind      │ ────────────────► │  pf_signal_arbiter    │──► pf-consensus-action-v1
│  Validator Hlth │ ────────────────► │  (weighted matrix)    │
│  External Feed  │ ────────────────► │                       │
└─────────────────┘                   └───────────────────────┘
                                                │
                               ┌────────────────┴──────────────┐
                               │  Task Node Signal Consumer     │
                               │  Hive Mind Coordinator         │
                               └────────────────────────────────┘
```

---

## Files

| File | Purpose |
|---|---|
| `pf_signal_arbiter.py` | Core arbiter — intake, conflict detection, weighted matrix, output |
| `test_pf_signal_arbiter.py` | 33-assertion test suite (10 test groups, stdlib only) |
| `schema_pf_consensus_action_v1.json` | JSON Schema (draft-07) for the output payload |

---

## Run Modes

```bash
# Single-shot against mock data (default)
python pf_signal_arbiter.py --simulate

# Poll mock signal queue in a loop  [INTEGRATION STUB]
python pf_signal_arbiter.py --daemon

# Tail a .jsonl file (write signals, flush with '---')
python pf_signal_arbiter.py --watch signals.jsonl

# Run full test suite
python test_pf_signal_arbiter.py
```

---

## Schema: `pf-consensus-action-v1`

Key fields in the output payload:

| Field | Type | Description |
|---|---|---|
| `schema` | `"pf-consensus-action-v1"` | Fixed schema identifier |
| `consensus_id` | UUID | Unique round identifier |
| `resolution_method` | enum | `weighted_matrix` / `majority` / `confidence_threshold` |
| `signal_count` | int | Signals accepted after confidence filtering |
| `winning_action` | str | e.g. `"rotate_yield"` |
| `winning_protocol` | str | e.g. `"pendle"` |
| `consensus_allocation_bps` | int | Trust-weighted average of winner-group BPS |
| `consensus_confidence` | float | Geometric mean of winner-group confidences |
| `conflict_detected` | bool | True if agents disagreed |
| `conflict_type` | enum | `action_split` / `allocation_spread` / `protocol_divergence` / `none` |
| `dissenting_agents` | list | Agents whose signal did not match the winner |
| `score_table` | list | Per-signal breakdown of raw → trust-weighted scores |
| `routing_hint` | enum | `task_node` / `escalate` / `hive_mind` / `hold` |
| `payload_forward` | object | `pf-task-v1` stub ready for Task Node |
| `diagnostics` | object | Filter counts, group scores, delta |

---

## Arbitration Logic

### 1. Confidence Floor Filter
Signals with `confidence < 0.35` are discarded before arbitration.

### 2. Conflict Detection
| Type | Trigger |
|---|---|
| `action_split` | Signals disagree on action verb |
| `protocol_divergence` | Same verb, different target protocols |
| `allocation_spread` | Same action key, BPS range ≥ 500 bps |

### 3. Weighted Matrix

```
raw_score     = confidence × log₂(1 + priority) × (0.5 + 0.5 × allocation_bps/10000)
weighted_score = raw_score × trust_weight(agent_class)
```

**Agent trust weights:**

| Agent Class | Weight |
|---|---|
| `yield_sentinel` | 1.40 |
| `hive_mind` | 1.25 |
| `validator_health` | 1.10 |
| `external` | 0.75 |
| `unknown` | 0.50 |

Signals are grouped by `action::protocol` key. The group with the highest sum of weighted scores wins.

### 4. Routing Hint
If `score_delta < 0.08` between the top two groups → `routing_hint = "escalate"` rather than `"task_node"`.

### 5. Consensus Values
- **Allocation BPS:** trust-weighted average within the winner group  
- **Confidence:** geometric mean within the winner group

---

## Sample Output (simulate mode)

```
[intake] 5 mock signals generated:
  ✓  ys-node-01    rotate_yield       pendle  3800 bps  conf=0.87  pri=4
  ✓  hm-coord-02   rotate_yield       pendle  3200 bps  conf=0.79  pri=3
  ✓  ext-feed-07   rotate_yield       pendle  4500 bps  conf=0.61  pri=2
  ✓  vh-monitor-03 increase_allocation morpho 2500 bps  conf=0.71  pri=3
  ⚠  ys-node-09    rotate_yield       maple   1800 bps  conf=0.28  pri=1  ← filtered
```

```json
{
  "schema": "pf-consensus-action-v1",
  "resolution_method": "weighted_matrix",
  "signal_count": 4,
  "winning_action": "rotate_yield",
  "winning_protocol": "pendle",
  "consensus_allocation_bps": 3734,
  "consensus_confidence": 0.7484,
  "conflict_detected": true,
  "conflict_type": "action_split",
  "dissenting_agents": ["vh-monitor-03"],
  "routing_hint": "task_node",
  "diagnostics": {
    "group_scores": {
      "rotate_yield::pendle": 3.78061,
      "increase_allocation::morpho": 0.97625
    },
    "score_delta": 2.80436
  }
}
```

---

## Integration Points (`INTEGRATION STUB`)

All live I/O is explicitly marked in the source:

| Location | Description |
|---|---|
| `_daemon_loop()` | Replace `generate_mock_signals()` with `marketplace_client.fetch_pending()` |
| `payload_forward` block | Replace with live `pf-task-v1` Task Node envelope |
| `--watch` mode | Replace file tail with Signal Marketplace WebSocket feed |

---

## Test Suite

```
33/33 tests passed across 10 test groups:
  T01  Happy path (5 signals, 1 filtered)
  T02  All signals below confidence floor
  T03  Near-tie → routing_hint == escalate
  T04  Single valid signal (degenerate consensus)
  T05  Action split conflict detection
  T06  Protocol divergence detection
  T07  Allocation spread conflict detection
  T08  Schema validation rejection
  T09  Trust weight ordering
  T10  Consensus BPS is trust-weighted average
```

---

## Dependencies

None. Pure Python 3.8+ stdlib (`math`, `json`, `uuid`, `argparse`, `datetime`).

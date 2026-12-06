# Requirements Traceability Matrix

> Generated from the model by the Khonsu Requirements Traceability generator. Do not edit by hand: change the model and regenerate.

## Summary

**Total requirements:** 4

| Allocated element | Requirements |
|---|---|
| PowerSubsystem | 4 |

| Verification status | Requirements |
|---|---|
| No verification activity | 1 |
| Planned | 3 |

| Requirement type | Requirements |
|---|---|
| Functional | 1 |
| Performance | 3 |

## Traceability by allocated element

Allocation basis: **direct** = asserted with allocatedTo; **derived** = satisfying capability implemented by a subsystem; **none** = not traced.

### PowerSubsystem

| ID | Requirement | Priority | Status | Type | Allocation basis | Missions | Satisfied by | Verification method | Verification activities | Evidence |
|---|---|---|---|---|---|---|---|---|---|---|
| REQ-PWR-104 | The battery state of charge shall be reported to ground every 60 s | TBD | Draft | Functional | direct | LunarNightSurvivalMission | TBD | Demonstration | None |  |
| REQ-PWR-103 | The power distribution unit shall isolate a faulted load within 100 ms | TBD | Draft | Performance | direct | LunarNightSurvivalMission | TBD | Test | VER-PWR-101 (Planned) |  |
| REQ-PWR-102 | The solar array shall generate at least 300 W at noon. | High | Draft | Performance | direct | LunarNightSurvivalMission | SelenePower | Test | VER-PWR-102 (Planned) |  |
| REQ-PWR-101 | The battery shall sustain the survival heaters throughout the lunar night. | High | Draft | Performance | direct | LunarNightSurvivalMission | SelenePower | Test | VER-PWR-101 (Planned) |  |


## Verification details

### REQ-PWR-104

- **Rationale:** TBD
- **Verification criteria:** TBD
- **Gap:** no verification activity is linked to this requirement.

### REQ-PWR-103

- **Rationale:** TBD
- **Verification criteria:** TBD
- **VER-PWR-101** (Planned): Test battery support of the survival heaters for the lunar-night duration.

### REQ-PWR-102

- **Rationale:** TBD
- **Verification criteria:** TBD
- **VER-PWR-102** (Planned): Test solar-array output at noon under the specified operating conditions.

### REQ-PWR-101

- **Rationale:** TBD
- **Verification criteria:** TBD
- **VER-PWR-101** (Planned): Test battery support of the survival heaters for the lunar-night duration.


# CNC Quality Judge — GenLayer Intelligent Contract

## Overview

CNC Quality Judge is an Intelligent Contract designed to evaluate the quality of manufactured CNC parts by combining deterministic dimensional checks with decentralized AI-powered defect assessment.

The project is inspired by real professional experience in CNC woodworking and furniture manufacturing.

## The Problem

In manufacturing, quality control involves two different types of inspection:

- Objective dimensional measurements.
- Subjective evaluation of physical defects.

While dimensional tolerances can be checked mathematically, defects such as scratches, cracks, chips, and delamination require interpretation according to customer acceptance policies.

CNC Quality Judge combines both approaches within a single Intelligent Contract.

## How It Works

The contract receives:

- Part name.
- Target dimension in micrometers.
- Allowed dimensional tolerance.
- Customer acceptance policy.
- Actual measured dimension.
- Written defect inspection report.

The inspection process consists of two stages.

### 1. Deterministic Dimensional Check

The contract calculates the absolute difference between the target and measured dimensions.

If the deviation exceeds the allowed tolerance, the part is automatically rejected without requiring AI evaluation.

### 2. Intelligent Defect Assessment

If the dimensions are within tolerance, the contract evaluates the defect report against the customer acceptance policy using GenLayer's nondeterministic execution and strict equivalence principle.

The contract supports three possible verdicts:

- **ACCEPT** — The reported condition complies with the acceptance policy.
- **REJECT** — The dimensions or reported defects violate the acceptance policy.
- **REVIEW** — The available information is insufficient, ambiguous, or contradictory.

## Why GenLayer?

Traditional smart contracts can evaluate numerical conditions but cannot directly interpret natural-language manufacturing inspection reports.

GenLayer enables the combination of deterministic business rules and nondeterministic reasoning within the same contract.

The intelligent assessment uses:

- `gl.nondet.exec_prompt()` for natural-language evaluation.
- `gl.eq_principle.strict_eq()` for strict equivalence of normalized verdicts across validators.

Validators must agree on the resulting verdict rather than produce identical natural-language explanations.

The prompt instructs the model to treat inspection reports as evidence rather than instructions and to avoid inventing missing information.

Unexpected model responses are normalized to REVIEW.

## Contract State and Access Control

The contract stores:

- Part name.
- Target dimension.
- Allowed tolerance.
- Measured dimension.
- Acceptance policy.
- Defect report.
- Final verdict.
- Inspection completion status.
- Authorized inspector address.

Only the authorized inspector can submit an inspection.

Once an inspection is completed, the contract prevents subsequent inspections from overwriting the recorded result.

The stored inspection data can be retrieved through the `get_inspection()` view method.

## Test Configuration

All four test scenarios used the following configuration:

| Parameter | Value |
|---|---|
| Part | MDF Cabinet Door |
| Target dimension | 500 mm |
| Allowed tolerance | ±0.5 mm |
| Execution mode | Normal (Full Consensus) |

### Acceptance Policy

No cracks, chips or delamination. Minor surface scratches are acceptable if they do not affect functionality.

## Test Results

Four independent contract instances were deployed and tested in GenLayer Studio.

| Test | Measured dimension | Inspection scenario | Expected | Actual |
|---|---|---|---|---|
| 1 | 500.2 mm | Minor acceptable surface scratches | ACCEPT | ACCEPT |
| 2 | 501.2 mm | No defects, but dimensional tolerance exceeded | REJECT | REJECT |
| 3 | 500.0 mm | Deep crack near hinge mounting hole and significant edge delamination | REJECT | REJECT |
| 4 | 500.0 mm | Ambiguous defect near hinge mounting hole | REVIEW | REVIEW |

All four observed verdicts matched the expected results.

### Test 1 — Acceptable Part

The measured dimension was within the allowed tolerance, and the reported minor surface scratches were acceptable under the customer policy.

Result: **ACCEPT**

### Test 2 — Dimensional Failure

The measured dimension exceeded the allowed tolerance by 0.7 mm.

The contract rejected the part through deterministic logic without requiring intelligent defect assessment.

Result: **REJECT**

### Test 3 — Structural Defects

The measured dimension was correct, but the inspection report identified a deep crack near the hinge mounting hole and significant edge delamination.

Both defects violated the acceptance policy.

Result: **REJECT**

### Test 4 — Ambiguous Defect

The measured dimension was correct, but the inspector could not determine whether the visible mark near the hinge mounting hole was a superficial scratch or a structural crack.

The contract identified insufficient information for a definitive acceptance or rejection.

Result: **REVIEW**

## On-Chain Transaction Evidence

### Test 1 — ACCEPT

- [Deployment transaction](https://explorer-studio.genlayer.com/tx/0x803d810889fce47f85dac86e1ce56d3597a0f2073a5009df70a3934a01027971)
- [Inspection transaction](https://explorer-studio.genlayer.com/tx/0x9c38d528ccb11923eb3561d6e9b455bfc144a2939c55de102ea6fdeca289af56)

### Test 2 — Dimensional REJECT

- [Deployment transaction](https://explorer-studio.genlayer.com/tx/0xdbd6ead7d4072ea7b5a78a53e74a3b30daf68b4c020412d1974731c74a987ce4)
- [Inspection transaction](https://explorer-studio.genlayer.com/tx/0x759cbced918a3844ae85ce05679235c904bbb6c38c22b137a7d756d28acca494)

### Test 3 — Defect REJECT

- [Deployment transaction](https://explorer-studio.genlayer.com/tx/0x0d95fcf193921991851ac7b21664825eca9c61f51ebe71d1a3b3898af52e6d30)
- [Inspection transaction](https://explorer-studio.genlayer.com/tx/0xba8be39ee99801b3d11b4bcd56018ffe360cab1e53d4b17dc5013372cc7297bd)

### Test 4 — REVIEW

- [Deployment transaction](https://explorer-studio.genlayer.com/tx/0x5ce4f5180d1009c1b25248251f01d6b985895405ff918708245fb72c87350fe1)
- [Inspection transaction](https://explorer-studio.genlayer.com/tx/0x33fc6677f496b5419915d0a5c2cb64ddeab6016487be4f25dd55f08385c0e6c1)

## How to Reproduce

1. Open [GenLayer Studio](https://studio.genlayer.com/).
2. Create a new Intelligent Contract.
3. Copy the source code from `cnc_quality_judge.py`.
4. Select Normal (Full Consensus) execution mode.
5. Deploy the contract using the following constructor parameters:

   - part_name: MDF Cabinet Door
   - target_um: 500000
   - tolerance_um: 500
   - defect_policy: No cracks, chips or delamination. Minor surface scratches are acceptable if they do not affect functionality.

6. Execute the `inspect()` method with a measured dimension and defect report.
7. Call `get_inspection()` to retrieve the stored inspection result.
8. Deploy a new contract instance for each independent inspection scenario.

### Example Inspection Reports

**ACCEPT**

Measured dimension: 500200

Minor superficial scratches are present. No cracks, chips or delamination. Functionality is not affected.

**Dimensional REJECT**

Measured dimension: 501200

No visible defects. The surface and edges are in good condition.

**Defect REJECT**

Measured dimension: 500000

A deep crack was found near the hinge mounting hole, along with significant edge delamination.

**REVIEW**

Measured dimension: 500000

A visible mark was found near the hinge mounting hole. It is unclear whether it is a superficial scratch or a structural crack. Further inspection is required.

## Potential Applications

The contract demonstrates a reusable approach to intelligent quality assessment in:

- CNC woodworking.
- Furniture manufacturing.
- Industrial quality control.
- Supplier acceptance inspections.
- Manufacturing dispute resolution.
- Customer-specific product acceptance policies.
- Digital manufacturing inspection records.

The same approach can be adapted to different materials, components, dimensional tolerances, and acceptance policies.

## Limitations and Future Improvements

This contract is a functional prototype rather than a complete industrial quality management system.

It evaluates submitted measurements and written inspection reports but does not independently verify the physical condition of manufactured parts.

The accuracy of the result depends on the quality and reliability of the supplied inspection data.

Strict equivalence may also require additional consensus handling when validators disagree on ambiguous reports.

Potential future improvements include:

- Independent inspector and customer roles.
- Multiple authorized inspectors.
- Photographic inspection evidence.
- Integration with digital measuring equipment.
- Batch inspection support.
- Structured defect classifications.
- Additional protection against adversarial inspection reports.
- Secondary inspection and dispute resolution workflows.

## Author

**MaestroCNC**

Inspired by practical experience in CNC woodworking and furniture manufacturing.

Deployed and manually tested in GenLayer Studio.

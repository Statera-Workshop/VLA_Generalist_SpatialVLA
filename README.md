# VLA_Generalist_SpatialVLA

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `control.action_policy` |
| Learning paradigm (method) | multi-stage (original training; inference only here) |
| weights_origin | public |
| evidence_level | not_applicable (inference only, not a TrainingRun) |
| S verdict | **pass** (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | public pretrained weights, inference only |
| Data | BridgeData V2 episodes (LeRobot conversion), open loop |
| Verdict | **pass** - below the mean action, repeated outputs equal |
| Metric | normalised action error, open loop (lower is better) = **0.4763** (reference: chance / trivial baseline = 0.7098) |
| Compute | 0.07 GPU-h on one RTX 4090, seed 777 |


## Notes

SpatialVLA 4B (Qu et al. 2025), Bridge fine-tune, action grid tokens and 3D position encoding from an estimated depth map; weights IPEC-COMMUNITY/spatialvla-4b-224-sft-bridge; 200 frames of 10 Bridge episodes; error per dimension [0.46, 0.41, 0.44, 0.65, 0.68, 0.54, 0.16], correlation [0.75, 0.81, 0.79, 0.5, 0.51, 0.62, 0.83]; peak VRAM 7.8 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/bridge4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/bridge4.py --model spatialvla
python - <<'EOF'
import json; print(json.load(open("runs/vla4_spatialvla/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.

# SCENE_Panoptic_MaskFormer

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.segmentation` |
| Learning paradigm (method) | supervised (original training; inference only here) |
| weights_origin | public |
| evidence_level | not_applicable (inference only, not a TrainingRun) |
| S verdict | **pass** (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 5).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | public pretrained weights, inference only |
| Data | KITTI-STEP validation sequences (every 10th frame) |
| Verdict | **pass** - above the reference, repeatable |
| Metric | mIoU (17 classes) = **0.6004** (reference: chance / trivial baseline = 0.0202) |
| Compute | 0.003 GPU-h on one RTX 4090, seed 777 |


## Notes

MaskFormer (Cheng et al. 2021), facebook/maskformer-swin-tiny-coco through transformers (weights CC BY-NC 4.0), semantic map from the panoptic model; 250 frames; IoU road 0.83, sidewalk 0.55, building 0.70, wall 0.12, fence 0.50, traffic light 0.57, traffic sign 0.04, vegetation 0.90, terrain 0.77, sky 0.88, person 0.63, car 0.78, truck 0.20, bus 0.68, train 0.90, motorcycle 0.54, bicycle 0.63; repeat agreement 1.00000; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/scene_infer.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/scene_infer.py --model maskformer
python - <<'EOF'
import json; print(json.load(open("runs/scene_maskformer/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.

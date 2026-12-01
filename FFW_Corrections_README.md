# FFW Vision - corrected Phase 2 evidence

Decision: NO-GO under criteria set after Phase 2 and before corrected evaluation.

- M4 independent AP50: 0.75340061; 1,200 held-out images.
- M5 held-out UFPR05 occupancy macro F1: 0.46428880; unknown rate: 0.69608831.
- Missing source annotations: 274 frames excluded, leaving 6,269 training / 1,721 validation / 4,152 test images.
- Do not describe known-camera validation as unseen-camera test performance.
- M4 primary scores use retained converted YOLO annotations without official ignored-region handling. Supplementary reference diagnostics do not replace primary AP.

Detector training resumed from its last checkpoint after an interruption; final model hashes are authoritative. Retraining is not promised to be bitwise identical.

The clean notebook reads saved evidence by default. Training and benchmarks are opt-in. Raw archives and original submitted model folders remain on team Drive. Corrected weights and ONNX exports remain in Feedback_Corrections/M4, M5 and M8. release_manifest.json records their exact paths and hashes.

Main artifacts: correction addendum PDF, clean notebook, source scripts, JSON/CSV metrics, review registers, annotated examples, full-service benchmark and acceptance verdict. Full visual checks and the verified video are preserved in the Drive evidence package.

Benchmark: CPU FP32, two intra-operation threads, batch 1; 20 warm-ups and 500 timed full localhost API requests per backend. Peak RSS covers the shared service process with both runtimes loaded. Post-run verification occurs after timing.

## Published correction files
The original Phase 1 and Phase 2 notebooks are retained. Use FFW_Phase2_Feedback_Corrections.ipynb for corrected evidence. FFW_Corrected_Metrics_and_Scripts.zip preserves result paths. The report PDF and Overleaf source bundle are corrected revisions. The report links may still reference the prior submission until the publishing commit is inserted in Overleaf.

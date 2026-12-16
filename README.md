# Lightweight Support Bracket

An ABS support bracket developed through topology studies, CAD iteration, finite-element analysis, and prototype testing. The final design uses a continuous web and a widened load-support transition.

**Final design:** 45.297 g CAD mass · 0.955 mm static deflection · 0.898 mm RMS at 20 Hz.

## Design Versions

| Version | Preview | CAD Mass (g) | Static Deflection (mm) | 20 Hz Response (mm RMS) | Static / Dynamic Score | CAD Downloads |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| V1 · Topology | <img src="previews/v1_preview.jpg" alt="V1 topology" width="135"> | 49.870 | 0.871 | 0.983 | 0.02302 / 0.02040 | [STEP (ZIP)](v1_topology.step.zip) · [STL](v1_topology.stl) |
| V2 · Open Rib | <img src="previews/v2_preview.jpg" alt="V2 open rib" width="135"> | 39.000 | 1.674 | 0.670 | 0.01532 / 0.03828 | [STEP](v2_open_rib.step) · [STL](v2_open_rib.stl) |
| V3 · Wide Joint | <img src="previews/v3_preview.jpg" alt="V3 wide joint" width="135"> | 49.897 | 0.7884 | 0.5765 | 0.02542 / 0.03476 | [STEP](v3_wide_joint.step) · [STL](v3_wide_joint.stl) |
| V4 · Ramp Toe | <img src="previews/v4_preview.jpg" alt="V4 ramp toe" width="135"> | 45.297 | 0.955 | 0.898 | 0.02312 / 0.02458 | [STEP](v4_ramp_toe.step) · [STL](v4_ramp_toe.stl) |

The static case applies a 1 kg load at the support point. The vibration case uses a 340 g payload with 0.3 g RMS base excitation. Dynamic deflection is the maximum resultant RMS displacement relative to the base.

Each score is `1 / (CAD mass × deflection)` in (g·mm)⁻¹. Higher values indicate a lighter or stiffer design for that case. V1–V3 use early screening restraints and omit self-weight. V4 uses mounting-bore restraints and includes self-weight, so the scores are descriptive rather than a controlled ranking across all versions.

The V1 STEP is a faceted export of the original STL. The other STEP files preserve the exported solid geometry.

## Final Design Verification

| Condition | V4 | Reference Bracket |
| --- | ---: | ---: |
| CAD mass | 45.297 g | 47.969 g |
| Static resultant deflection, 1 kg | 0.955 mm | 0.903 mm |
| Relative resultant displacement at 20 Hz | 0.898 mm RMS | 0.784 mm RMS |
| Relative resultant displacement at 22 Hz | 2.887 mm RMS | 2.007 mm RMS |

The matched comparison shows a 5.57% mass reduction, with higher predicted displacement in all three reported load cases. An independent self-weight-only check for V4 reported 0.02154 mm maximum resultant displacement.

[Design Specification](DESIGN_SPEC.md)


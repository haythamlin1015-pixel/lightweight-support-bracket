## Design Constraints

| Item | Requirement |
| --- | --- |
| Material | 3D-printed ABS. Use an effective isotropic density of 750 kg/m³ and a Young’s modulus of 1,200 MPa for the course evaluation. |
| Bracket mass | At most 60 g. |
| Maximum von Mises stress | At most 20 MPa under the specified loading conditions. |
| Static load location | The bucket holding point must be 200 mm from the fixed end. Provide a feature that securely holds the loaded bucket. |
| Fixture plate | 80 × 54 × 5 mm with two M6 mounting holes spaced 60 mm centre to centre. |
| Permitted design volume | Modify only the 195 × 30 × 44 mm design region shown in the brief. Preserve the geometry outside it. |
| Dynamic mass platform | 54 × 40 × 5 mm with four unthreaded M3 holes on a 32 × 48 mm centre-to-centre pattern, per the instructor’s correction. |

The brief recommends 0.6 mm of hole clearance for print assembly and enough space to fit the M6 fasteners.

## Load Cases and Deliverables

- **Static:** Support a 1 kg mass at the bucket holder.
- **Harmonic:** Mount a 340 g mass on the dynamic platform and apply 0.3 g RMS acceleration at 20 Hz.
- Model the bracket in SolidWorks or Creo. Use FEA to verify both load cases, submit the printable STL, and test the prototype in the lab.
- Document the design rationale, FEA method, lab procedure, measured results, discrepancies, and proposed improvements. Disclose any use of generative AI in the acknowledgements as required by the brief.

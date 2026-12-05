# Self-locking mechanical scissor jack

A manual lifting mechanism with a design load target of 150 kg. A horizontal power screw draws the side pivots of a four-arm linkage together, raising the saddle. The single-stage layout was selected for its low closed height and small part count.

![Single-stage jack with a horizontal drive screw, four pivoted arms, a crank and a base plate](scissor-jack.png)

## Geometry and design targets

| Parameter | Value |
| --- | --- |
| Arm length between pivot centers | 180 mm |
| Arm angle to the horizontal | 10 to 50 degrees |
| Calculated saddle height | 92.5 to 305.8 mm |
| Calculated vertical travel | 213.3 mm |
| Single-start trapezoidal screw | Tr16 x 4, lead 4 mm |
| Crank radius | 150 mm |

## Force and motion

For a centered vertical load W, the ideal symmetric linkage has screw tension W / tan(theta). At 150 kg and 15 degrees, this is approximately 5.49 kN. Under the assumed thread and collar friction, the calculated hand force is about 83 N at 15 degrees and 126 N at 10 degrees. The lowest position therefore exceeds the 120 N hand-force target at full design load.

The side-pivot spacing changes by about 123 mm over the modeled stroke, corresponding to approximately 31 screw turns. With an assumed thread friction coefficient of 0.14, the calculated effective friction angle (8.25 degrees) exceeds the lead angle (5.20 degrees), predicting static self-locking under that assumption.

## Verification status

These values are design calculations. A verified working-load rating would require structural checks, including arm buckling and joint strength, and documented physical tests.

## Revised design report

[Read the full engineering report (PDF, 16 pages)](scissor-jack-report.pdf).

The proposed revision uses 200 mm arms, 12 mm pivot pins, an Rg7 drive nut and an independent mechanical lock. Its calculated unloaded height is 92.57 mm. The proposed 150 kg lifting range begins at 133.53 mm and provides 202.89 mm of travel. These figures describe an untested revision; the prototype geometry and original friction assumptions are summarized above.

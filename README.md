# Crater and boulder detection in lunar imagery

**Project brief** · This repository contains the design and [license](LICENSE). Source code, labeled images and evaluation results have yet to be published.

The central challenge is distinguishing a crater rim from a raised object when both cast curved shadows. A useful first prototype would preserve the original image and show the evidence behind each candidate detection.

## Proposed image analysis

| Stage | Approach | What to check |
| --- | --- | --- |
| Prepare the image | Keep scale and illumination metadata, then normalize local contrast with OpenCV | Small surface features remain visible |
| Identify crater candidates | Find circular and elliptical edges across several scales | Partial rims and overlapping craters |
| Identify boulder candidates | Pair bright regions with nearby shadows along the illumination direction | Dark patches without a corresponding raised feature |
| Review detections | Overlay candidate outlines and export positions, sizes and labels in a Streamlit interface | A reviewer can trace each row back to the image |

## Evaluation plan

Split annotated examples by source scene before cropping. This keeps adjacent patches from appearing in both training and evaluation. Match each predicted object to at most one annotation and report precision and recall separately for craters and boulders.

The first review should include crowded terrain, low-angle lighting and small objects near the image resolution limit. Keep physical size estimates separate from pixel measurements unless a reliable ground scale is available.

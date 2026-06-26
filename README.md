# Image Evaluation & Quality Assessment Project

A self-directed QA practice project simulating the kind of image dataset review used to prepare training/validation data for computer vision and generative AI systems.

## Overview

I evaluated a curated sample of **28 images** — a deliberate mix of **14 real photographs** and **14 AI-generated images** — against a set of predefined quality guidelines. The goal was to identify visual inconsistencies, annotation errors, and quality issues, and document every review decision in a structured, auditable format.

The sample size (within a 25–30 image range) was kept intentionally small to prioritize careful, high-attention review and clear documentation over high-volume throughput.

## What's in this repo

| File | Description |
|---|---|
| [`tracker/Image_Evaluation_Tracker.xlsx`](tracker/Image_Evaluation_Tracker.xlsx) | Full row-by-row evaluation of all 28 images, with a live-formula summary dashboard and a guidelines reference tab |
| [`report/Image_Evaluation_Report.pdf`]([report/Image_Evaluation_Report.pdf](https://github.com/simanchal2003/Image-Evaluation-Quality-Assessment-Project/blob/main/Image_Evaluation_Report.docx)) | Written report covering methodology, findings, and recommendations |

## Methodology

Each image was scored against three core checks:

- **Resolution Check** — meets a minimum resolution/clarity threshold; free of disqualifying defects (motion blur, excessive noise, compression artifacts)
- **Annotation Accuracy** — existing labels/bounding boxes correctly and completely describe the visible content
- **Visual Consistency** — lighting, shadows, proportions, and perspective are internally coherent; for AI-generated images, also checked for anatomical and physical plausibility

Each check was scored **Pass / Minor Issue / Fail**. Every identified issue was assigned a **severity** (Low/Medium/High) and a final **decision** (Approved / Approved with note / Rejected / Flagged for re-review). Borderline cases were flagged for a second opinion rather than forced into a binary call.

## Key Results

| Metric | Result |
|---|---|
| Total images reviewed | 28 |
| Real images / AI-generated images | 14 / 14 |
| Approved (incl. approved with note) | 17 |
| Rejected | 10 |
| Flagged for re-review | 6 |
| Overall approval rate | 60.7% |
| Rejection rate — Real images | 28.6% |
| Rejection rate — AI-generated images | 42.9% |

**Key pattern:** AI-generated images were rejected at a meaningfully higher rate than real images, driven almost entirely by Annotation Accuracy and Visual Consistency failures (anatomically incorrect extremities, garbled embedded text, blended faces in multi-subject scenes, implausible physics) rather than resolution issues. Real images, by contrast, were rejected more often for capture-quality problems (motion blur, low-light noise, below-threshold resolution).

## Tools Used

- **Google Sheets / Excel** — structured evaluation tracker with filterable columns, conditional color-coding, and a live summary dashboard
- **ChatGPT** — cross-checking ambiguous cases and drafting consistent written review explanations
- **Word (.docx → PDF)** — final written report

## Notes

This was built as a practice/portfolio project to demonstrate image QA workflow and documentation skills, not as part of a paid engagement. Images were not sourced from any single dataset; the sample was assembled to represent a realistic spread of common quality issues across both real and AI-generated content.

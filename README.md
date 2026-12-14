# Urban Scene Object Detection Dataset

## Project Overview
A multi-class 2D bounding-box object detection dataset of street and urban scenes. 

* **Annotation Tool:** CVAT (Computer Vision Annotation Tool)
* **Task Type:** 2D Object Detection (Axis-Aligned Bounding Boxes)
* **Export Format:** COCO 1.0 (`instances_default.json`)
* **Dataset Scale:** [X] images / [Y] annotated object instances
* **Target Classes:** `PERSON`, `CAR`, `BICYCLE`, `DOG` (plus `FLAG` escalation for ambiguous cases)

---

## Annotation Preview
![CVAT Urban Object Detection Preview](examples/Object-detection-screenshot.png)

---

## Key Annotation Guidelines & Quality Standards
Full labeling rules are documented in [`docs/annotation_guide.md`](docs/annotation_guide.md).

---

## Repository Structure
* `data/instances_default.json` — Standard COCO 1.0 JSON export containing image dimensions, category IDs, and `[x, y, width, height]` bounding-box coordinates.
* `docs/annotation_guide.md` — Complete object detection specification, occlusion rules, and exclusion checklist.
* `examples/preview.png` — Visual screenshot of annotated bounding boxes inside CVAT.

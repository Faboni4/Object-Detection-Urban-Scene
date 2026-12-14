# Urban Scene Object Detection Dataset (CVAT / COCO 1.0)

## Project Overview
A multi-class 2D bounding-box object detection dataset of street and urban scenes. Built under strict computer vision quality guidelines, this dataset covers four core street classes (`PERSON`, `CAR`, `BICYCLE`, `DOG`) and demonstrates precision box tightness, visible-only occlusion boundaries, rider-vehicle separation, and negative filtering for reflections and non-real objects.

* **Annotation Tool:** CVAT (Computer Vision Annotation Tool)
* **Task Type:** 2D Object Detection (Axis-Aligned Bounding Boxes)
* **Export Format:** COCO 1.0 (`instances_default.json`)
* **Dataset Scale:** 36 images / 144 annotated object instances
* **Target Classes:** `PERSON`, `CAR`, `BICYCLE`, `DOG` (plus `FLAG` escalation for ambiguous cases)

---

## Annotation Preview
![CVAT Urban Object Detection Preview](examples/Object-detection-screenshot.png)

---

## Object Class Schema

| Class Label | Scope & Inclusion Criteria | Edge-Case Handling |
| :--- | :--- | :--- |
| **`PERSON`** | Real pedestrians, drivers, and riders | **Rider separation:** cyclists receive a `PERSON` box separate from their `BICYCLE`. |
| **`CAR`** | Real passenger automobiles and vehicles | Truncated vehicles extend cleanly to the exact image border. |
| **`BICYCLE`** | Real bicycles (parked or being ridden) | Boxed independently from the rider (`PERSON`); overlapping boxes allowed. |
| **`DOG`** | Real dogs in street or outdoor scenes | Excludes statues, toys, printed signs, or reflections in glass/water. |
| **`FLAG`** | Escalation label for unidentifiable objects | Applied instead of guessing when severe blur/occlusion prevents class certainty. |

---

## Key Annotation Guidelines & Quality Standards
Full labeling rules are documented in [`docs/annotation_guide.md`](docs/annotation_guide.md). Core standards applied:
* **2-Pixel Boundary Tightness:** Every bounding box tightly hugs the object's visible edges within a **~2-pixel margin** with zero empty padding.
* **Visible-Only Occlusion & Image-Edge Truncation:** Partially occluded objects are boxed around their **visible portion only** without extrapolating hidden parts; objects cut off by the frame border extend flush to the image edge.
* **Composite & Overlapping Separation:** Overlapping objects each receive individual boxes, and riders are separated into distinct `PERSON` and `BICYCLE` instances.
* **Strict Real-World & Size Filtering:** Non-real representations (posters, drawings, reflections, toys) and objects **smaller than 20 pixels** in width or height are excluded.

---

## Repository Structure
* `data/instances_default.json` — Standard COCO 1.0 JSON export containing image dimensions, category IDs, and `[x, y, width, height]` bounding-box coordinates.
* `docs/annotation_guide.md` — Complete object detection specification, occlusion rules, and exclusion checklist.
* `examples/preview.png` — Visual screenshot of annotated bounding boxes inside CVAT.

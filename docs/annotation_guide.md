# Object Detection Annotation Guidelines

## 1. Objective & Target Classes
Annotate real-world instances of four target classes using 2D axis-aligned bounding boxes in **CVAT**:
* **`PERSON`**
* **`CAR`**
* **`BICYCLE`**
* **`DOG`**

---

## 2. Geometry & Precision Rules
1. **Tight Bounding Boxes (~2px Tolerance):** Draw one rectangle per object so that all four box edges sit within **~2 pixels** of the object’s visible boundary, with no empty margin.
2. **Overlapping Objects:** Each object receives its own individual bounding box. Overlapping boxes are permitted whenever objects overlap in 2D space.
3. **Rider & Bicycle Separation:** A person riding a bicycle must be annotated as **two separate bounding boxes**—one **`PERSON`** box and one **`BICYCLE`** box.

---

## 3. Occlusion, Truncation & Ambiguity Rules
* **Visible Part Only (Occlusion):** If an object is partly hidden behind another object, box **only the visible portion**. Do not guess or extrapolate hidden parts.
* **Image-Edge Truncation:** If an object is cut off by the border of the image, extend the bounding box flush to the **exact image edge**.
* **Ambiguous Class Escalation (`FLAG`):** If severe blur, distance, or occlusion makes it impossible to determine the class with certainty, assign **`FLAG`** instead of guessing.

---

## 4. Exclusions (Do Not Label)
* **Non-Real Objects:** Label real physical objects only. Do **not** label pictures, posters, drawings, reflections (in windows, mirrors, or puddles), or toys/statues.
* **Minimum Size Threshold (`< 20px`):** Skip any object whose bounding box is **smaller than 20 pixels in width or height**.

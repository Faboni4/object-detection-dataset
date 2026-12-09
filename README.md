# Fruit Object Detection Dataset (CVAT / COCO 1.0)

## Project Overview
A 2D bounding-box object detection dataset of fruits annotated in **CVAT**. This project demonstrates precision bounding-box placement, instance separation in dense clusters, occlusion handling, and strict negative filtering for computer vision models.

* **Annotation Tool:** CVAT (Computer Vision Annotation Tool)
* **Task Type:** 2D Object Detection (Bounding Boxes)
* **Export Format:** COCO 1.0 (`instances_default.json`)
* **Target Classes:** `APPLE`, `BANANA`, `ORANGE`

---

## Annotation Preview
![CVAT Fruit Detection Preview](examples/image-detection-screenshot.png)

---

## Key Annotation Guidelines
Full quality-control rules are documented in [`docs/annotation_guide.md`](docs/annotation_guide.md).

---

## Repository Structure
* `data/instances_default.json`  Standard COCO 1.0 JSON export containing image metadata, category IDs, and `[x, y, width, height]` bounding-box coordinates.
* `docs/annotation_guide.md`  Complete Guideline specification and quality checklist.
* `examples/preview.png`  Visual screenshot of annotated bounding boxes inside CVAT.

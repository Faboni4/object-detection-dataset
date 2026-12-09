# Annotation Guidelines: Fruit Detection

## 1. Objective & Target Classes
Annotate real instances of three fruit classes using 2D axis-aligned bounding boxes in **CVAT**:
* **`APPLE`**
* **`BANANA`**
* **`ORANGE`**

---

## 2. Geometry & Precision Rules
1. **Tight Bounding Boxes:** Draw a tight rectangle around each fruit so that all four box edges sit within **~2 pixels** of the fruit's outer boundary.
2. **Individual Instance Separation:** Always assign **one bounding box per individual fruit**.
   * *Bunch Rule:* When bananas appear attached in a bunch, draw a separate bounding box for **each individual banana**, even when boxes overlap.

---

## 3. Edge Cases & Inclusion Rules
* **Occlusion (Partially Hidden Fruit):** When a fruit is partially blocked by another object or fruit, label **only the visible portion**—do not guess or extrapolate hidden boundaries.
* **Cut or Peeled Fruit:** Sliced, halved, or peeled apples, bananas, and oranges **are included** and labeled with their respective class.

---

## 4. Exclusions (Do Not Label)
* **Non-Real Objects:** Do **not** label printed pictures, illustrations, paintings, logos, or toy/artificial fruits.
* **Minimum Size Threshold:** Skip any fruit whose bounding box dimensions are **smaller than 20 pixels**.

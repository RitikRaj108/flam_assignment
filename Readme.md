# Interactive Bézier Curve with Physics & Sensor Control

**Author:** Ritik Raj
**Degree:** B.Tech (CSE)
**Institute:** IIIT Guwahati

---

## 📌 Project Overview

This project implements an **interactive cubic Bézier curve** that behaves like a **springy rope** and responds to **real-time input**.

* On **Web**, the curve reacts to **mouse movement / drag input**.
* On **iOS**, the curve responds to **gyroscope motion data**.

The goal of this assignment is to demonstrate understanding of:

* Bézier curve mathematics
* Tangent computation using derivatives
* Basic spring–damping physics
* Real-time rendering and input handling

All math, physics, and rendering logic is implemented **from scratch**, without using any prebuilt Bézier or physics libraries.

---

## 🧮 Bézier Curve Mathematics

A **cubic Bézier curve** is defined using four control points:

* **P₀** – Start point (fixed)
* **P₁** – Control point 1 (dynamic)
* **P₂** – Control point 2 (dynamic)
* **P₃** – End point (fixed)

The curve equation is:

```
B(t) = (1 − t)³ P₀
     + 3(1 − t)² t P₁
     + 3(1 − t) t² P₂
     + t³ P₃
```

Where `t ∈ [0, 1]`.

### Sampling the Curve

To render the curve smoothly:

* `t` is incremented in small steps (e.g. `0.01`)
* Each computed point `B(t)` is plotted on the canvas

This creates a visually smooth Bézier path.

---

## 🎯 Control Points & Interaction

### Fixed Points

* **P₀** and **P₃** remain fixed to anchor the curve.

### Dynamic Points

* **P₁** and **P₂** respond to user input:

#### Web

* Mouse position or drag input

#### iOS

* Gyroscope data (pitch, yaw, roll) using **CoreMotion**

Instead of snapping directly to input positions, a **spring physics model** is applied for natural motion.

---

## 🧲 Spring–Damping Physics Model

Each dynamic control point follows this equation:

```
acceleration = -k * (position − target) − damping * velocity
```

Where:

* `k` = spring stiffness
* `damping` = resistance factor

### Motion Update Steps

1. Compute acceleration
2. Update velocity
3. Update position

This creates:

* Smooth transitions
* Elastic, rope-like behavior
* Natural lag and overshoot

---

## 📐 Tangent Computation

Tangents are computed using the **derivative of the Bézier curve**:

```
B'(t) = 3(1 − t)² (P₁ − P₀)
      + 6(1 − t) t (P₂ − P₁)
      + 3 t² (P₃ − P₂)
```

### Visualization

* Tangents are calculated at regular `t` intervals
* Each tangent vector is:

  * Normalized
  * Scaled to a fixed length
  * Drawn as a short line segment

This helps visualize:

* Curve direction
* Smoothness
* Local geometry

---

## 🎨 Rendering Details

### What is Rendered

* Bézier curve path
* Control points (small circles)
* Tangent lines at multiple points

### Technologies Used

#### Web Version

* HTML Canvas
* Vanilla JavaScript
* `requestAnimationFrame()` for ~60 FPS

#### iOS Version

* Swift
* CoreMotion (gyroscope input)
* CADisplayLink for frame updates

---

## 🚫 Constraints Followed

✔ No use of prebuilt Bézier or physics libraries
✔ All math implemented manually
✔ Real-time interactivity maintained
✔ Clean separation of:

* Math logic
* Physics logic
* Rendering logic
* Input handling

---

## 📂 Project Structure (Web Example)

```
/index.html
/script.js   // Bézier math, physics, rendering, input
/README.md
```

---

## 🎥 Demo

A short screen recording (≤ 30 seconds) is included showing:

* Mouse interaction
* Springy control point motion
* Tangent visualization

---

## ✅ Conclusion

This assignment demonstrates a hands-on understanding of:

* Mathematical curve modeling
* Physics-based animation
* Interactive graphics programming

The result is a responsive, smooth, and visually intuitive Bézier curve simulation that behaves like a physical rope.

---

**Developed by:** Ritik Raj
**IIIT Guwahati**

# ⚡ CUDA-Accelerated Image Processing & ASCII Art Generator

This project implements several image processing techniques with a focus on **GPU acceleration using NVIDIA CUDA**.  
It compares CPU-only and GPU-accelerated performance for common operations, including **downsampling, Sobel edge detection, histogram equalization, and ASCII art conversion**.

---

## 📌 Project Overview
The goal is to demonstrate how **parallel computing with CUDA** can speed up pixel-by-pixel image transformations.  
A CPU baseline implementation is provided for performance comparison.

**Implemented operations:**
1. **Image Downsampling** — Reduce image resolution for faster processing.
2. **Sobel Edge Detection** — Detect edges using gradient magnitude.
3. **Histogram Equalization** — Improve image contrast.
4. **ASCII Art Conversion** — Convert images into character-based art.

---

## 🛠 Tech Stack
- **Languages:** C, CUDA C
- **Libraries:**
  - [`stb_image.h`] — header-only image loader
  - [`stb_image_write.h`] — header-only image writer
- **Tools:** NVIDIA CUDA Toolkit, GCC, NVCC

---

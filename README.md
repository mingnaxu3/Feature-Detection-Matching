# Feature-Detection-Matching

This repository contains an implementation of a **feature detection, description, and matching pipeline** built from scratch. The project focuses on identifying corresponding points between two images, a foundational step for tasks such as image alignment and panorama stitching.

## Project Overview

The goal of this project is to detect distinctive image features that are robust to translation, rotation, and illumination changes, describe those features in a compact form, and match them reliably across images.

The implementation avoids using built-in keypoint detection or matching functions, emphasizing a deep understanding of the underlying algorithms.

## Key Components

### 1. Feature Detection (Harris Corners)

* Implemented **Harris Corner Detection** from first principles.
* Computed image gradients using **3×3 Sobel filters**.
* Constructed the **Harris matrix** using Gaussian-weighted second-moment matrices.
* Calculated corner strength using:

  `c(H) = det(H) − 0.1 · (trace(H))²`
* Estimated feature orientation from image gradients.
* Selected keypoints via **local maxima detection** in a 7×7 neighborhood.

### 2. Feature Description

Two descriptors were implemented:

**a. Raw Patch Descriptor**

* Extracted raw **5×5 grayscale intensity patches** around each keypoint.
* Useful for baseline matching under pure translations.

**b. MOPS Descriptor (Simplified)**

* Implemented a simplified **Multi-Scale Oriented Patches (MOPS)** descriptor.
* Extracted a **40×40 window**, rotated it to a canonical orientation, and downsampled it to an **8×8 descriptor**.
* Used affine transformations (translation, rotation, scaling) with `cv2.warpAffine`.
* Normalized descriptors to **zero mean and unit variance** for robustness.

### 3. Feature Matching

* Matched features using **Sum of Squared Differences (SSD)**.
* Implemented the **ratio test** by comparing the closest and second-closest matches.
* Returned matches in the format `(index_image1, index_image2, score)`.
* Leveraged efficient distance computation using `scipy.spatial.distance.cdist`.

## Technologies Used

* **Python 3**
* **NumPy** for numerical computation
* **SciPy** for filtering and distance calculations
* **OpenCV** for affine image warping
* **Matplotlib** and **Pillow** for visualization and image handling

## Testing and Visualization

* Includes automated unit tests to verify correctness of individual components.
* A provided **Jupyter notebook** allows visualization of detected keypoints and feature matches.
* Code is evaluated numerically for accuracy and performance.

## Performance

* Designed to run efficiently under strict runtime constraints.
* Fully compliant with assignment rules prohibiting built-in feature detectors or matchers.

## Learning Outcomes

* Gained hands-on experience implementing core **computer vision algorithms**.
* Developed a strong understanding of **feature invariance**, **affine transformations**, and **descriptor normalization**.
* Strengthened skills in numerical programming, algorithm design, and performance-aware Python development.

---


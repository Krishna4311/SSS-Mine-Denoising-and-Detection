# SSS-Mine-Denoising-and-Detection
## Technical Overview
This project implements a Residual Attention U-Net designed for the structural enhancement of Side-Scan Sonar (SSS) imagery. The objective is to perform a physics-informed "Noise-to-Denoise" reconstruction, training the model to recognize man-made structural features despite heavy synthetic acoustic degradation.

### Part 1: Structural Enhancer
The current implementation utilizes a custom U-Net variant optimized for recovering the "Highlight-Shadow" pairs characteristic of underwater mines.

#### Architecture Specification:
- Backbone (Encoder): A 5-level contracting path using Residual Blocks with filters ranging from 64 to 1024. These residual connections preserve spatial gradients for small targets during successive downsampling stages.
- Neck (Bridge): A high-dimensional bottleneck featuring 1024 filters to capture complex acoustic texture representations.
- Head (Decoder + Attention): An expansive path utilizing Attention Gates. These gates leverage skip connections from the encoder to filter out seabed clutter and prioritize high-probability target regions before the final 512x512 reconstruction.

#### Physics-Based Noise Injection:
The model is trained against a noise cocktail derived from acoustic physics:
- Multiplicative Rayleigh Speckle: Simulates the granular interference inherent in sonar returns.
- Acoustic Striping: Replicates horizontal banding caused by sensor instability or signal dropouts.
- Gaussian Hiss and Beam Blur: Models electronic thermal noise and sensor resolution limits.

### Part 2: Detection Pipeline (Planned)
The next stage involves training a dedicated model to perform object localization and classification on the denoised outputs generated in Part 1.
- Proposed Model: YOLOv11 (Small/Medium)
- Selection Logic: YOLOv11 is intended for use due to its high inference speed and performance in detecting small objects in low-contrast environments.
- Implementation Strategy: The denoised images from the U-Net will serve as input to the YOLO backbone, ensuring the detector operates on clarified geometric shapes.
- Adaptability: This selection remains subject to change. Based on initial training results, the pipeline may pivot to a Transformer-based detector (DETR) or Symmetry-based Geometric Analysis if global context proves more critical for accurate localization.

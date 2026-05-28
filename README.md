# CUDA NPP Batch Image Processing Pipeline

A GPU-accelerated batch image processing pipeline built with NVIDIA's CUDA NPP (NVIDIA Performance Primitives) library. This project processes hundreds of images in parallel on the GPU, demonstrating enterprise-scale GPU computing for image transformation tasks.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Requirements](#requirements)
- [Project Structure](#project-structure)
- [Building the Project](#building-the-project)
- [Running the Project](#running-the-project)
- [Command Line Arguments](#command-line-arguments)
- [Dataset](#dataset)
- [Results](#results)
- [References](#references)

---

## Overview

This project implements a batch image processing pipeline using CUDA and the NPP library. It applies GPU-accelerated filters (such as box filter, Gaussian blur, or grayscale conversion) to large collections of images, demonstrating the performance benefits of GPU parallelism at enterprise scale.

The pipeline is designed to process:
- Hundreds of small images (e.g., 512×512 or smaller), or
- Tens of large, high-resolution images

All image processing operations are performed on the GPU using CUDA NPP library calls, with results written back to disk.

---

## Features

- Batch processing of multiple images using CUDA NPP
- GPU-accelerated image filters: box filter, Gaussian blur, grayscale conversion
- Command-line interface for flexible configuration
- Supports `.pgm` and `.jpg` image formats
- Outputs processed images alongside timing/performance logs
- Follows [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)

---

## Requirements

- NVIDIA GPU with CUDA Compute Capability 3.5+
- CUDA Toolkit 11.0 or later
- NPP library (included with CUDA Toolkit)
- CMake 3.18 or later
- GCC 7+ or MSVC 2019+
- OpenCV (optional, for `.jpg` support)

---

## Project Structure

```
CUDA-NPP-Batch-Image-Processing-Pipeline/
├── src/
│   ├── main.cpp           # Entry point, argument parsing
│   ├── pipeline.cu        # CUDA kernel and NPP processing logic
│   └── pipeline.h         # Pipeline class declarations
├── data/
│   ├── input/             # Input images go here
│   └── output/            # Processed output images written here
├── logs/                  # Execution logs and timing results
├── CMakeLists.txt         # Build configuration
├── Makefile               # Alternative build method
└── README.md
```

---

## Building the Project

### Using CMake (Recommended)

```bash
mkdir build && cd build
cmake ..
make -j$(nproc)
```

### Using Makefile

```bash
make
```

The compiled binary will be located at `build/cuda_npp_pipeline` (CMake) or `./cuda_npp_pipeline` (Makefile).

---

## Running the Project

### Basic Usage

```bash
./cuda_npp_pipeline --input data/input/ --output data/output/ --filter boxfilter
```

### Example with All Options

```bash
./cuda_npp_pipeline \
  --input data/input/ \
  --output data/output/ \
  --filter gaussian \
  --width 512 \
  --height 512 \
  --log logs/run.log
```

---

## Command Line Arguments

| Argument       | Description                                         | Default         |
|----------------|-----------------------------------------------------|-----------------|
| `--input`      | Path to the input image directory                   | `data/input/`   |
| `--output`     | Path to the output image directory                  | `data/output/`  |
| `--filter`     | Filter to apply: `boxfilter`, `gaussian`, `gray`    | `boxfilter`     |
| `--width`      | Image width (pixels)                                | `512`           |
| `--height`     | Image height (pixels)                               | `512`           |
| `--log`        | Path to output log file                             | `logs/run.log`  |

---

## Dataset

This project uses images from the [USC SIPI Image Database](https://sipi.usc.edu/database/database.php), which provides a large collection of grayscale and color images suitable for image processing research.

To populate the `data/input/` directory, download images from the dataset and place them there before running the pipeline.

You may also use any collection of `.pgm` or `.jpg` images as long as the dataset meets the volume requirement (hundreds of small or tens of large images).

---

## Results

Processed images are saved to `data/output/`. A sample execution log is available in `logs/run.log`, showing:

- Number of images processed
- Per-image GPU processing time
- Total pipeline execution time
- GPU device information

---

## References

- [CUDA NPP Documentation](https://docs.nvidia.com/cuda/npp/index.html)
- [USC SIPI Image Database](https://sipi.usc.edu/database/database.php)
- [CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html)
- [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)
- [Course Template Repository](https://github.com/PascaleCourseraCourses/CUDAatScaleForTheEnterpriseCourseProjectTemplate)

---

## Author

**Shanmuga Vasanth M**
Johns Hopkins University — CUDA at Scale for the Enterprise

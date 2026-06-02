# WRTNet-EFWI

Official implementation of **WRTNet-EFWI** for physics-informed unsupervised elastic full-waveform inversion.

This repository is associated with the manuscript:

**A Wavelet-Refined Transformer Network for Physics-Informed Unsupervised Elastic Full-Waveform Inversion**

The manuscript is currently being prepared for submission to **Computers & Geosciences**.

## Overview

Elastic full-waveform inversion is a high-resolution seismic imaging method, but it remains challenging due to strong nonlinearity, multiparameter coupling, and sensitivity to the initial model.

WRTNet-EFWI integrates a Transformer-based inversion network, a wavelet refinement module, and elastic wave-equation constraints. The method is designed for physics-informed unsupervised inversion of subsurface elastic parameters, including:

* P-wave velocity
* S-wave velocity
* Density

The complete source code, running scripts, and reproducible examples will be uploaded after further organization of the experimental materials.

## Environment

The code was tested in the following environment:

* Operating system: Ubuntu under WSL
* GPU: NVIDIA GeForce RTX 4060 Laptop GPU
* NVIDIA driver: 576.28
* CUDA version shown by NVIDIA-SMI: 12.9
* Python: 3.10.13
* Conda: 25.3.1
* PyTorch: 2.6.0+cu124
* PyTorch CUDA: 12.4
* TensorFlow: 2.21.0
* Deepwave: 0.0.23
* PyWavelets: 1.8.0
* NumPy: 1.26.4
* SciPy: 1.15.3
* Matplotlib: 3.10.5
* Pandas: 2.2.2

## Installation

The complete dependency files will be provided in this repository.

After the environment files are uploaded, the environment can be created using:

```bash
conda env create -f environment.yml
conda activate tf_gpu_215
```

Alternatively, dependencies can be installed using:

```bash
pip install -r requirements.txt
```

## Repository Status

This repository is currently under preparation.

The following materials will be released:

* Full source code of WRTNet-EFWI
* Training and testing scripts
* Forward modeling and inversion examples
* Environment configuration files
* Instructions for reproducing the main experiments
* Example data or data preparation instructions

## Citation

If you use this repository or find this work helpful, please cite the related manuscript once it becomes available.

```bibtex
@article{yan2026wrtnet,
  title   = {A Wavelet-Refined Transformer Network for Physics-Informed Unsupervised Elastic Full-Waveform Inversion},
  author  = {Yan, Binpeng and Pan, Rui and Wang, Yongliang},
  journal = {Computers & Geosciences},
  year    = {2026},
  note    = {Manuscript under preparation}
}
```

## License

This project is released under the MIT License.

# 🧬 Dense Autoencoder on MNIST (Keras)

![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?logo=tensorflow&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)

An introduction to **representation learning**: a fully-connected autoencoder that compresses 28×28 MNIST digits (784 values) into a **32-dimensional latent space** and reconstructs them. The notebook is annotated in English and Arabic.

## Architecture

```
Encoder: 784 ─► Dense 128 (ReLU) ─► Dense 64 (ReLU) ─► Dense 32  (latent code)
Decoder:  32 ─► Dense 64 (ReLU) ─► Dense 128 (ReLU) ─► Dense 784 (Sigmoid)
```

| Setting | Value |
|---|---|
| Loss | Binary cross-entropy (pixels normalized to [0,1]) |
| Optimizer | Adam |
| Training | 20 epochs, batch 256, validated on the MNIST test set |
| Compression | 784 → 32 (≈24.5×) |

## What's inside [`mnist_dense_autoencoder.ipynb`](mnist_dense_autoencoder.ipynb)

1. Load, normalize and flatten MNIST
2. Build encoder / decoder / autoencoder with the Keras Functional API
3. Train and plot train vs. validation loss
4. Encode and decode test digits and compare originals with reconstructions

## Applications & next steps

Dimensionality reduction · denoising (add noise to inputs) · anomaly detection (high reconstruction error) · extend to a **convolutional** or **variational (VAE)** autoencoder.

## Author

**Ahmed Ashraf AbdelTawab**, AI Engineer · [LinkedIn](https://www.linkedin.com/in/ahmed-ashraf-aa00b5304) · [Kaggle](https://www.kaggle.com/ahmedashraf299)

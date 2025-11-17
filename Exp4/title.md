Title:
Generative Modeling using Variational Autoencoders (VAE)

Objective:
To implement a VAE that learns a probabilistic latent space and generates new samples, and compare its generative power with a basic autoencoder.

Problem Statement:
An autoencoder learns compact latent representations but lacks generative ability. The task is to build a VAE that models latent distributions and generates realistic new samples.

Implementation should include:

Data Preparation (MNIST/Fashion-MNIST).

Model Design

Encoder → outputs mean & variance.

Latent space sampling using reparameterization trick.

Decoder reconstructs data.

Training

Use reconstruction loss + KL divergence.

Evaluation

Compare VAE vs. standard Autoencoder.

Visualize generated samples.

Plot latent space representation.

Expected Deliverables:

Python code for VAE and Autoencoder.

Sample images generated.

Latent space visualization.

Dataset Options:

MNIST / Fashion-MNIST.
---
layout: archive
title: "Research and Software"
permalink: /portfolio/
author_profile: true
---

## FHE bootstrapping for encrypted inference

I worked on faster bootstrapping for LWE and RLWE ciphertexts and applied it to inference with discretized neural networks. The implementation achieved 3.08 ms bootstrapping with a 2.47 MB bootstrapping key at the 128-bit security level. [Published paper](https://doi.org/10.1049/ise2/7097351)

## Multi-key FHE bootstrapping

I contributed to the design and OpenFHE implementation of two NTRU-based multi-key bootstrapping schemes, including optimizations to key switching and blind rotation. [ASIACRYPT 2024 paper](https://doi.org/10.1007/978-981-96-0875-1_8) · [Source code](https://github.com/SKLC-FHE/MKFHE)

## Fast blind rotation research software

After the CRYPTO 2023 paper *Fast Blind Rotation for Bootstrapping FHEs* was accepted, I collaborated with its authors to rewrite its NTRU-based bootstrapping implementation in C++ using OpenFHE. [Source code](https://github.com/SKLC-FHE/CHIFHE)

## OpenFHE contributions

I reported a Gaussian sampling parameter mismatch in LWE key generation and contributed documentation corrections incorporated upstream. [Issue and fix discussion](https://github.com/openfheorg/openfhe-development/pull/661) · [Merged documentation change](https://github.com/openfheorg/openfhe-development/pull/659)

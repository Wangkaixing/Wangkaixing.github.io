---
permalink: /
title: "About"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am Kaixing Wang, a cryptography researcher interested in **fully homomorphic encryption (FHE)**, efficient bootstrapping, and privacy-preserving machine learning. I received an M.Eng. in Electronic Information from the University of Chinese Academy of Sciences (UCAS) in 2025. During my master's studies, I conducted research at the State Key Laboratory of Cryptology in Beijing. I am currently a cybersecurity engineer at ChinaBond Fintech Information Technology Co., Ltd.

My research has focused on practical FHE bootstrapping, including NTRU-based constructions, multi-key FHE, and encrypted inference. I am interested in pursuing a PhD in cryptography and privacy-preserving computation.

[Download my CV](/files/cv.pdf) · [Email me](mailto:ucaswkx@gmail.com) · [GitHub](https://github.com/Wangkaixing) · [ORCID](https://orcid.org/0009-0008-2259-1354)

## Research highlights

- **Faster bootstrapping for encrypted inference.** I developed an improved LWE/RLWE bootstrapping framework with a smaller key-switching key. At the 128-bit security level, our implementation achieved 3.08 ms bootstrapping with a 2.47 MB bootstrapping key. We also evaluated a discretized neural network with OpenFHE on 10,000 MNIST test images. [Paper](https://doi.org/10.1049/ise2/7097351)
- **Multi-key FHE.** I contributed to the design and C++ implementation of NTRU-based bootstrapping schemes for multi-key FHE. [Paper](https://doi.org/10.1007/978-981-96-0875-1_8) · [Code](https://github.com/SKLC-FHE/MKFHE)
- **Research software.** I collaborated on an OpenFHE implementation of NTRU-based bootstrapping for *Fast Blind Rotation for Bootstrapping FHEs* (CRYPTO 2023). [Code](https://github.com/SKLC-FHE/CHIFHE)

## Education

- **University of Chinese Academy of Sciences**, M.Eng. in Electronic Information, 2022–2025.
- **Xiamen University**, B.Sc. in Computer Science, 2018–2022.

## Selected publications

1. **Kaixing Wang**, Binwu Xiang, Jiang Zhang, Yi Deng, and Dengguo Feng. “Improved FHE Bootstrapping and Its Applications in Discretized Neural Networks.” *IET Information Security*, 2025. [DOI](https://doi.org/10.1049/ise2/7097351)
2. Binwu Xiang, Jiang Zhang, **Kaixing Wang**, Yi Deng, and Dengguo Feng. “NTRU-Based Bootstrapping for MK-FHEs Without Using Overstretched Parameters.” *ASIACRYPT*, 2024. [DOI](https://doi.org/10.1007/978-981-96-0875-1_8)

[See publication details](/publications/)

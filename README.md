# [SLT Workshop 2026] Precision-Varying Prediction (PVP): Robustifying ASR Systems Against Adversarial Attacks.

We propose a novel precision-randomization defense to improve the adversarial robustness of neural network-based ASR systems.
We show that variations in numerical precision can be used to detect adversarial examples and enhance model robustness.

This paper [Precision-Varying Prediction (PVP): Robustifying ASR Systems Against Adversarial Attacks](https://arxiv.org/abs/2305.17000) has been accepted to SLT Workshop 2026. A demo with a selection of benign, adversarial, and noisy data employed in our experiments is available online: [PVP Demo](https://matiuste.github.io/Distriblock_demo/).
> With the increasing deployment of automated and agentic systems, ensuring the adversarial robustness of automatic speech recognition (ASR) models has become highly relevant.
> We observe that changing the numerical precision of an ASR model during inference reduces the likelihood of adversarial attacks to succeed.
> We take advantage of this fact to make models more robust simply by randomly sampling the precision during prediction.
> Moreover, this insight can be turned into an adversarial example detection strategy by implementing a simple Gaussian classifier that thresholds the differences between outputs of models run with different precision.
> To further enhance security boundaries, we combine the approach with an existing uncertainty-based defense mechanism, which forces adaptive adversaries to introduce highly perceptible noise to bypass detection.
> An experimental analysis across various ASR models, languages, and attack types demonstrates a significant increase in adversarial robustness, competitive detection capabilities, and resistance to adaptive threats.

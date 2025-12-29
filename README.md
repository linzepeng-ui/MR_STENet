# MR_STENet
This repository contains the official implementation of **MR-STENet**, a lightweight and noise-robust acoustic fingerprinting framework for unmanned aerial vehicle (UAV) identification and authentication at the edge side.

The proposed method addresses the challenges of UAV identification under complex acoustic environments and resource-constrained deployment scenarios. By integrating **multi-resolution time–frequency analysis**, **compact spatio-temporal embedding learning**, and **efficient temporal aggregation**, MR-STENet is able to extract discriminative UAV acoustic fingerprints while maintaining low computational complexity.

Specifically, the framework employs multi-resolution spectral representations to capture UAV-specific harmonic structures across different time–frequency scales, followed by a lightweight embedding network that jointly models local spectral patterns and long-range temporal dependencies. To further enhance generalization and deployment efficiency, a teacher–student knowledge distillation strategy is adopted, enabling the compact model to inherit discriminative knowledge from a higher-capacity teacher network.

MR-STENet supports both **closed-set identification** and **open-set authentication** scenarios, making it suitable for real-world aerial security applications such as unauthorized UAV detection and edge-based monitoring systems.

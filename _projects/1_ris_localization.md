---
layout: page
title: Near-Field RIS Localization & SLAM
description: Locating users and mapping the environment with reconfigurable intelligent surfaces
importance: 1
category: research
---

Reconfigurable intelligent surfaces (RIS) are large, low-cost arrays that can reshape the radio environment. When users are close to a large RIS, the wavefront becomes spherical (the _near-field_ regime), which carries both angle and distance information in a single snapshot.

My work exploits this structure for **single-anchor localization** and **simultaneous localization and mapping (SLAM)**. A key challenge is that the RIS-reflected path and the direct/multipath components overlap. We proposed classifying signal paths in a two-dimensional domain to separate the RIS path before estimating position, and extend this to joint mapping of scatterers.

**Topics:** near-field channel modeling · path classification · Cramér–Rao bounds · RIS-aided SLAM

Related: {% cite kang2025nearfield kang2026spawc choe2026nfslam kang2022globecom %}

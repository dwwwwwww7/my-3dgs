# WACV 2027

> **最后更新**： 2026-11-29 05:38:28

本页面包含 2027 年 WACV 会议的论文列表。

## 1. GC-GS: Optimizing 3D Gaussian Splatting with Gradient Conflict as a Geometry Signal

- **作者**: Chenhao Zhang, Fengze Zhang, Fengqing Zhu
- **发布时间**: 2026-11-18
- **arXiv链接**: [arXiv:2611.28111v1](http://arxiv.org/abs/2611.28111v1)
- **说明**: WACV2027
- **英文摘要**: 3D Gaussian Splatting (3DGS) is commonly optimized with multiple reconstruction losses, which naturally forms a multi-objective optimization problem. This issue becomes more pronounced when perceptual losses are introduced to improve visual quality, as different objectives may impose competing update directions on Gaussian primitives and make it difficult to simultaneously improve fidelity, perceptual quality, and representation efficiency. Based on this view, we reformulate 3DGS training as a multi-objective optimization problem and derive selective conflict-aware position updates that reduce interference between competing objectives while preserving the contribution of each loss. We further observe that gradient conflicts persist throughout training and are most severe in Gaussian position parameters, indicating that objective conflict is closely tied to geometry optimization. We therefore treat position-gradient conflict as a geometry-aware signal to guide densification and pruning. Experiments show that our method achieves better rendering performance while improving representation compactness and rendering efficiency over existing 3DGS variants.

---

## 2. Reconstruct What You Can: Distractor-free 4D Gaussian Splatting

- **作者**: Joel Julin, Liuyue Xie, Ananya Bal et al.
- **发布时间**: 2026-11-12
- **arXiv链接**: [arXiv:2611.16259v1](http://arxiv.org/abs/2611.16259v1)
- **说明**: Accepted at WACV 2027
- **英文摘要**: Dynamic reconstruction from casual video must preserve valid subject motion while suppressing transient occluders, shadows, and volumetric effects. Existing methods either suppress valid motion through static-scene assumptions or model all observations jointly, producing ghosting and unstable geometry. We introduce ReCan-GS, a 4D Gaussian Splatting framework that separates coherent scene content from inconsistent observations. It derives a Jacobian-based deformation-sensitivity score from the learned deformation field, using it as an empirical proxy for reconstruction ambiguity. The score guides separation into dynamic Core Gaussians and per-view Distractor Gaussians, or post-hoc pruning of sensitive Core Gaussians. The same criterion supports removal of spatial occluders, photometric artifacts, and evolving smoke or fog without masks, pretrained segmenters, or medium-specific supervision. Experiments on synthetic and real dynamic scenes and synthetic smoke/fog scenes demonstrate its usefulness across the evaluated distractor regimes.

---

## 3. PLS-GS: Probabilistic Lidar Scaffolds for Compact, Surface-Aligned Gaussian Splatting

- **作者**: Krishnan Harikumar, Alejandro Fontan, Thierry Peynot, Emili Hernández, Niko Sünderhauf
- **发布时间**: 2026-11-07
- **arXiv链接**: [arXiv:2611.10699v1](http://arxiv.org/abs/2611.10699v1)
- **代码链接**: [GitHub](https://github.com/k-harikumar/PLS-GS)
- **说明**: Accepted to WACV 2027. Main paper and supplementary material. Code: https://github.com/k-harikumar/PLS-GS
- **英文摘要**: While 3D Gaussian Splatting (3DGS) is typically optimized from images only, many robotics and mapping applications provide both camera and high-definition LiDAR data, combining rich visual appearance with accurate geometric structure. We introduce PLS-GS, a probabilistic LiDAR scaffold for Gaussian Splatting that exploits this complementary sensing setting to construct a compact 3DGS representation aligned to the measured surface. PLS-GS fits a Hierarchical Gaussian Mixture Model jointly over position and color, yielding a continuous and adaptive scaffold that eliminates the need for discrete scene partitioning such as voxel grids or octrees. The fitted mixture then guides the renderable 3DGS Gaussians: each rendering Gaussian is associated with a GMM component and constrained in the local surface frame induced by that component's covariance. A Mahalanobis support loss bounds the deviation of the rendering Gaussians from the corresponding LiDAR-derived surface. Across five large outdoor scenes, PLS-GS places primitives markedly closer to the LiDAR measurements than both image- and LiDAR-initialized baselines, while employing substantially fewer primitives, yielding a considerably more compact model and faster rendering. At matched capacity, PLS-GS places primitives closer to the LiDAR measurements, with comparable rendering quality. Code is available at https://github.com/k-harikumar/PLS-GS.

---

## 4. CrossPressor: Scalable Cross-View Fusion for Feed-Forward 3D Gaussian Splatting

- **作者**: Yuxi Hu, Wenhao Dong, Jun Zhang, Friedrich Fraundorfer
- **发布时间**: 2026-11-04
- **arXiv链接**: [arXiv:2611.06258v1](http://arxiv.org/abs/2611.06258v1)
- **说明**: Accepted to WACV 2027
- **英文摘要**: Feed-forward 3D Gaussian Splatting (3D-GS) becomes increasingly difficult to scale to long multi-view sequences. Anchor-based compression methods such as ZPressor alleviate representation growth by decoding Gaussians only from a compact set of anchor feature maps, but keeping these anchors fixed forces each one to aggregate an increasing number of support views. We identify this representation--fusion mismatch and introduce \textbf{CrossPressor}, a training-free method for scalable anchor-based fusion. CrossPressor preserves all decoder-facing anchor queries while constraining the view-growing support sequence through coverage-cycled evidence routing, distributing retained spatial evidence across support views and fusion layers while keeping all support views represented. Routing before K/V projection, together with joint context packing, further reduces support-side fusion cost without retraining. CrossPressor maintains reconstruction quality close to dense fusion while achieving up to $26.12\times$ faster cross-view fusion and $1.43\times$ end-to-end acceleration on long input sequences. Our project page is at: https://yuhsihu.github.io/CrossPressor.

---

## 5. MoRE-GS: Motion-Regime Experts for Future Gaussian Splatting

- **作者**: Shima Salehi, Joshua Peeples
- **发布时间**: 2026-10-30
- **arXiv链接**: [arXiv:2611.00375v2](http://arxiv.org/abs/2611.00375v2)
- **说明**: Accepted at IEEE/CVF WACV 2027
- **英文摘要**: Future dynamic novel-view synthesis requires extrapolating multiple motion regimes within the same scene. A single dynamics model may not simultaneously represent stationary regions, coordinated motion, local interactions, and articulated trajectories. We introduce Motion Regime Expert Routing for Gaussian Splatting (MoRE-GS), a causal, render-aware framework for forecasting dynamic 3D Gaussian scenes. MoRE-GS freezes a Gaussian representation reconstructed exclusively from the observed temporal prefix and forecasts its control-keypoint motion using four complementary experts: persistence, a coefficient-space Transformer, a graph convolutional network, and a structured Transformer with rigid and non-rigid motion constraints. A compact routing table assigns expert mixtures across soft motion groups and forecast-horizon bins, while a persistence gate suppresses unreliable extrapolation. Across D-NeRF and HyperNeRF scenes, MoRE-GS achieves improved performance against other methods, and these results demonstrate that renderer-calibrated composition of complementary motion predictors improves causal dynamic Gaussian forecasting across heterogeneous motion regimes.   Project page: https://advanced-vision-and-learning-lab.github.io/MoRE-GS-website/

---


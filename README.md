# StateSSC: Historical Three-State Decomposition for Temporal Semantic Scene Completion

## Abstract

Camera-based temporal semantic scene completion (SSC) uses historical observations to recover scene content missing from the current view. Although pose alignment establishes spatial correspondences across frames, historical candidate information can still exhibit different geometric relationships with the currently observed surface. Existing temporal methods often compress these candidates into a single representation, thereby obscuring their distinct roles in current-scene inference. To address this limitation, we propose a current-centric SSC framework for improving current-scene inference through more effective use of historical information. Specifically, it compares pose-aligned historical depth candidates with the current depth distribution and assigns each candidate to one of three geometric states based on its position relative to the current surface: *front*, *surface*, or *behind*. To preserve these states during voxelization, we design a State-Aware Voxel Aggregation (SAVA) module that performs intra-frame voxelization and inter-frame aggregation. We further introduce a State-Guided History Refinement (SGHR) module that refines historical voxel representations according to their states and fuses them with current-frame voxel representations for the final voxel representation. Experiments on SemanticKITTI and SSCBench-KITTI-360 demonstrate competitive geometric and semantic completion performance.

## Framework

![Overview of the StateSSC framework](assets/framework.png)

The shared foundation encoder extracts context features and depth distributions from the current and historical images. The current image is lifted into a voxel representation. The historical path uses the fifth and tenth preceding frames and proceeds through three stages:

1. **Historical Information Decomposition (HID)** compares pose-aligned historical depth candidates with the current depth distribution and estimates their *front*, *surface*, and *behind* states.
2. **State-Aware Voxel Aggregation (SAVA)** retains the three states during within-frame voxelization and across-frame aggregation, while preserving historical information whose state cannot be determined from the current observation.
3. **State-Guided History Refinement (SGHR)** refines the state-specific historical voxels and fuses the reconstructed historical representation with the current voxel representation for SSC prediction.

At each image location, the method retains the four most probable historical depth candidates.

## Implementation Details

### HID: Geometric relation kernels (Eq. 1)

Let $x=d-d_{t-i}^{j}$ be the current depth hypothesis minus the reprojected historical depth. The surface Gaussian has standard deviation $h$, one depth bin ($0.5\,\mathrm{m}$).

$$
\begin{aligned}
g_{\mathrm{surface}}(x) &= \exp\!\left[-\tfrac12(x/h)^2\right],\\
g_{\mathrm{front}}(x) &= [1-g_{\mathrm{surface}}(x)]\,\sigma(x/h),\\
g_{\mathrm{behind}}(x) &= [1-g_{\mathrm{surface}}(x)]\,[1-\sigma(x/h)],
\end{aligned}
$$

Here $\sigma$ is the sigmoid. The kernels are nonnegative and sum to one. Averaging over the current depth distribution and applying the projection mask gives $\sum_r q_{t-i,j}^{r}\leq1$.

### SAVA: Temporal decay and the unobserved residual (Eqs. 2–3)

After within-frame normalization, frame $t-i$ receives weight $w_i=2^{-i/5}$, with a five-frame half-life. The weights are normalized over valid frames. When both selected frames are valid, offsets 5 and 10 receive normalized weights $2/3$ and $1/3$.

The total and state-specific features share the same candidates, voxel normalization denominator, temporal weights, and linear smoothing. Thus $H^u=H-\sum_r H^r$ is equivalent to aggregating with the nonnegative residual weight $1-\sum_r q_{c,r}$. Candidate features can be negative, so $H^u$ can contain negative values. The reconstruction network processes $H^u$ alongside the three refined state features.

### Training: Size-aware cosine margin (Eq. 4)

For an occupied, labeled voxel $v$, $\ell_{v,e}^{+}$ and $\ell_{v,e}^{-}$ count consecutive voxels with the same ground-truth label in the two directions of axis $e$. Both counts include $v$.

$$
S_v=\max_{e\in\{x,y,z\}}\left(\ell_{v,e}^{+}+\ell_{v,e}^{-}\right),
\qquad
m_v=0.2\exp(-S_v/8).
$$

The margin applies only to the ground-truth class.

## Qualitative Results

The four-way comparison on SemanticKITTI sequence 08 shows the ground truth alongside FoundationSSC, HTCL-S, and StateSSC. In the illustrated scenes, StateSSC preserves the main road layout and roadside vehicles; fine vegetation remains less complete than the ground truth.

![Ground truth, FoundationSSC, HTCL-S, and StateSSC (ours)](assets/semantickitti_08_four_way_preview.gif)

### Static comparison

![Ten qualitative comparisons on SemanticKITTI sequence 08](assets/semantickitti_08_qualitative_10.png)

## Quantitative Results

### SemanticKITTI hidden test set

![Class-wise results on the SemanticKITTI hidden test set](assets/semantickitti_test_table.png)

StateSSC achieves **51.21% IoU** and **21.10% mIoU** on the hidden test set. Strong class-wise results for road, building, vegetation, and terrain show its ability to recover extensive surfaces and scene structures.

### SemanticKITTI validation set

![Class-wise results on the SemanticKITTI validation set](assets/semantickitti_val_table.png)

On the held-out sequence 08, StateSSC achieves **50.57% IoU** and **21.76% mIoU**. The close agreement with the hidden-test scores supports good generalization across SemanticKITTI sequences.

### SSCBench-KITTI-360 test set

![Class-wise results on the SSCBench-KITTI-360 test set](assets/kitti360_test_table.png)

StateSSC achieves **49.27% IoU** and **22.07% mIoU** on SSCBench-KITTI-360, with strong class-wise results for road, parking, terrain, fence, pole, and traffic sign. Its performance on a second benchmark supports the applicability of the temporal design across dataset settings. Across these evaluations, the structural results are consistent with preserving distinct surface-related historical information through state-aware aggregation and refinement.

### Single-GPU Inference Performance Results

| Method | Total Parameters (M) | Trainable Parameters (M) | Mean Inference Time (s/frame) ↓ | Peak Inference Memory (MiB) ↓ |
|---|---:|---:|---:|---:|
| FoundationSSC | 440.882 | 63.785 | 1.962 | 4514.0 |
| StateSSC V4 | 441.229 | 64.131 | 1.973 | 4601.7 |

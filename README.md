# RiceMamba-DETR

**RiceMamba-DETR: Efficient Rice Disease Detection via Hybrid Mamba-Transformer Architecture with Cross-Scale Feature Aggregation and Large-Scale Dataset**

## Overview

RiceMamba-DETR is a novel hybrid detection framework that integrates Mamba-based selective state-space modeling with Transformer decoder architecture for efficient and accurate rice disease detection. The model achieves state-of-the-art performance on rice disease detection while maintaining real-time inference speed.

## Key Features

- **RiceMamba-DETR**: Hybrid Mamba-Transformer architecture with linear complexity O(N)
- **Cross-Scale Feature Aggregation (CSFA)**: Mamba-based cross-scale feature fusion
- **Selective Feature Scanning (SFS)**: Bidirectional SS2D mechanism for spatial context aggregation
- **Multi-Scale Context Aggregation (MSCA)**: Depthwise separable convolutions with parallel attention
- **Separable Dynamic Decoder**: Dynamic convolution attention for improved localization
- **Hierarchical Focal Quality Loss (HFQL)**: Novel loss function for class imbalance handling

## Performance

| Dataset | Model | mAP@50 | mAP@50:95 | FPS |
|---------|-------|--------|-----------|-----|
| RiceDisease-55K | RiceMamba-M | **82.6%** | **42.8%** | 72.6 |
| RiceDisease-55K | RiceMamba-S | 80.8% | 41.2% | 95.3 |
| PlantDoc | RiceMamba-M | **78.3%** | **38.9%** | 72.6 |
| PlantVillage | RiceMamba-M | **99.2%** | **72.8%** | 72.6 |

## RiceDisease-55K Dataset

We introduce **RiceDisease-55K**, a large-scale rice disease detection dataset containing **55,070 images** across **10 categories**:

| Category | Images | Percentage |
|----------|--------|------------|
| Blast | 8,245 | 15.0% |
| Downy Mildew | 7,567 | 13.7% |
| Streak | 6,456 | 11.7% |
| Tungro | 6,408 | 11.6% |
| False Smut | 6,234 | 11.3% |
| Brown Spot | 5,856 | 10.6% |
| Sheath Blight | 5,245 | 9.5% |
| Blight | 5,124 | 9.3% |
| Dead Heart | 2,412 | 4.4% |
| Normal | 1,523 | 2.8% |

### Dataset Download

📥 **Download Link**: [Baidu Netdisk](https://pan.baidu.com/s/1-w1GZLtscq9-VIJ7UKsTUw?pwd=zgjr)

**Password**: `zgjr`

### Dataset Structure

```
RiceDisease-55K/
├── train/
│   ├── images/
│   └── labels/
├── val/
│   ├── images/
│   └── labels/
└── test/
    ├── images/
    └── labels/
```

- **Training set**: 44,056 images (80%)
- **Validation set**: 5,507 images (10%)
- **Test set**: 5,507 images (10%)

### Annotation Format

Annotations are provided in YOLO format:
```
<class_id> <x_center> <y_center> <width> <height>
```

## Code Availability

⚠️ **Note**: The source code will be released upon paper acceptance.

## Citation

If you find this work useful, please cite our paper:

```bibtex
@article{guo2025ricemamba,
  title={RiceMamba-DETR: Efficient Rice Disease Detection via Hybrid Mamba-Transformer Architecture with Cross-Scale Feature Aggregation and Large-Scale Dataset},
  author={Guo, Zicheng and He, Guandi and Ye, Zihao and Huang, Jingwen and Ding, Ruohan and Chen, Yihan and He, Tengbing},
  journal={},
  year={2025}
}
```

## License

This dataset is released for academic research purposes only. Commercial use is prohibited without permission.

## Contact

For questions or issues, please contact:
- **Corresponding Author**: Guandi He (gdhe@gzu.edu.cn)
- **Affiliation**: College of Agriculture, Guizhou University, China

## Acknowledgments

This work was supported by Guizhou University, China.

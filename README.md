# Object or Background? Explaining a Cat and Dog Classifier

**Dunyi Xie · 香港城市大学 CS 5495 可解释人工智能 · Group 18**

这个项目研究一个预训练 ResNet-18 为什么会把猫和狗分错，以及改变背景会不会改变预测。我在 Oxford-IIIT Pet 官方测试集上评估分类器，先用单独划分的 100 张图像比较三种解释方法，再在 323 张图像上分析归因热图，并通过等面积遮挡和背景替换直接测量模型的预测变化。

## 贡献与分工

**我的贡献（Dunyi Xie）**

- 设计并执行 Colab 实验，用 Deletion AUC、Insertion AUC 和 ROAD 比较三种解释方法，在分析误判前锁定解释方法及其参数。
- 按真实类别和前景面积区间配对误判与正确样本，优先匹配同品种。对比前景与背景的归因，执行遮挡和背景替换实验，并人工筛选 50 张无可见动物部分的背景裁剪。
- 整理实验报告，在独立的 Colab 运行中复核实验结果。

**团队分工** 这是我单人完成的课程项目，Group 18 是课程分组编号。分类器使用公开的 ResNet-18 权重，数据使用 Oxford-IIIT Pet 的官方图像和标注。实验保持模型权重固定。[预训练权重](https://huggingface.co/24f2004275/cat-dog-classifier) · [Oxford-IIIT Pet 数据集](https://www.robots.ox.ac.uk/~vgg/data/pets/)

## 核心结果

| 实验 | 结果 |
| --- | --- |
| 预训练模型基线 | 在 3,669 张官方测试图像上正确分类 3,578 张，准确率 **97.52%**。 |
| 解释忠实度 | 在 100 张方法筛选图像上，平均综合名次为 **Ablation-CAM 1.63**、Grad-CAM 1.93、Integrated Gradients 2.44。名次越低越好。 |
| 热图定位 | 热图峰值落在动物区域的比例，误判样本为 **76.92%（70/91）**，匹配的正确样本为 **98.35%（179/182）**。 |
| 等面积遮挡 | 各组平均而言，遮挡动物区域均比遮挡同等面积的背景更能降低原预测类别的置信度。 |
| 背景替换案例 | 保留狗的前景，只替换背景后，模型预测为猫的概率从 **76.9% 降至 35.2%**，预测翻转为狗。 |
| Colab 复现 | 重新运行完整计算流程，**1,224 个报告字段全部与原实验一致**。 |

误判样本的归因平均较少集中在动物区域，部分预测也会随背景变化。合成背景实验量化了这份模型权重对输入变化的响应，自然图像中的误判成因仍待验证。

## 实验产物与复现

- `CS5495_Group18_Report.ipynb` 和 `CS5495_Group18_Report.pdf` 包含实验设计、热图、统计结果和限制。
- `CS5495_Group18_Reproduction.ipynb` 是可运行的 Colab Notebook，内嵌实验代码和用于比对的参考结果。
- `reproduction_verification.json` 和 `reproduction_comparison.csv` 记录复现汇总和逐项比对结果。

在 Google Colab 打开复现 Notebook，选择 Python 3.13 的 CUDA GPU 运行环境，原实验使用 Tesla T4。依次运行全部单元格，Notebook 会下载并校验固定版本的权重和数据。完整计算需要数小时。最后查看 `output/manifests/reproduction_verification.json`，成功状态为 `RECOMPUTATION_COMPLETE_RESULTS_MATCH`。

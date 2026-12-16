# lsd-lesion-segmnentation-v1
Lesion segmentation and severity scoring for lumpy skin disease in cattle (Computer Vision final project)
# Lesion segmentation and severity scoring for lumpy skin disease in cattle

Computer Vision final project, DAUST. Author: Priscille.

From a photograph of a cow, the project finds the skin nodules of lumpy skin disease (LSD), counts them and gives a severity score. Three classical image-processing methods are compared with a U-Net.

## Main results

Dice and IoU measure how well the predicted nodules overlap the real ones (1 is perfect). Count error is the average gap in nodules per photo. Severity error is the average gap in percentage points of the severity index.

**Validation photos (9)**

| Method | Dice | IoU | Count error | Severity error | Bands correct |
| --- | --- | --- | --- | --- | --- |
| A: top-hat | 0.092 | 0.049 | 818 | 10.8 | 3 of 9 |
| B: superpixels + k-means | 0.077 | 0.041 | 377 | 13.0 | 3 of 9 |
| C: superpixels + random forest | 0.122 | 0.066 | 141 | 5.5 | 2 of 9 |
| D: U-Net | 0.334 | 0.203 | 28 | 1.74 | 5 of 9 |

**Test photos (18), U-Net only, used once:** Dice 0.304, IoU 0.190, count error 63.6, severity error 3.73 points, 9 of 18 severity bands correct. Every wrong band is a neighbouring band. The classical methods were scored on validation photos only.

## Severity index

Severity (%) = 100 × nodule pixels ÷ skin pixels.

Bands are the tertiles of the training set: **mild** below 1.64%, **moderate** from 1.64% to 4.99%, **severe** above 4.99%. These bands are relative to this dataset. They are not a veterinary or clinical standard.

## Dataset

- Source: Kaggle Cattle Diseases dataset, lumpy skin subset:
 https://www.kaggle.com/datasets/devang03mgr/cattle-diseases-datasets
- 100 photographs were annotated in Roboflow (one box per nodule, class `lesion`); 90 contained nodules. 14 more photographs were added to the training set only. Final dataset: 104 photographs (77 train, 9 validation, 18 test), about 3,500 nodules.
- Pixel masks were derived with SAM (Segment Anything), prompted with each box. Nodules were located and boxed manually; SAM only drew the outlines.
- Duplicates and near copies were detected with image hashes and kept in the same subset, so no photograph is in two sets.
- The photographs are not included in this repository. Please download them from Kaggle.

## Notebooks

All notebooks run in Google Colab. They are saved with their outputs, so the tables and figures can be read on GitHub without running anything. Run order:

| Order | Notebook | What it does |
| --- | --- | --- |
| 1 | `clean_lumpy_images` | Cleans the lumpy skin photographs from the Kaggle dataset |
| 2 | `select_images` | Selects the photographs to annotate |
| | *Annotation in Roboflow (boxes)* | |
| 3 | `boxes_to_masks` | Turns the boxes into pixel masks with SAM |
| 4 | `prepare_dataset` | Skin outline (YOLOv8), severity index, duplicate check, train/validation/test split |
| 5 | `classical_methods` | Methods A, B and C and the watershed count |
| 6 | `unet_training` | U-Net training and evaluation (final model) |
| 7 | `pick_new_photos` | Proposes new photographs that are not in the dataset |
| | *Annotation of the new photographs in Roboflow* | |
| 8 | `add_new_photos` | Adds the new photographs to the training set |
| 9 | `unet_training_v2` | Extra experiment with more training photographs |
| 10 | `presentation_figures` | Makes the figures of the report and slides |

The final model is the first U-Net (notebook 6). Notebook 9 is an extra experiment; its validation Dice (0.35) is within the noise of nine validation photographs.

## Limitations

- Labels are incomplete: in photographs with many small nodules, some are not annotated, so correct detections count as errors and Dice is probably underestimated.
- The dataset is small (104 photographs; 9 for validation, 18 for test).
- The skin outline from the cow detector is sometimes wrong (walls or people included).
- Some photographs are collages of several photographs.
- The severity bands are relative, not clinical.
- This is a prototype to rank cases by lesion area, not a diagnostic tool.



## Use of AI

This project, its report and its slides were prepared with the help of Claude, an AI assistant made by Anthropic. Claude helped to write the text of the report and slides, the Python notebooks and the figures. The project design choices, the manual annotation of nodules, the running of all experiments and the checking of the results are the author's own. The author takes responsibility for the content.

## References

- Ronneberger, Fischer, Brox (2015). U-Net: Convolutional networks for biomedical image segmentation. MICCAI.
- Kirillov et al. (2023). Segment Anything. ICCV.
- Jocher, Chaurasia, Qiu (2023). Ultralytics YOLOv8.
- Iakubovskii (2019). Segmentation Models PyTorch.

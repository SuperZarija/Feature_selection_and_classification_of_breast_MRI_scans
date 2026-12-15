# Feature Selection and Classification of Breast MRI Scans

Classification of breast DCE-MRI regions as **lesion vs. healthy tissue** using radiomics features. The project covers feature extraction with PyRadiomics, feature selection and classification with scikit-learn and Apache Spark (PySpark MLlib), and asks which MRI series carries the most diagnostic information.

**Team project:** Aleksandra Zarija, Teodora Jezdimirovic (Big Data Analytics course, Faculty of Technical Sciences, University of Novi Sad)

## Dataset
[Duke Breast Cancer MRI](https://wiki.cancerimagingarchive.net/pages/viewpage.action?pageId=70226903) (The Cancer Imaging Archive): dynamic contrast-enhanced breast MRI of **922 patients** from a single institution, with lesion bounding-box annotations.

## Method
1. **Data preparation.** From the DICOM series, the slices containing lesions were extracted for the pre-contrast series and the first two post-contrast series. Two masks were created for each slice:
   - a **lesion mask**, built from the annotation boxes
   - a **healthy-tissue mask**, mirrored to the opposite breast (used only for patients without bilateral cancer)
2. **Radiomics feature extraction** with PyRadiomics:
   - first-order statistics
   - GLCM (Gray Level Co-occurrence Matrix)
   - GLSZM (Gray Level Size Zone Matrix)
   - GLRLM (Gray Level Run Length Matrix)
3. **Patient-level train/test split** (85% / 15%), so that no patient appears in both sets.
4. **Four data combinations**, to find which series contributes most:
   1. all series
   2. pre-contrast only
   3. first post-contrast series only
   4. first two post-contrast series
5. **Feature selection** in PySpark: a variance threshold selector kept 27 of 74 features (a chi-square selector was also tested).
6. **Classification:**
   - kNN (scikit-learn), tuned with grid search (k, distance metric)
   - Random Forest and Linear SVM (Spark MLlib), tuned with 5-fold cross-validation (AUROC as the selection metric)

## Results (test set)

| Data combination | kNN accuracy | Random Forest AUROC / accuracy | Linear SVM AUROC / accuracy |
|---|---|---|---|
| All series | 75.2% | 93.6% / 85.8% | 93.1% / 85.6% |
| Pre-contrast only | 62.8% | 85.3% / 80.8% | 85.3% / 79.9% |
| 1st post-contrast | 77.0% | 96.9% / 91.2% | 96.9% / 90.0% |
| 1st + 2nd post-contrast | 79.1% | **97.2% / 91.6%** | 96.9% / 90.6% |

- **Post-contrast series carry the most information.** Pre-contrast data alone gives the weakest results.
- Random Forest gave the best results overall.

## Repository structure
| File | Description |
|---|---|
| `Feature selection and classification of breast MRI scans.ipynb` | Full pipeline: slice and mask extraction, radiomics features, patient-level split, feature selection, kNN / Random Forest / SVM classification and evaluation |
| `Izdvajanje obelezja i klasifikacija sa MRI snimaka - prezentacija.pdf` | Project presentation (Serbian) |

*The dataset is not included. Download it from The Cancer Imaging Archive (link above).*

## Technologies
Python 路 PyRadiomics 路 pydicom 路 scikit-image 路 Pandas 路 NumPy 路 scikit-learn 路 Apache Spark (PySpark MLlib) 路 matplotlib

## Reference
Saha, A. et al. (2018). *A machine learning approach to radiogenomics of breast cancer: a study of 922 subjects and 529 DCE-MRI features.* British Journal of Cancer, 119(4), 508鈥?16.

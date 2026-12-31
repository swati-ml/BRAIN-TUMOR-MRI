## Project Description

This project focuses on Exploratory Data Analysis (EDA)
and data quality assessment of the LGG Brain Tumor MRI
Segmentation Dataset.

The dataset contains 7,858 MRI images and corresponding
segmentation masks from 110 patients.

The analysis includes:

- Tumor and non-tumor slice distribution analysis
- Tumor mask area calculation and visualization
- MRI intensity distribution analysis
- Representative MRI slice visualization
- Detection of unusually small, large, and empty masks
- Manual visual screening of 15 selected MRI slices
- Documentation of sampling and review decisions

### Scanner Metadata Limitation

Scanner-specific metadata was not available in the dataset.
Therefore, scanner-wise intensity comparison could not be
performed.

Instead, overall MRI intensity distributions were analyzed
to understand variations in image brightness and contrast.

### Conclusion

The analysis identified slice-level class imbalance,
variations in tumor mask sizes, and potential annotation
outliers requiring further review.

These findings support dataset quality assessment and
preparation for future brain tumor segmentation models.

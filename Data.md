#### Description
**Link to Data:** https://www.kaggle.com/competitions/rsna-2024-lumbar-spine-degenerative-classification/data

The goal is to identify medical conditions affecting the lumbar spine in MRI scans. This competition uses a hidden test set. The dataset includes several key files:

#### Files

**train.csv** 
- Contains labels for the training set.
- **Columns:**
  - `study_id`: The study ID. Each study may include multiple series of images.
  - `[condition]_[level]`: The target labels, such as `spinal_canal_stenosis_l1_l2`, with severity levels of Normal/Mild, Moderate, or Severe. Some entries have incomplete labels.

**train_label_coordinates.csv**
- Provides coordinates for labels in the training set.
- **Columns:**
  - `study_id`: The study ID.
  - `series_id`: The imagery series ID.
  - `instance_number`: The image's order number within the 3D stack.
  - `condition`: The condition being labeled. There are three core conditions:
    - `spinal canal stenosis`
    - `neural_foraminal_narrowing` (considered for each side of the spine)
    - `subarticular_stenosis` (considered for each side of the spine)
  - `level`: The relevant vertebrae, such as `l3_l4`.
  - `x/y`: The x/y coordinates for the center of the area that defined the label.

**sample_submission.csv**
- Provides a sample format for submission predictions.
- **Columns:**
  - `row_id`: A slug of the study ID, condition, and level, such as `12345_spinal_canal_stenosis_l3_l4`.
  - `[normal_mild/moderate/severe]`: The three prediction columns for severity levels.

**[train/test]_images/[study_id]/[series_id]/[instance_number].dcm**
- The imagery data files in DICOM (.dcm) format.

**[train/test]_series_descriptions.csv**
- Contains descriptions of the scan series.
- **Columns:**
  - `study_id`
  - `series_id`
  - `series_description`: The scan's orientation.

---

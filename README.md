# Diabetic Retinopathy Screening (APTOS 2019)

Screening support only. Not a diagnosis. Not a medical device.

Binary referable DR detection from retinal fundus photos
using EfficientNet-B3 and transfer learning.

## Test results (548 images)
- Accuracy: 92.9%
- Sensitivity: 95.5%
- Specificity: 91.0%
- AUC: 0.985

## Limitations
- Trained and tested on one public dataset
- No external validation
- Not tested on Pakistani patients or cameras

## How to run
Open the notebook on Kaggle, add the APTOS 2019 data,
turn on GPU and Internet, then Run All.
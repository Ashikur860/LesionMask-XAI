# LesionMask-XAI

**Leakage-Aware Skin Lesion Segmentation, Prediction and Classification with Mask-Guided Deep Learning and Explanation-Consistency Auditing** — Accepted, ICTRI 2026.

**Authors:** Shahriar Nazim Tousif, Md. Ashikur Rahaman, MD Farhan Uddin Jibon — Department of CSE, Daffodil International University, Dhaka, Bangladesh.

## About
An integrated pipeline on HAM10000 where the lesion mask drives classification and judges the explanations: lesion-disjoint 70/15/15 split (no lesion crosses splits), three segmentation decoders (U-Net, Attention U-Net, DeepLabV3+), five ABCD-feature ML baselines plus mask-guided EfficientNet-B0 in a validation-weighted ensemble, and Grad-CAM / Integrated Gradients audited by saliency inside the reference mask.

## Results (reported plainly)
- Segmentation Dice: U-Net **91.9%**, Attention U-Net 91.8%, DeepLabV3+ 91.4%
- Ensemble classification: **81.8% accuracy**, ROC-AUC **0.901** — accuracy is below 90% and reported as such, not inflated through leakage.

## Limitations
Single public dataset without skin-tone metadata; semi-automatic single-annotator masks; reference masks used at input where deployment would need predicted masks; no external validation. Research benchmark, **not clinical diagnostic performance**.

## Contents
- `SkinLesion_ICTRI2026_Ashikur_Rahaman.ipynb` — full executed notebook
- `paper/main.tex`, `paper/ref.bib` — paper source (figures/PDF not included in this repo)

## Run
Open the notebook in Google Colab or Jupyter and run top to bottom; dataset download cells are included.

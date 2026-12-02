# MedFaceGate – Data Analysis

Dataset analysis for Section 3.3 of the Graduation Project 1 report, before model development.

## CPLFW

[CPLFW_Analysis.ipynb](CPLFW_Analysis.ipynb) examines image and pair counts, file availability, image integrity, dimensions, exact duplicates (SHA-256), pair-label consistency, brightness and sharpness.

Source: [CPLFW](https://www.whdeng.cn/CPLFW/index.html). The analysis uses the original `images` folder (250 × 250 pixels) and `pairs_CPLFW.txt`, not the aligned images.

## CelebA-Spoof

[CelebA_Spoof_Analysis.ipynb](CelebA_Spoof_Analysis.ipynb) examines class and attack-type distributions, annotation paths, shared subject IDs and image quality. The available archive contains 561,575 images, compared with 625,537 reported in the original paper. The archive has no separate validation directory; the reason for the difference has not been confirmed.

Source: [CelebA-Spoof](https://github.com/ZhangYuanhan-AI/CelebA-Spoof). Keep the 74 archive volumes together and provide the folder or first `.zip.001` file path. The analysis uses 7-Zip to extract only the sampled images.

The quality sample contains 10,000 images (2,500 per split and class), selected in two stages using seed 42 without repeated paths. Brightness is measured by mean grayscale intensity and sharpness by Laplacian variance. Test-split quality statistics are descriptive only.

## Notes

Both notebooks were run in Google Colab. Python dependencies are listed in `requirements.txt`. CelebA-Spoof also requires 7-Zip and sufficient temporary storage for extraction. The notebooks contain statistical plots used for analysis; the final report figures were designed separately in Figma using the calculated results.

Dataset images, annotations and participant data are not included. Obtain the datasets from their original sources subject to their access and research-use conditions.

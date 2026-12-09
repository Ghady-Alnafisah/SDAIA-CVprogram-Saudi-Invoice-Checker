# Saudi Smart Invoice Checker | مدقق الفواتير الذكي

> نظام رؤية حاسوبية يكتشف الحقول الرئيسية في الفاتورة، ويقرأها، ثم يتحقق من تطابقها.

## Project Overview

A computer vision pipeline that takes an invoice image, detects its key fields, reads them with OCR and the QR code, and marks the invoice as **valid** or **needs review**, with reasons.

## Problem Description

Checking invoices by hand is slow and error-prone. A reviewer has to confirm that the VAT number is present and well formed, that the amounts add up, and that the QR code matches the printed values. This project is a prototype that automates those first checks. It is not an official ZATCA compliance tool.

## Dataset & Model Used

**Dataset:** [Bayanat-Labs/saudi-einvoice-synth](https://huggingface.co/datasets/Bayanat-Labs/saudi-einvoice-synth) (CC BY 4.0), fully synthetic Saudi invoices.

| Split | Images used |
|---|---|
| Train | 2,000 |
| Validation | 300 |
| Test | 200 |

**Classes (8):** seller name, VAT number, invoice number, date, subtotal, VAT total, total, QR.

**Models:**
- **Detection:** YOLO26n, pretrained and fine-tuned at 960 px
- **Text reading:** EasyOCR (Arabic and English), pretrained
- **QR decoding:** zxing-cpp

**Augmentation:** small rotation, perspective, mosaic and the Ultralytics default colour, scale and translation changes. Horizontal flipping is disabled because it would mirror the text.

## Workflow / Architecture

```mermaid
flowchart TD
    A[Invoice image] --> B[YOLO26n field detection]
    B --> C[Crop fields]
    C --> D[EasyOCR]
    A --> E[QR decoding]
    D --> F[Rule checks]
    E --> F
    F --> G{All checks pass?}
    G -->|Yes| H[Valid]
    G -->|No| I[Needs review + reasons]
```

**Checks:** VAT number format, subtotal + VAT = total, 15% VAT rate, and QR VAT number and total against the printed values. In the demo app, the seller name is taken from the QR code when available.

## Results & Evaluation

Baseline model, trained on CPU with a 45-minute limit (about one full epoch). **Test set** (200 images) results:

| Class | Precision | Recall | mAP50 | mAP50-95 |
|---|---|---|---|---|
| **All** | **0.680** | **0.729** | **0.766** | **0.501** |
| QR | 0.993 | 1.000 | 1.000 | 0.947 |
| Total | 0.734 | 0.864 | 0.905 | 0.559 |
| Invoice number | 0.678 | 0.816 | 0.829 | 0.567 |
| VAT total | 0.792 | 0.584 | 0.801 | 0.505 |
| VAT number | 0.733 | 0.687 | 0.788 | 0.500 |
| Seller name | 0.448 | 0.745 | 0.678 | 0.304 |
| Subtotal | 0.516 | 0.704 | 0.660 | 0.377 |
| Date | 0.544 | 0.432 | 0.467 | 0.247 |

Detection took about 187 ms per image on CPU.

**Field reading accuracy** (exact match after normalising digits, 100 test images): VAT number 50.7%, subtotal 37.3%, VAT total 28.4%, total 41.8%.

**Successful prediction:** a scanned receipt where all 8 fields were detected, the amounts were consistent (2,897.00 + 434.55 = 3,331.55) and the QR code agreed, so the result was Valid.

**Failure case:** a phone-photo style receipt with Arabic-Indic digits. The date, subtotal and VAT total were not detected, OCR misread the VAT number and the total, and the result was Needs review.

**ONNX:** the model was exported to ONNX (960×960 input, 9.6 MB).

Add your success and failure screenshots here.

## Technologies Used

Python, Ultralytics YOLO26, PyTorch, EasyOCR, zxing-cpp, Hugging Face Datasets, Gradio, ONNX, Google Colab.

## How to Run the Project

**Train (Google Colab):**
1. Open `saudi_invoice_checker.ipynb` in Colab.
2. Select a T4 GPU runtime (recommended).
3. Run the cells in order.

**Run the demo app:**
1. Place `app.py` and your trained `.pt` model in the same folder.
2. In `app.py`, set `MODEL` to the model file name and `SIZE` to its training image size.
3. Run:

```bash
pip install ultralytics easyocr zxing-cpp gradio
python app.py
```

4. Open the printed local link and upload an invoice image.

## Future Improvements

- Train for more epochs on a GPU and try a higher image resolution.
- Use a stronger Arabic OCR model.
- Improve date, subtotal and seller name detection.
- Test on real invoices, since the training data is synthetic.
- Support PDF and multi-page invoices.

## Acknowledgements

This project was developed as part of the Computer Vision Systems Development
course at [SDAIA Academy](https://github.com/SDAIAAcademy).

- **Author:** Ghady Alnafisah
- **Program:**  Computer Vision Systems Development course - SDAIA Academy
- **Dataset:** [Bayanat Labs](https://huggingface.co/datasets/Bayanat-Labs/saudi-einvoice-synth) (CC BY 4.0)

This project was built du

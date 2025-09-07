# Face Mask Detector

Detects whether a person is wearing a face mask using computer vision.

## Features
- Image classification (mask/no mask)
- Real-time webcam detection
- Model training and evaluation

## Setup

1. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

2. Prepare your data:
   - Place training images in `train/with_mask` and `train/without_mask`
   - Place test images in `test/with_mask` and `test/without_mask`

3. Download `haarcascade_frontalface_default.xml` from [OpenCV GitHub](https://github.com/opencv/opencv/blob/master/data/haarcascades/haarcascade_frontalface_default.xml) and place it in the project folder.

## Usage

```
python facemask.py
```

- Press `q` to quit webcam detection.


##Output
![WhatsApp Image 2025-09-07 at 18 27 17_6c8f8e73](https://github.com/user-attachments/assets/9a6b3ef7-1763-487a-8cd2-d85b4c053ede)
![WhatsApp Image 2025-09-07 at 18 27 18_bc0471ae](https://github.com/user-attachments/assets/ecefdf6d-8d89-4d2e-b098-93f7b1d63187)







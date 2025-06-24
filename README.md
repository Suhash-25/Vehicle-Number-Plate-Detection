# 🛵 Helmet Detection and Number Plate Extraction 🚨

This project detects whether a rider is wearing a helmet and extracts the vehicle’s number plate from real-time video using computer vision techniques.

---

## 📦 Project Structure

```
Helmet-detection-and-number-plate-Extraction-main/
├── app1.py                       # Streamlit app script
├── Project v3.ipynb              # Main detection logic
├── test.py                       # Utility testing script
├── yolov3-custom.cfg             # YOLOv3 custom config
├── output.avi                    # Sample output video
├── README.md                     # You're reading it!
└── .git/                         # Git version control files
```

---

## 🧠 Technologies Used

- 🔍 **YOLOv3** for helmet & number plate detection
- 🧪 **OpenCV** for real-time video processing
- 🧠 **Custom CNN** for helmet classification
- 🛰 **Streamlit** for web interface
- 🧾 **EasyOCR / pytesseract** for number plate text recognition

---

## 🚀 Features

- Real-time helmet detection on riders
- Localizes and extracts license plates from video
- Results displayed in video feed or web app
- Optionally saves extracted license numbers

---

## 🧪 Setup Instructions

### 📦 Install Dependencies

Ensure you’re using Python 3.7 or above. Then run:

```bash
pip install -r requirements.txt
```

If `requirements.txt` is missing:

```bash
pip install opencv-python-headless streamlit numpy matplotlib easyocr
```

### 📥 Download Required Assets

- `yolov3.weights` and your custom-trained YOLO weights
- Pre-trained CNN for helmet classification (if separate)

---

## ▶️ How to Run

### 🧪 From Jupyter Notebook

Open `Project v3.ipynb` and execute step by step.

### 🌐 From Streamlit App

```bash
streamlit run app1.py
```

---

## 📂 Output Example

Sample result saved in:

```
output.avi
```

Shows real-time detection and recognition in action.

---

## 🧩 Model Configuration

YOLOv3 configuration:  
- `yolov3-custom.cfg`

Ensure all `.weights` files are placed in the correct path.

---

## ✅ Use Cases

- Traffic surveillance and analytics  
- Smart policing and violation detection  
- Safety compliance monitoring  
- Transport law enforcement

---

## 📄 License

Licensed under the MIT License.  
See the `LICENSE` file for full details.

---

## ✍️ Author

**Abhinava Ghosh**  
📧 Email: `susmitasurcoc600@gmail.com`

---

## ⭐ Contributions & Support

- Found a bug? Open an issue  
- Want to contribute? Fork and PR welcome  
- Found it helpful? Don’t forget to ⭐ the repo!
```

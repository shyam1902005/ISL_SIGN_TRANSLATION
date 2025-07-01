# 🤟 ISL Sign Language Translator 🇮🇳➡️🇬🇧

**Live Indian Sign Language to English Translator for Real-Time Communication**

---

## 📌 Project Overview

**ISL\_SIGN\_TRANSLATION** is an innovative project focused on **real-time translation of Indian Sign Language (ISL) into English** — designed with applications like **video calling platforms** in mind.
This is the **first version** of our translator model, laying the groundwork for smarter, faster, and more accurate sign-to-text systems in the future.

---

## 📁 Repository Highlights

* 📊 **Data Exploration + Model Building** in a Jupyter Notebook (`.ipynb`)
* 🤖 **Model Training** using a **pretrained deep learning architecture**, fine-tuned on our custom ISL dataset
* 🎥 **Webcam-based real-time testing** using **OpenCV** and **MediaPipe**
* 💾 Combined **Kaggle datasets** forming a structured ISL dataset with folders for each alphabet

---

## 🧠 Model Details

* 🔠 Trained on: **A-Z ISL signs**
* 🖼️ Total Images: **5000+ images per letter**
* 📦 Dataset: Merged from **multiple Kaggle sources**
* 🏋️ Transfer Learning: Used a **pretrained CNN model** (e.g., MobileNet, ResNet, etc.)
* 🛠️ Fine-tuned for high accuracy and real-time performance

---

## 🧪 Real-Time Testing

Using a simple webcam, our script:

* 📷 Detects hand(s) in the frame
* ✋ Extracts landmarks using **MediaPipe**
* 🧾 Translates ISL alphabet signs to **English letters**
* 🪞 Displays prediction live on the camera feed

> Ideal for real-world demos or quick prototype testing!

---

## 🚧 Future Scope

This is just the beginning! Here's what’s next:

* 🧩 Support for **word and phrase translation**
* 🎬 Integration of **video-based training data**
* 🧠 More **robust deep learning architectures**
* 📱 Deployment on **mobile and web platforms**

---

## 📌 How to Run

1. Clone this repo

   ```bash
   git clone https://github.com/yourusername/ISL_SIGN_TRANSLATION.git
   cd ISL_SIGN_TRANSLATION
   ```
2. Install dependencies

   ```bash
   pip install -r requirements.txt
   ```
3. Run the notebook to train/test
4. Or run the webcam demo:

   ```bash
   python realtime_test.py
   ```

---

## 📸 Screenshots

*(Add relevant screenshots here of the model prediction, webcam demo, or confusion matrix for visual appeal.)*

---

## 🙌 Contributing

Feel free to fork, improve, and open PRs. Contributions and suggestions are most welcome!

---

## 👨‍💻 Authors

* Shyam Patel and team
* Contact: \[[email@example.com](mailto:email@example.com)] (Add your email or GitHub profile)

---

## ⭐ Give it a Star!

If you like this project, don’t forget to ⭐ the repo! It helps more people discover it.

---



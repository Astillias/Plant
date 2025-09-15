# 🌱🍏 Plant Disease Classifier 🍏🌱

Welcome to the **Plant Disease Classifier** built with **Java + Deeplearning4j** 🚀✨  
This project trains a CNN to classify apple leaf diseases using the [Plant Pathology 2020 dataset](https://www.kaggle.com/competitions/plant-pathology-2020-fgvc7) 🍃🍂

---

## 📂 Project Structure
```
plant-disease-classifier/
│── pom.xml                # Maven dependencies ⚙️
│── src/main/java/         # Source code 💻
│   ├── Main.java          # Entry point 🚀
│   ├── TrainModel.java    # Model training 🧠
│   └── Predict.java       # Prediction on new images 🔮
│── data/                  # Drop dataset here 📸
```

---

## 🔧 How to Run
1. Clone repo 🌀
   ```bash
   git clone https://github.com/yourusername/plant-disease-classifier.git
   cd plant-disease-classifier
   ```
2. Install dependencies 🛠️
   ```bash
   mvn clean install
   ```
3. Put dataset in `data/` folder 📂 (subfolders per class)
4. Run training 🏋️
   ```bash
   mvn exec:java -Dexec.mainClass="Main"
   ```
5. Predict 🌟
   ```java
   Predict.run("data/test_leaf.jpg");
   ```

---

## 🖼️ Example Output
```
Prediction: [0.02, 0.85, 0.10, 0.03]
Class: Rust 🍂
```

---

## 🎯 Features
✅ Built in Java with DL4J  
✅ CNN architecture (simple + extendable)  
✅ Easy prediction API  
✅ Chill vibes ✨

---

## 🚀 Future Upgrades
- Add REST API 🌐
- Add GUI with JavaFX 🖼️
- Deploy with Docker 🐳
- More datasets (grapes, potatoes, etc.) 🥔🍇

---

## ❤️ Contribute
Pull requests are welcome 🙌  
Star ⭐ the repo if you like it 🌟  

Made with ☕ + 💚

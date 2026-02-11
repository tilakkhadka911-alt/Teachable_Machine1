# Teachable_Machine1
Supervised Learning

# 🤖 AI Project: My first github project
### Built with Google Teachable Machine

This repository showcases an Image Classification model trained to recognize **[Class 1]**, **[Class 2]**, and **[Class 3]**. The model was built using transfer learning to provide real-time predictions directly in the browser.

---

## 🚀 Live Demo
You can interact with the model directly here:  
👉 **[Launch Model on Teachable Machine](https://teachablemachine.withgoogle.com/models/59r9xqa7l/)**

---

## 🧠 How it Works
This project uses a **Convolutional Neural Network (CNN)**-based model trained on custom datasets. 
1. **Data Collection:** I gathered [Number] images per category to ensure accuracy.
2. **Training:** The model was trained using the Teachable Machine web-based framework (TensorFlow.js).
3. **Deployment:** Hosted via Google’s cloud, it can be integrated into web apps using Javascript.

### Categories (Classes)
- **[Label 1]:** [Describe what the model looks for, e.g., "Recognizes when I am wearing a hat"]
- **[Label 2]:** [Description, e.g., "Recognizes when I am not wearing a hat"]

---

## 🛠️ How to Use This Model
If you want to use this model in your own web project, you can include it via the following snippet:

```javascript
// Copy this into your Javascript project
const URL = "[https://teachablemachine.withgoogle.com/models/59r9xqa7l/](https://teachablemachine.withgoogle.com/models/59r9xqa7l/)";
let model, webcam, labelContainer, maxPredictions;

async function init() {
    const modelURL = URL + "model.json";
    const metadataURL = URL + "metadata.json";
    model = await tmImage.load(modelURL, metadataURL);
    // ... additional setup code ...
}

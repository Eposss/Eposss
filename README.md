<div align="center">

# Marcello Evan Wijaya

**I build iOS and Mac apps that run machine learning on the device.**<br>
Final-year CS @ BINUS University · iOS Developer @ Apple Developer Academy · Jakarta

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/marcello-evan-wijaya)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:marcello.wijaya002@outlook.com)
[![App Store](https://img.shields.io/badge/App_Store-Huni-0D96F6?style=flat&logo=appstore&logoColor=white)](https://apps.apple.com/id/app/huni-2d-3d-home-survey/id6792491140)

</div>

---

## About me

I like the part where a model meets a real app: getting CoreML, Vision or a local LLM to run fast on an iPhone or Mac, and measuring whether it actually works.

- 📱 Shipped **Huni**, a LiDAR room scanner, to the App Store
- 🧠 Built **hiro**, a Mac assistant that runs a local LLM, with every design choice backed by measured results
- 📄 Rice leaf disease research (93.13% accuracy), accepted at **ICOBAR 2025**
- 🔎 Open to **junior iOS or ML engineering** roles, Jakarta or remote

---

## Featured projects

### [hiro: a local AI assistant for macOS](https://github.com/Eposss/hiro)
`Swift` `MLX` `Qwen3 / Hermes 3` `Local LLM`

A personal knowledge store you summon with ⌥Space and ask questions. It answers only from your own notes, finds deadlines in your syllabus, and plans your day. Everything runs on your Mac with no internet needed.

- Key rule: **the model decides, Swift does the math.** The LLM picks what you meant; all dates, counts and schedules are computed in code, because the model got them wrong.
- Compared 3 models with my own test scripts (e.g. date questions: 5/10 vs 9/10) and picked the default from the results.

### [Huni: LiDAR 3D Scanner & Floor Plan Generator](https://apps.apple.com/id/app/huni-2d-3d-home-survey/id6792491140) · [code](https://github.com/Eposss/PriksaRoemah)
`Swift` `ARKit` `RoomPlan` `SceneKit` · **Live on the App Store**

Scans a room with the iPhone's LiDAR sensor and turns it into a 3D model and a 2D floor plan for home buyers. I built the full pipeline: capture → 3D model → 2D export, and shipped it.

### [Rally Snap: AI Tennis Highlight Generator](https://github.com/pisciva/RallySnap)
`Swift` `CoreML` `Vision` `watchOS` · Team project

Turns raw match footage into short highlight clips. I built the detection pipeline (a sliding frame buffer + Apple's action classifier) that finds each shot, plus an Apple Watch app to mark clips by hand.

### Rice Leaf Disease Detection (Research)
`Python` `PyTorch` `Optuna` `OpenCV`

Compared VGG16, VGG19 and ResNet50 on 10,766 images across 5 disease classes. Tuned with Optuna and reached **93.13% test accuracy** with ResNet50. Accepted for presentation at ICOBAR 2025.

### [Alzheimer's Disease Stage Classification from MRI (Research)](https://www.researchgate.net/publication/418021477_Alzheimer%27s_Disease_Stage_Classification_from_MRI_Scans_Using_DINO-ViT_and_Grad-Cam_on_the_OASIS_Dataset)
`DINOv2` `Vision Transformer` `Grad-CAM++` `OASIS`

Four-class dementia staging (non-demented, very mild, mild, moderate) on 86,437 OASIS MRI images, using a self-supervised DINOv2 Vision Transformer with Grad-CAM++ heatmaps to show which brain regions drive each prediction. Published at ICORIS 2026.

### Stride: Group Motorcycle Touring Companion
`iOS` `Apple Watch` `Live location` `Group voice`

Keeps a motorcycle touring group together: riders create or join a tour, see every member's live position on a shared map, talk over group voice calls, and follow the route, stops and destination. Includes Touring History, and an Apple Watch view so riders can check on the group without reaching for their phone.

---

## More projects

| Project | Stack | What it does |
|---|---|---|
| [Aera](https://github.com/ValentinoTriadi/valen-n-valen) (team) | Swift, CoreML, WeatherKit, EventKit | Suggests the best time to run from air quality, weather and your calendar. I integrated the ML model that scores each time slot |
| [BAIM](https://github.com/Eposss/BAIM) | Kotlin, on-device vision | Android app with camera-based activities that help caregivers support neurodivergent children |
| [Thumb Fighter](https://github.com/Eposss/Thumb-Fighter) | Swift, SwiftUI, Core Haptics | Two-player thumb-wrestling game on one iPhone, with power-ups and custom haptics |
| [BINUS Canteen](https://github.com/AlbertNugroho/CanteenApp) (team) | React Native, Express.js, MySQL | Campus food pre-ordering app. I built the REST API, database and login |

---

## Skills

- **Apple platforms:** Swift, SwiftUI, CoreML, Vision, ARKit, RoomPlan, SceneKit, Core Haptics, WeatherKit, Xcode
- **Machine learning:** Python, PyTorch, MLX, Optuna, OpenCV, Scikit-learn, TensorFlow
- **Other:** Kotlin, JavaScript, React Native, Express.js, SQL / MySQL, Git

---

## Certifications

- **NVIDIA Deep Learning Institute:** Fundamentals of Deep Learning · Building Transformer-Based Applications · Prompt Engineering
- **IBM SkillsBuild:** Data Classification & Summarization Models

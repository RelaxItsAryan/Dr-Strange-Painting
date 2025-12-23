# 🎨 SVG to Python Renderer (Doctor Strange Line Art)

A Python project that **renders complex SVG line-art illustrations programmatically** using **Pygame**, instead of displaying static image files.

This project focuses on **parsing SVG vector paths**, transforming them into drawable coordinates, and rendering them efficiently on a canvas.

---

## 🚀 Project Overview

This project takes a **stroke-based SVG illustration** (like Doctor Strange / Iron Man line art) and:
- Parses its vector path data
- Converts SVG paths into Python-renderable points
- Draws them dynamically using Pygame

The result is a **fully programmatic rendering engine** for vector art.

---

## 🧠 Why This Project?

SVG rendering is commonly abstracted away by browsers.  
This project explores **how vector graphics work under the hood** by implementing:

- SVG path parsing
- Coordinate normalization
- Scaling & centering logic
- Real-time rendering using Python

---

## ✨ Features

- ✅ Supports complex **line-art SVGs**
- ✅ Stroke-only rendering (`fill="none"`)
- ✅ Automatic scaling to fit screen
- ✅ Centered drawing output
- ✅ Pygame-based rendering for better performance

---

## 🛠 Tech Stack

- **Python 3**
- **Pygame** – rendering engine
- **svgpathtools** – SVG path parsing
- **Math & geometry** – coordinate transformation

---

## 📂 Project Structure

```
painting/
│
├── strange.svg          # Line-art SVG input
├── DrStrange.py         # Main rendering script
├── README.md            # Project documentation
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository
```bash
git clone https://github.com/your-username/dr.git
cd svg-python-renderer
```

### 2️⃣ Install dependencies
```bash
pip install pygame svgpathtools
```

### 3️⃣ Run the project
```bash
python DrStrange.py
```

---

## 🖼 How It Works

1. Loads SVG file (`strange.svg`)
2. Extracts `<path>` data using `svgpathtools`
3. Converts curves into point segments
4. Scales & translates coordinates to fit the window
5. Draws paths using Pygame line rendering

---

## 🧪 Challenges Solved

- Handling SVG files that don’t render directly in Python
- Debugging file path & XML parsing issues
- Choosing **Pygame over Turtle** for better control
- Maintaining accuracy while scaling complex paths

---

## 📈 What I Learned

- Vector graphics rendering pipelines
- SVG structure & path commands
- Python graphics optimization
- Debugging real-world rendering issues

---

## 🔮 Future Improvements

- Add color & stroke width support
- Animate SVG drawing (path-by-path)
- Export rendered output as images/video
- Support multiple SVG files dynamically

---

## 👨‍💻 Author

**Aryan Amit Arya**  
Frontend Developer | Python & Creative Coding Enthusiast

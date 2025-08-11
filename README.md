# MemeGeneratorAI
A Flask-based web application that generates custom memes using AI. Input a situation, and get a humorous AI-generated image in your preferred style (cartoon, etc.) using Hugging Face API or local Stable Diffusion model.

# MemeGenerat## ✨ Features

- 🌐 Web-based interface for meme generation
- 🤖 AI-powered image generation using Stable Diffusion
- 🎨 Custom style selection (cartoon, realistic, etc.)
- ⚡ Flask backend for handling requests
- 🔥 Modern frontend with JavaScript

## 🚀 Prerequisites
![Python](https://img.shields.io/badge/python-v3.x-blue.svg)
![Flask](https://img.shields.io/badge/flask-3.1.1-lightgrey.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

Generate custom memes using AI! Just input a situation, and get a humorous AI-generated image in your preferred style (cartoon, realistic, etc.) powered by Stable Diffusion and Flask.

<p align="center">
  <img src="https://img.shields.io/badge/Made%20with-Python-1f425f.svg"/>
  <img src="https://img.shields.io/badge/Powered%20by-AI-yellow.svg"/>
</p>

## ✨ Features

- Web-based interface for meme generation
- AI-powered image generation using Stable Diffusion
- Custom style selection (cartoon, realistic, etc.)
- Flask backend for handling requests
- Modern frontend with JavaScript

## Prerequisites

- Python 3.x
- pip (Python package manager)

## 🔧 Installation

1. Clone the repository:
```bash
git clone https://github.com/vipasha-dev/MemeGeneratorAI.git
cd MemeGeneratorAI
```

2. Install the required dependencies:
```bash
pip install -r requirements.txt
```

## 📦 Required Dependencies

- groq==0.31.0
- requests==2.32.4
- diffusers==0.34.0
- transformers==4.55.0
- accelerate==1.9.0
- torch==2.8.0
- flask==3.1.1

## 🚀 Quick Start

1. Start the Flask server:
```bash
python app.py
```

2. Open your web browser and navigate to `http://localhost:5000`

3. Enter your desired meme situation and select a style

4. Click generate and wait for your AI-generated meme! ✨

## 📁 Project Structure

```
MemeGeneratorAI/
├── app.py          # Flask application entry point
├── backend.py      # Backend logic for AI generation
├── config.py       # Configuration settings
├── requirements.txt # Project dependencies
├── static/
│   ├── script.js   # Frontend JavaScript
│   └── style.css   # CSS styling
```

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check [issues page](https://github.com/vipasha-dev/MemeGeneratorAI/issues).

## 📝 License

This project is [MIT](https://opensource.org/licenses/MIT) licensed.

## 🙏 Support

Give a ⭐️ if this project helped you!

---

<p align="center">Made with ❤️ by <a href="https://github.com/vipasha-dev">Vipasha</a></p>

# Pix2PDF 📄

Pix2PDF is a simple web app that converts multiple images into a single PDF.

It has a mobile-friendly frontend and a FastAPI backend that handles image uploads and PDF generation.

## 🚀 Live Demo

[pix2pdf-utss.onrender.com](https://pix2pdf-utss.onrender.com)

> Hosted on Render's free tier, so the first request after a while can take a few seconds to wake up.

## ✨ Features

- 📷 Upload multiple images at once (drag and drop or click to select)
- 👀 Preview selected images before converting
- 📄 Merge all images into one PDF
- ⬇️ Download the generated PDF
- 📱 Responsive UI

## 🛠️ Tech Stack

| Layer | Tools |
|-------|-------|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, FastAPI, Uvicorn, img2pdf |
| Deployment | Render |

## 📂 Project Structure

```text
Pix2PDF/
├── backend/
│   ├── main.py
│   └── requirements.txt
├── frontend/
│   ├── index.html
│   ├── script.js
│   ├── style.css
│   └── photos/
└── README.md
```

## ⚙️ Run Locally

```bash
# 1. Clone
git clone https://github.com/theekun4l/Pix2PDF.git
cd Pix2PDF/backend

# 2. Install dependencies
pip install -r requirements.txt

# 3. Start the API
uvicorn main:app --reload
```

Then serve the frontend on port 3000 (this origin is allowed by the backend's CORS settings):

```bash
cd ../frontend
python -m http.server 3000
```

Open `http://localhost:3000`.

> In `frontend/script.js` the `fetch` URL points to the deployed backend. For local testing, change it to `http://127.0.0.1:8000/post`.

## 🔌 API

**`POST /post`**

- Body: `multipart/form-data` with one or more `files` (images)
- Response: `application/pdf` (downloaded as `converted.pdf`)

```bash
curl -X POST http://127.0.0.1:8000/post \
  -F "files=@photo1.jpg" -F "files=@photo2.png" \
  -o converted.pdf
```

## 🗺️ Roadmap

- [ ] Drag to reorder images before converting
- [ ] Page size and orientation options
- [ ] File size limit and error messages for unsupported formats

## 👤 Author

**Kunal Maheshwari** · [@theekun4l](https://github.com/theekun4l)

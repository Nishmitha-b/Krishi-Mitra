```markdown
# Krishi Mitra

**Author:** Nishmitha B  
  

**Krishi Mitra** is a Python Flask-based web application designed to assist farmers with crop and fertilizer recommendations, weather updates, government schemes, and an AI-powered chatbot for queries.

---

## Features

1. **User Authentication**
   - Signup, login, edit profile, and delete account.
   - Profile picture upload support.

2. **Crop Recommendation**
   - Recommends the best crop based on location, season, and soil type.
   - Uses a Random Forest Classifier trained on historical crop data.

3. **Fertilizer Recommendation**
   - Suggests the ideal fertilizer for a crop based on soil, weather, and nutrient levels.
   - Uses a trained Random Forest model.

4. **Government Schemes**
   - Lists Karnataka state schemes for farmers.
   - Provides API to filter schemes by category.

5. **Weather Updates**
   - Basic weather information page (can be integrated with APIs).

6. **AI Chatbot**
   - Powered by Google Gemini API.
   - Answers farmer queries interactively.

---

## Project Structure

```

Krishi-Mitra/
│
├─ app.py                # Main Flask app
├─ requirements.txt      # Python dependencies
├─ .gitignore            # Files/folders to ignore
├─ README.md             # Project description
├─ templates/            # HTML templates
├─ static/               # CSS, JS, images, profile photos
├─ data/                 # Datasets & JSON files
└─ users.json            # User credentials (ignored in Git)

````

---

## Installation

1. **Clone the repository**
```bash
git clone https://github.com/<username>/krishi-mitra.git
cd krishi-mitra
````

2. **Create a virtual environment**

```bash
python -m venv env
# On Windows:
env\Scripts\activate
# On Mac/Linux:
source env/bin/activate
```

3. **Install dependencies**

```bash
pip install -r requirements.txt
```

4. **Create a `.env` file** and add your API keys

```env
GENAI_API_KEY=your_gemini_api_key_here
SECRET_KEY=your_flask_secret_here
```

5. **Run the Flask app**

```bash
python app.py
```

6. Open your browser at `http://127.0.0.1:5000/`.

---

## Notes

* **Datasets** are stored in `data/`. Make sure they are present before running the app.
* **Users data** is stored in `users.json` (ignored in GitHub for security).
* **Profile photos** are saved in `static/profile_photos/`.
* Ensure `.env` file contains your API keys for Gemini chatbot.

---



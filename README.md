# AI-Powered GitHub README Generator
Generates a README.md from a public GitHub repo URL or a ZIP, using Google Gemini.

## Run
```
python -m venv venv
venv\Scripts\activate          # Linux/Mac: source venv/bin/activate
pip install -r requirements.txt
copy .env.example .env         # Linux/Mac: cp; then add your API key
cd backend
uvicorn main:app --reload
```
Open http://127.0.0.1:8000

## Flow
Browser -> FastAPI -> analyzer (GitHub API / ZIP) -> Gemini -> README

## Note
For local use. Add rate limiting before deploying publicly.

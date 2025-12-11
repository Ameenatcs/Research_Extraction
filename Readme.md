Materials Property Extraction App

Live App:
https://researchextraction-fqvnbccc7f7cejappbszctb.streamlit.app/

This application extracts material properties from research PDFs using a Gemini LLM and displays the results in Streamlit.

Run Locally
1. Install requirements
pip install -r requirements.txt

2. Add your API key
Create a file named .env:
GEMINI_API_KEY=YOUR_API_KEY_HERE

3. Run the app
streamlit run app.py

# Using a Paid Model (Recommended)

Paid models (like gemini-1.5-pro) give:
Higher accuracy, Better table extraction, No rate limits.

# To switch models:
Open app.py and change:
MODEL_NAME = "models/gemini-2.5-flash"
to:
MODEL_NAME = "gemini-1.5-pro"

# Paid usage requires:
Google Cloud Project
Enable Gemini API
Add billing
Generate API key
Add it to .env or Streamlit Secrets

# Requirements
Python 3.9+
Install dependencies via requirements.txt
Gemini API key
# Blog Writing Agent

Streamlit app for the LangGraph blog writing agent.

## Run locally

1. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Create `.env` with your API keys:

   ```env
   OPENAI_API_KEY=your_openai_key
   TAVILY_API_KEY=your_tavily_key
   GOOGLE_API_KEY=your_google_key
   ```

3. Start Streamlit:

   ```bash
   streamlit run bwa_frontend.py
   ```

## Deploy on Streamlit Community Cloud

1. Push this folder to GitHub.
2. In Streamlit Cloud, set the app entry point to `bwa_frontend.py`.
3. Add the same keys in Streamlit Cloud secrets or environment settings. Do not commit `.env`.

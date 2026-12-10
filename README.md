# ReviewPulse — Retail Customer Review Analyser

A Flask web app based on the ReviewPulse internship presentation. It accepts a CSV of customer reviews, cleans the text, classifies sentiment, creates product-wise summaries, visualises counts, and exports analysed data.

## Features
- CSV upload (`product` and `review` columns are required; `rating` is optional)
- Text cleaning and product-wise grouping
- Pretrained BERT sentiment model: `textattack/bert-base-uncased-yelp-polarity`
- Pretrained T5 summarisation model: `t5-small`
- Product-wise positive/negative counts and summaries
- Chart.js dashboard and CSV export
- Sample CSV included

## Run on Windows
1. Install Python 3.10 or 3.11 from https://www.python.org/downloads/ (select **Add Python to PATH**).
2. Extract the ZIP file.
3. Open Command Prompt inside the extracted `ReviewPulse` folder.
4. Create and activate a virtual environment:

   ```bat
   py -m venv .venv
   .venv\Scripts\activate
   ```
5. Install dependencies:

   ```bat
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```
6. Start the application:

   ```bat
   python app.py
   ```
7. Open **http://127.0.0.1:5000** in Chrome.

The first run may take time because pretrained models are downloaded. A working internet connection is recommended. If model loading fails, the app stays usable in demo fallback mode; the dashboard reports this status.

## CSV format
The CSV must contain:
- `product`: product name or identifier
- `review`: customer review text

Optional columns such as `rating` and `date` are accepted. Use **Download sample CSV** in the app to get a ready-made file.

## Deploy for a shareable public URL
The ZIP is source code, not a hosted website. To get a public URL, create a GitHub repository, upload these files, then create a Web Service on Render (https://render.com) connected to that repository.
- Build command: `pip install -r requirements.txt`
- Start command: `gunicorn app:app`
- Add `gunicorn` to requirements before deploying.
- Set a secret `SECRET_KEY` environment variable.
- Model downloads can make first startup slow and may require a paid instance with sufficient RAM. For a reliable public demo, consider preloading/caching models or hosting inference separately.

## Important project note
The presentation describes Flask dashboard and model integration as planned deliverables. This implementation provides a working prototype. The fallback classifier and summariser are lightweight demo substitutes, not BERT/T5 results. For your project demonstration, verify the model status panel shows **BERT model loaded** and **T5 model loaded** before claiming the pretrained models processed the uploaded reviews.

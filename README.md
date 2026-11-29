# Aspect-Based Sentiment Analysis and Summarization

Summer research internship project — NIT Warangal, April–June 2026.

An interactive Google Colab notebook that retrieves public YouTube comments for a topic, preprocesses text, extracts entities and aspect candidates, clusters semantic embeddings, classifies emotions and generates summaries, charts and reports.

## Architecture

YouTube Data API v3 → spaCy / langdetect → entity and aspect extraction → MiniLM embeddings / HDBSCAN → DistilRoBERTa emotion classification → BART summarization → interactive reports.

## Run in Google Colab

1. Open `internship_project.ipynb` in Google Colab. A GPU runtime is recommended.
2. Enable YouTube Data API v3 in [Google Cloud Console](https://console.cloud.google.com/apis/library/youtube.googleapis.com) and create an API key restricted to that API.
3. In Colab, open Secrets (key icon), add `YOUTUBE_API_KEY` with your own key, and enable notebook access. Never commit the key.
4. Run the installation cells, including the spaCy English model download. Restart the runtime if prompted.
5. Run the remaining cells, enter a topic in the widget and start analysis.

Dependencies are listed in `requirements.txt` and installed by the notebook. Model downloads require internet access; YouTube requests require available API quota.

## Limitations

Emotion classification is performed on comments associated with aspects, not with a dedicated aspect-conditioned sentiment classifier. Results depend on comment availability, filtering, clustering and model quality. No verified compression benchmark is included. End-to-end execution of this packaged version has not been verified. Dependencies other than spaCy are not version-pinned.

## Security

The notebook reads the API key through Google Colab Secrets. Saved outputs have been removed. Do not publish API credentials or private research data.

# Asset Protection Flask App

A Flask web application for asset protection services.

## Deployment

This app is configured for automatic deployment to Google Cloud App Engine via Cloud Build.

## Files

- main.py - Main Flask application
- equirements.txt - Python dependencies
- pp.yaml - App Engine configuration
- cloudbuild.yaml - Cloud Build configuration for automated deployment

## Local Development

`ash
pip install -r requirements.txt
python main.py
`

## Deployment

Push to the main branch to trigger automatic deployment via Google Cloud Build.

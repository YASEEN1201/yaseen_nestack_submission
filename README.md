# Nestack Structured Data Extractor

## Tech Stack
- Node.js
- Express.js
- Gemini API (gemini-2.5-flash-lite)

## Setup

1. Install dependencies
npm install

2. Add API key in .env

3. Run server
npm start

## Endpoint

POST /extract

Request:
{
  "text": "your input text"
}

## Prompt Strategy

The prompt explicitly instructs the LLM to:
- Extract specific fields
- Return strict JSON format
- Provide confidence per field
- Assign low confidence for missing fields

This ensures varied confidence scores across fields.

## Confidence Logic

- confidence < 0.75 → needs_review = true
- If any field needs review → review_required = true

## Output

All 5 sample inputs processed and stored in results.json.
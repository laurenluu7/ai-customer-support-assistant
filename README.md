# AI Customer Support Assistant

## Problem & Solution

**Problem Statement:** Small cafe businesses routinely field high volumes of repetitive customer inquiries — including operating hours, location, menu offerings, and table availability — through phone calls, social media, and in-person interactions. This administrative burden diverts staff attention from core service operations and can result in delayed response times, missed reservation opportunities, and reduced overall customer satisfaction.

**Solution:** This project delivers an AI-powered customer support assistant that automates responses to common inquiries using accurate, up-to-date business information, while also facilitating appointment and table booking through a conversational interface. By handling routine interactions autonomously and escalating complex requests to staff when necessary, the assistant reduces operational overhead and improves responsiveness for cafe businesses.

## Target Users

The primary target users for this application are small, independently operated cafe businesses seeking to streamline customer communication without incurring the overhead of hiring additional administrative or front-of-house staff. This includes single-location cafes, coffee shops, and similar small food-and-beverage establishments that experience recurring customer inquiries and manage table reservations or informal bookings.

## Success Metrics

The success of this project will be evaluated against the following metrics:

- **Response Time:** Reduction in average time to respond to customer inquiries compared to manual handling.
- **Booking Conversion:** Increase in the number of completed table reservations or bookings facilitated through the assistant.
- **Query Resolution Rate:** Percentage of customer questions successfully resolved by the assistant without requiring staff escalation.
- **Customer Satisfaction:** Qualitative or survey-based feedback indicating improved customer experience when interacting with the assistant.

## Tech Stack

- Python / Flask
- OpenAI API
- SQLite (local) → Supabase (planned)
- Deployed via Vercel

## Setup

1. Clone this repo
2. Create a virtual environment: `python -m venv venv`
3. Activate it and run `pip install -r requirements.txt`
4. Copy `.env.example` to `.env` and add your OpenAI API key
5. Run `python app.py`
6. Visit `http://localhost:5000`

## Status

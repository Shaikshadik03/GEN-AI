# n8n + Google Gemini — AI Food Delivery Chatbot

## What is This Tool?
This project combines **n8n** with **Google Gemini** (`models/gemini-3.8-flash`) to build a conversational AI agent capable of taking food orders, remembering chat context, and running custom JavaScript tools.

## What I Learned
- Configuring an AI Agent node with a low temperature (`0.3`) for consistent order handling.
- Using `Simple Memory` (context window: `20` messages) to maintain multi-turn conversation state.
- Writing a custom JavaScript Code Tool (`calculate_order_total`) for accurate pricing, tax, and delivery fee calculations instead of relying on LLM math.

## What I Built
- **Workflow:** *AI Food Delivery Chatbot* (`Campus Bites` fictional menu)
- **Key Components:**
  - `Customer Chat` (streaming trigger)
  - `Food Order Agent` (`models/gemini-3.8-flash`, temp `0.3`)
  - `Simple Memory` (window `20`)
  - `calculate_order_total` (JS Code Tool)
- **Test Case Verified:** 1 Veg Burger + 2 Cold Coffees = `Rs 386.50` (including 5% GST `Rs 16.50` + `Rs 40` delivery).
- **Workflow JSON:** [`AI Food Delivery Chatbot.json`](./AI%20Food%20Delivery%20Chatbot.json)
- **Google Drive Link:** https://drive.google.com/file/d/1DrcyXFwaWTfLTeRG4XBKCk6Py-hrG8UN/view?usp=sharing

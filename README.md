# Gemini AI Chatbot — Gradio Frontend

A simple chat interface built with **Gradio** that sends user messages to a FastAPI backend and displays the Gemini-generated response.

## Tech Stack

- Python
- Gradio
- Requests
- FastAPI backend
- Google Gemini API (through the backend)

## How It Works

1. The user enters a message in the Gradio interface.
2. The frontend sends the message to the backend's `POST /chat` endpoint.
3. The backend requests a response from Gemini.
4. The frontend displays the returned answer.

## Run Locally

1. Clone this repository and open its folder.
2. Create and activate a virtual environment.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Configure the backend URL using an environment variable:

   **Windows PowerShell**
   ```powershell
   $env:FASTAPI_URL="http://127.0.0.1:8000/chat"
   ```

   **macOS / Linux**
   ```bash
   export FASTAPI_URL="http://127.0.0.1:8000/chat"
   ```

5. Start the interface:

   ```bash
   python chat.py
   ```

6. Open the local Gradio URL printed in the terminal.

> Start the FastAPI backend separately before sending messages from the frontend.

## Project Structure

```
.
├── chat.py
└── requirements.txt
```

## Future Improvements

- Add request timeouts and clearer connection-error messages.
- Keep deployment URLs configurable through environment variables.
- Improve input validation and user experience.

---
*Built to practise connecting a Python frontend to a REST API backend.*

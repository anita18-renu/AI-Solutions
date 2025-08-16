# AI Chatbot with Gemini API

This project is an advanced AI chatbot that uses the Gemini API for its backend. It includes a simple web interface for interacting with the chatbot.

## Setup

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/your-repository.git
    cd your-repository
    ```

2.  **Install dependencies:**
    Make sure you have Python 3 and pip installed. Then, install the required packages:
    ```bash
    pip install -r backend/requirements.txt
    ```

3.  **Set the Gemini API Key:**
    You need to get an API key from Google AI Studio. Once you have the key, set it as an environment variable:
    ```bash
    export GEMINI_API_KEY="your-api-key"
    ```

## Running the application

1.  **Start the backend server:**
    ```bash
    python backend/main.py
    ```
    The server will start on `http://127.0.0.1:8080`.

2.  **Open the frontend:**
    Open the `frontend/index.html` file in your web browser. You can now start chatting with the AI chatbot.

## Project Structure

-   `backend/`: Contains the Flask backend server.
    -   `main.py`: The main application file.
    -   `requirements.txt`: The list of Python dependencies.
-   `frontend/`: Contains the HTML/CSS/JS frontend.
    -   `index.html`: The main chat interface.

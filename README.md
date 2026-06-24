# Explosive Chess

Explosive Chess is a two-part chess application built around atomic-style capture mechanics. A React frontend handles the board UI and player flow, while a Flask backend owns move validation, game state, and AI move selection through the game engine.

## Description

The game starts from a standard chess position, then applies explosive capture rules on the backend. The engine keeps the board state, checks legality, and drives the AI evaluation that chooses computer moves. The interface supports local play and AI play, with the current board state mirrored through API calls so the UI stays in sync with the engine.

## Pipeline

```mermaid
flowchart LR
	A[React frontend] --> B[Flask API]
	B --> C[python-chess board state]
	C --> D[Explosive move validation]
	D --> E[AI evaluation and move selection]
	E --> B
	B --> A
```

In practice, the flow is:

1. The React app renders the board and captures user input.
2. The frontend sends moves and status requests to the Flask API on port 5000 by default.
3. The backend updates the board with explosive capture rules and validates legality.
4. If AI mode is active, the backend evaluates the position and returns the next move.
5. The frontend re-renders from the response data.

## How to Run

### Backend

1. Open a terminal in the `backend` folder.
2. Install Python dependencies:

```bash
pip install -r requirements.txt
```

3. Start the Flask server:

```bash
python app.py
```

The API runs on `http://localhost:5000`.

### Frontend

1. Open a second terminal in the `frontend` folder.
2. Install dependencies:

```bash
npm install
```

3. Start the React app:

```bash
npm start
```

If you need to point the frontend at a different backend URL, set `REACT_APP_API_URL` before starting the app.

### Production

For deployment, the backend is configured to run with Gunicorn from `backend/app.py`.

# Explosive Chess (Atomic Chess)

A modern chess game with explosive atomic rules. When a piece is captured, it causes an explosion affecting surrounding pieces (except pawns). Built with React frontend and Flask backend with AI opponent.

## 🎮 Features

- **Explosive/Atomic Chess Rules**: Captures trigger explosions in surrounding squares
- **AI Opponent**: Multiple difficulty levels (Easy, Medium, Hard)
- **Local Multiplayer**: Play against a friend
- **Move Validation**: All chess rules enforced including checks and special moves
- **Visual Effects**: Explosion animations and effects
- **Move History**: Track all moves during the game
- **Captured Pieces Display**: See captured pieces for both players
- **Game Timer**: Optional timer for competitive play
- **Responsive UI**: Modern, clean interface

## 📋 Requirements

### Backend
- Python 3.11 or higher
- pip (Python package manager)

### Frontend
- Node.js v16 or higher
- npm v8 or higher

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/Pranjaltalreja08/Explosive-chess-using-React-frontend-flask-backend.git
cd Explosive-chess-using-React-frontend-flask-backend
```

### 2. Backend Setup

```bash
# Navigate to backend directory
cd backend

# Install Python dependencies
pip install -r requirements.txt

# Run the Flask server
python app.py
```

The backend will start on `http://localhost:5000`

### 3. Frontend Setup

Open a new terminal:

```bash
# Navigate to frontend directory
cd frontend

# Install Node.js dependencies
npm install

# Start the React development server
npm start
```

The frontend will open automatically at `http://localhost:3000`

## 🎯 How to Play

1. **Choose Game Mode**: Select between Local Multiplayer or vs AI
2. **Select Difficulty** (AI mode): Choose Easy, Medium, or Hard
3. **Make Moves**: Click a piece to select it, then click a valid square to move
4. **Explosive Captures**: When you capture a piece, surrounding pieces (except pawns) explode!
5. **Win Condition**: Checkmate or explode the opponent's king

## 📁 Project Structure

```
├── backend/
│   ├── app.py                    # Main Flask application
│   ├── requirements.txt          # Python dependencies
│   ├── .gitignore               # Backend ignore file
│   └── engine/
│       └── chess_engine.py      # Chess AI engine
├── frontend/
│   ├── package.json             # Node.js dependencies
│   ├── public/                  # Static assets
│   └── src/
│       ├── components/          # React components
│       ├── context/             # React context providers
│       ├── pages/               # Page components
│       └── services/            # API services
├── README.md
└── vercel.json                  # Vercel deployment config
```

## 🌐 Deployment

### Deploy Frontend to Vercel

1. Push your code to GitHub
2. Go to [Vercel](https://vercel.com)
3. Import your GitHub repository
4. Set the root directory to `frontend`
5. Add environment variable: `REACT_APP_API_URL=<your-backend-url>`
6. Deploy!

### Deploy Backend to Render (Free Tier)

1. Push your code to GitHub
2. Go to [Render](https://render.com)
3. Create a new Web Service
4. Connect your GitHub repository
5. Set:
   - **Root Directory**: `backend`
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `gunicorn app:app`
6. Add to requirements.txt: `gunicorn==21.2.0`
7. Deploy!

### Other Free Backend Options

- **Railway**: Similar to Render, supports Flask apps
- **PythonAnywhere**: Free tier available for Flask apps
- **Fly.io**: Free tier with global deployment

## 🔧 Environment Variables

Create a `.env` file in the frontend directory:

```env
REACT_APP_API_URL=http://localhost:5000
```

For production, update with your backend URL.

## 📝 API Endpoints

### Backend API

- `POST /newgame` - Start a new game
- `GET /gamestate` - Get current game state
- `POST /makemove` - Make a player move
- `POST /aimove` - Get AI move
- `POST /api/validate-move` - Validate a move
- `GET /api/health` - Health check

## 🐛 Common Issues

### Backend won't start
- Make sure Python 3.11+ is installed
- Install all dependencies: `pip install -r requirements.txt`
- Check if port 5000 is available

### Frontend can't connect to backend
- Ensure backend is running on port 5000
- Check CORS settings in `app.py`
- Update API URL in frontend configuration

### Dependencies issues
- Clear npm cache: `npm cache clean --force`
- Delete `node_modules` and run `npm install` again
- Update Python packages: `pip install --upgrade -r requirements.txt`

## 👥 Team Members

- Muhammad Hamza (k224523)
- Talha Durrani (k224144)
- Pranjal Talreja (k224503)

## 📄 License

This project is for educational purposes.

## 🎥 Demo

[Project Demo Video](https://drive.google.com/file/d/15beYJSg9m2Nm3ZI_571Wjd1jDlDb4D2N/view?usp=sharing)

---

Enjoy playing Explosive Chess! 💥♟️

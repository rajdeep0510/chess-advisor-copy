# Chess Advisor & Coach Platform

A comprehensive platform to analyze chess games, identify patterns, and generate professional coaching reports using FastAPI, Stockfish, and React.

## Project Structure
- `backend/`: FastAPI application for fetching, analyzing, and storing games.
- `detection/`: YOLOv8-based module for chess piece detection and FEN generation.
- `frontend/`: React application for visualization (To be initialized).

## Key Features
- **Deep Analysis (Backend):** Integrated Stockfish engine for move-by-move evaluation.
- **Board Detection (Vision):** YOLOv8 model trained to recognize all 12 chess piece types from board images.
- **FEN Generation:** Converts detected piece positions into standardized FEN strings for engine analysis.
- **Tactical Validator:** Detects human-readable errors like "Hanging Piece", "Missed Fork", and "Promotion Error".
- **Opening Horizon:** ECO-based database for identifying 3,000+ opening variations.
- **Professional Reporting:** Automated PDF report generation with Radar Charts, Grades (A+ to F), and Lessons.

## Detection Module Setup
1. Navigate to the `detection` directory:
   ```bash
   cd detection
   ```
2. Ensure `ultralytics` is installed:
   ```bash
   pip install ultralytics
   ```
3. Run a test inference:
   ```bash
   python run.py
   ```
   Results will be saved in `detection/outputs/`.


## Backend Setup
1. Navigate to the `backend` directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the API:
   ```bash
   python main.py
   ```
   The API will be available at `http://localhost:8000`.
   Docs at `http://localhost:8000/docs`.

### Running the CLI Advisor
You can also run the analysis and generate reports directly from the terminal:
```bash
python run_advisor.py {username} --limit 5 --pdf
```
- `{username}`: Chess.com or Lichess username.
- `--limit`: Number of recent games to analyze (default: 5).
- `--pdf`: Generates a professional PDF coaching report in `backend/data/reports/`.

## Frontend Setup
1. Navigate to the `frontend` directory:
   ```bash
   cd frontend
   ```
2. Initialize React (e.g., using Vite):
   ```bash
   npm create vite@latest . -- --template react-ts
   ```
3. Install dependencies and run:
   ```bash
   npm install
   ```
# chess-advisor-copy

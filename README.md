# Quizzler — Python GUI Quiz

![Animation.gif](Animation.gif)

Interactive True/False quiz game built with Python Tkinter.  
Questions are loaded live from the Open Trivia DB API.

## Features
- Modern Tkinter interface with score tracking and feedback
- Questions fetched live from Open Trivia DB (random each run)
- True/False buttons with images and color feedback

## How to Run
1. Make sure all files (`main.py`, `data.py`, `question_model.py`, `quiz_brain.py`, `ui.py`) are in one folder.
2. Add images for buttons in an `images/` folder (`true.png`, `false.png`).
3. Requires Python 3.x, `requests`, and `tkinter` (comes with standard Python).
4. Run:
    ```bash
    python main.py
    ```

## Requirements
- Python 3.x
- requests
- tkinter (standard with Python)
- images/true.png and images/false.png

## License
MIT

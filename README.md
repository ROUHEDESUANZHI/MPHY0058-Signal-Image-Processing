# MPHY0058-Signal-Image-Processing
MPHY0058 Group Coursework – Heart Rate Estimation Using Optical Signals and Video Processing
# MPHY0058 Group Coursework - Signal and Image Processing

## Project Overview
This project is developed for a medical technology start-up focusing on improving patient well-being through image and signal processing. The objective is to develop Python algorithms to estimate heart rates using two different methods:
1. **Optical Sensor Analysis (Problem 1)**: Calculating heart rate from a CSV time-series dataset (`heat_beat_signal.csv`) using Fast Fourier Transform (FFT) and bandpass filtering.
2. **Video Analysis (Problem 2)**: Extracting heart rate from a video recording of a finger over a camera lens (`video_of_finger.MOV`) by analyzing the mean grayscale value of each frame over time.

## How to Run the Code
1. Clone this repository to your local machine.
2. Ensure you have Python installed, then install the required dependencies to avoid version conflicts:
   `pip install "numpy<2" "opencv-python<5" pandas matplotlib scipy`
3. Open `coursework.ipynb` in VS Code or Jupyter Notebook.
4. Run all cells sequentially. The unified plot formatting and `save_fig()` function will automatically save all generated high-resolution plots into the `figures/` directory.

## Team Members & GitHub Usernames
* **MINGLIANG ZHOU**: [zhoumingliang0580@outlook.com] - Repository Management, Plot Formatting & Report Structure
* **YAOJING TAN**: [rouhedesuanzhi@gmail.com] - Video Analysis (Problem 2) & Repository Integration
* **MINGYING TENG**: [mengyingteng87@outlook.com] - Optical Sensor Analysis (Problem 1) & Validation
* **TINACY XIONG**: [Tinacy2025@outlook.com] - Code Documentation, Introduction & English Proofreading

## Repository Structure
* `data`- Contains the raw datasets (CSV and MOV files).
* `figures` - Automatically generated high-resolution plots for the report.
* `coursework.ipynb` - The main Python notebook containing all processing steps.
* `Report.docx` - The main report document containing methodology, results, and discussion.
# Lab Assignment 2 — Words and Pixels

ARTI 303 — Programming for AI

## What this assignment is about

A model never sees a sentence or a photo. It only sees numbers. Before any model can learn from your data, someone has to turn raw text and raw pixels into clean, consistent numbers, and when this step goes wrong, nothing crashes. The model just learns from bad input.
k
The point of this assignment is to make you **do the preparation yourself**, on text and a photo that you chose, and look at what comes out.

You will complete two short coding questions in one notebook, by filling in the cells marked `# YOUR CODE`. **Question 1** is about words: clean a review, remove stop words, and count what is left. **Question 2** is about pixels: turn your own photo into the input a model expects.

## How to submit

1. In the notebook: *Kernel -> Restart and Run All*, with no red errors.
2. Push the notebook and `my_photo.jpg` to your GitHub repository.
3. Fill in the submission document (team, GitHub link, one screenshot for each question) and upload it to Blackboard.

## Repository Structure

- `Assignment2.ipynb` - Assignment notebook.
- `my_photo.jpg` - Original input photograph (to be added).
- `requirements.txt` - Required Python packages.
- `CONTRIBUTING.md` - Team collaboration guidelines.
- `README.md` - Assignment documentation.
- `.gitignore` - Ignored local files and directories.

## Environment Setup

1. Clone the repository.
2. Open the repository in VS Code.
3. Create a virtual environment:

   ```bash
   python -m venv .venv
   ```

4. Activate the environment (Windows Git Bash):

   ```bash
   source .venv/Scripts/activate
   ```

5. Install the required packages:

   ```bash
   python -m pip install -r requirements.txt
   ```

6. Open `Assignment2.ipynb`.
7. Select the `.venv` Python kernel.

## Team Collaboration

- Follow the guidelines in `CONTRIBUTING.md`.
- Preserve the original function and variable names.
- Complete only the assigned sections.
- Use original text and photography.

## Deadline

December 8, 2026.

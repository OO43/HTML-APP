# HTML App Project

This repository contains a small HTML/Python web project.

## Project structure

- `main.py`
  - A Python entrypoint for a web application.
  - Imports `FastAPI` and `BaseModel`, indicating it is intended to run as a FastAPI app.

- `index.html`
  - A simple static landing page titled `BSTM`.
  - Shows a background image and a profile image from the `images/` folder.
  - Includes minimal inline CSS for layout and styling.

- `images/`
  - Directory for image assets used by `index.html`.
  - Contains background and profile pictures referenced by the page.

- `__init__.py`
  - Empty file that makes this directory a Python package.

- `.venv/`
  - Local Python virtual environment for dependencies and runtime isolation.

- `README.md`
  - This file, containing an overview of the project.

## Notes

- The project contains both a static HTML page and a Python application file.
- To run the Python app, activate the virtual environment in `.venv/` and install required packages if needed.

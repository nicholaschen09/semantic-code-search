# Semantic Code Search

## Using Jupyter Notebook

### Setup with uv (Recommended)

`uv` is a fast Python package installer. If you have it installed:

1. Create a virtual environment and install dependencies:
```bash
uv venv
source .venv/bin/activate  # On macOS/Linux
# or
.venv\Scripts\activate  # On Windows
uv pip install -e .
```

Or use uv's built-in environment management:
```bash
uv sync  # Creates venv and installs dependencies from pyproject.toml
```

2. Start Jupyter Notebook:
```bash
jupyter notebook
```

Or use JupyterLab (recommended):
```bash
uv pip install jupyterlab
jupyter lab
```

### Setup with pip (Alternative)

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Start Jupyter Notebook:
```bash
jupyter notebook
```

Or use JupyterLab (recommended):
```bash
pip install jupyterlab
jupyter lab
```

### Running Notebooks

- Open `example.ipynb` to see a basic example
- Create new notebooks in this directory
- All notebooks will have access to the project's Python environment

### Tips

- Use `%matplotlib inline` for inline plots
- Install additional packages with `!uv pip install package-name` (if using uv) or `!pip install package-name` in a notebook cell
- Use `!python script.py` to run Python scripts from notebooks
- With uv, you can also use `uv add package-name` to add dependencies to the project

# uv(1)

## Quick Tryout of some Python Code

    uv venv                                 # no need to `source .venv/bin/activate`
    uv pip install PACKAGE
    uv run main.py
    echo "import sys; print(sys.version)" | uv run -

## Existing Modern Project

    git clone ...
    uv sync                                 # given pyproject.toml & uv.lock, create .venv and install packages
    uv run main.py

## Existing Legacy Project

    git clone ...
    uv venv                                 # create virtual environment with global Python
    uv pip install -r requirements.txt      # install from a requirements.txt file
    uv run main.py

## Project Development

    uv init my_project
    uv add PACKAGE                          # add package to pyproject.toml & uv.lock and install into .venv
    uv run main.py

## Tools

    uv tool install PACKAGE                 # globally install executable PACKAGE into `~/.local/bin`
    uv tool dir                             # where is it installed to?
    uv tool list                            # list installed packages

    uv run --with ipython ipython           # run IPython without installing it globally or adding it to a project
    uv run --with ipython --with requests --with pandas ipython



# py_projects

A collection of small Python projects. They share one Docker setup, so you can run them without installing Python locally.

## Projects

| Project | Description |
| --- | --- |
| [number_guessing_py](number_guessing_py/) | Two-player terminal game: crack a secret 4-digit code using `*` / `+` / `-` hints. |

## Requirements

Either:

- **Docker** with the Compose plugin, or
- **Python 3.12+**. No third-party packages are needed.

## Running with Docker

The [Dockerfile](Dockerfile) builds a `python:3.12-slim` image. [compose.yaml](compose.yaml) mounts the project folder into `/app`, so edits to the source take effect without rebuilding.

```sh
docker compose build
docker compose run --rm number_guessing
```

Use `run` instead of `up`: the game reads keyboard input, and `run` attaches your terminal directly.

## Running locally

```sh
python number_guessing_py/src/number_guessing.py
```

## Adding a new project

1. Create a folder such as `my_project/` containing `src/`, `requirements.txt` and a `README.md`.
2. Add a service for it in [compose.yaml](compose.yaml):

   ```yaml
   my_project:
     build: .
     volumes:
       - ./my_project:/app
     command: python src/main.py
     stdin_open: true
     tty: true
   ```

3. If it needs packages, list them in its `requirements.txt` and install them in the container, for example with `command: sh -c "pip install -r requirements.txt && python src/main.py"`.
4. Add a row to the table above.

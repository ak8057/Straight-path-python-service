# golden-path-python-service

Version: 1.0.0

`golden-path-python-service` is a minimal Flask service used as a benchmark repository for repository readiness assessments. It has no external services, no database, and no environment variables required to run.

## Project Structure

- `app.py` - Flask application with `GET /` and `GET /health`
- `requirements.txt` - Minimal Python dependencies
- `tests/test_app.py` - Pytest coverage for the endpoints
- `Dockerfile` - Container build and run instructions
- `.github/workflows/ci.yml` - GitHub Actions CI workflow

## Prerequisites

- Python 3.11
- `pip`
- Docker, if you want to build and run the container image

## Setup

Create an isolated environment and install dependencies:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Run

Start the application locally:

```bash
python app.py
```

The service listens on `http://127.0.0.1:5000`.
If port `5000` is already in use on your machine, set `PORT` to another open port before running the same command.

## Build

There is no separate application build step. To verify the project locally, install dependencies and run the tests.

## Test

Run the test suite with:

```bash
pytest
```

## Docker

Build the image:

```bash
docker build -t golden-path-python-service .
```

Run the container:

```bash
docker run --rm -p 5000:5000 golden-path-python-service
```

Then verify the endpoints:

```bash
curl http://127.0.0.1:5000/
curl http://127.0.0.1:5000/health
```

## Endpoints

`GET /`

```json
{
  "status": "ok",
  "service": "golden-path-python-service"
}
```

`GET /health`

```json
{
  "health": "healthy"
}
```

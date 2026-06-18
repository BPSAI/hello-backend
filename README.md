# hello-backend

> **C2 test fixture** — Python Flask API with `/hello` endpoint.

This repository exists solely as a test fixture for the paircoder-c2 engage
pipeline. It provides a minimal Flask application with `.paircoder/` scaffolding
and a backlog document ready for engage execution.

## Purpose

- Used by `tests/c2/fixtures/hello-backend.bundle`
- Validates that engage can operate on a backend-style repo with full `.paircoder/` scaffold
- Includes an engage-compatible backlog for end-to-end pipeline testing
- Kept intentionally minimal — do not add production dependencies

## Structure

```
app.py              — Flask app with /hello endpoint
requirements.txt    — Python dependencies
.paircoder/         — paircoder scaffold
  config.yaml       — project configuration
  context/state.md  — current state
  capabilities.yaml — role capabilities
```

## Running locally

```bash
pip install -r requirements.txt
python app.py
# GET http://localhost:5000/hello
```

## Regenerating the bundle

```bash
git clone git@github.com:BPSAI/hello-backend.git /tmp/hb
cd /tmp/hb
git bundle create hello-backend.bundle --all
cp hello-backend.bundle <paircoder-c2>/tools/cli/tests/c2/fixtures/
```

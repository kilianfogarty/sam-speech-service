# sam-speech-service
Modular speech service to be used with ViVE's SAM chatbot on prem for privacy.

Siyu:
If you could commit to main while we get started to update requirements.txt, pyproject, associated docker config, that would be awesome. Otherwise if you could use conventioanl commits and branch for any major work so we can do PRs and merge cleanly for major work that would also be awesome. Also, once we get to the gateway, stt, tts, ie real code writing, if you could commit unit tests for each commit that would be great! One last thing I forgot to add earlier, please add a google style docstring at the top of any important python files and additionally for any complicated functions. Also, please use type hints so the unit tests can verify function inputs/ outputs.

TODO:
1. Set up linting, formatting, pre-commit hooks (I have done this before so if you want to leave it to me that is just fine.)
2. Determine dependency requirements and update requirements and pyproject with them.
3. Update Dockerfile, compose, .dockerignore with appropriate container startup and ports.
4. Find audio and text snippets for future testing.
5. FastAPI gateway
6. STT
7. TTS
8. Testing
9. Documentation
10. Upload your awesome diagram to README!





# SAM Speech Service
## Overview
The modular speech service will be used with ViVE's SAM chatbot to provide speech recognition and speech synthesis capabilities through an unified API. The speech service will be deployed on premise to ensure privacy.
## Features
- Speech-to-text transcription
- Text-to-Speech synthesis
- Unified REST API
- Docker-based deployment
## Technology Stack
| Component | Technology|
|---|---|
|Language|Python|
|API framework| FastAPI|
|STT|NVIDIA Parakeet|
|TTS|Kokoro|
|Containerization|Docker|
|Testing|Pytest|
## Architecture
The speech service follows a modular monolith architecture, with a unified FastAPI application and independent STT and TTS modules deployed within a single Docker container.

**-- ADD DIAGRAM HERE LATER --**

For detailed system design, component responsibilities, data flow, and architectural decisions, see the 
[Architecture Documentation](docs/architecture.md).

## Prerequisites
### Local Development
- Python
- Git
### Containerized Deployment
- Docker
- Docker compose
## Local Development
Create and activate a Python virtual environment:

```
python3 -m venv .venv
source .venv/bin/activate
```

Install project dependencies:
```
python -m pip install -r requirements.txt
```
## Running with Docker
Startup command:
```
docker compose up --build
```

## API Endpoints
For the proposed API endpoints and request/resopnse format, see the
[API Design](docs/architecture.md#api-design) section.

## Contributing
- Follow Conventional Commits.
- Use feature branches and PRs for major changes.
- Include unit tests with implementation changes.
- Use Google-style docstrings for important modules and complex functions.
- Include Python type hints.
# Architecture - V1

## Overview
The speech service is a modular, containerized application designed to provide speech recognition (speech-to-text) and speech synthesis (text-to-speech) capabilities to ViVE's SAM chatbot.

This service utilizes a singular container with an unified FastAPI application, NVIDIA Parakeet for speech recognition, and Kokoro for speech synthesis. 

The architecture prioritizes privacy, cost efficiency, and maintainability.

## Design Objectives
- Cost efficient development
- Modular and maintainable implementation
- Interchangeable speech models
- Minimal integration complexity
- Privacy-preserving processing

## System Architecture
The speech service follows a modular architecture built within a single container. The service uses a single FastAPI application to route incoming requests to the appropriate STT or TTS modules.

** MAYBE ADD DIAGRAM HERE?**
## Component Responsibilities
| Component | Responsibility |
|--- | --- |
| FastAPI | Request routing, validation, and response handling |
| STT Module | Audio preprocessing and transcription |
| TTS Module | Speech synthesis and audio formatting |
| SAM Backend | Manages conversations and coordinates requests between SAM and the speech service |

## API Design
| Method | Endpoint | Input | Output | Purpose |
| --- | --- | --- | --- | --- |
| POST |/v1/stt | Audio | JSON transcript | Convert audio to text
| POST | /v1/tts | JSON text | Audio | Convert text to audio
| GET | /health | None | JSON with application's health status | Check whether the API is running
| GET | /ready | None | JSON model | Check whether speech models are ready to run 
## Data Flow
**STT:** Backend -> API -> STT Model -> API -> Backend


**TTS:** Backend -> API -> TTS Model -> API -> Backend

## Architectural Decisions 
### Single-Container Architecture
A single-container architecture was selected over a multi-container approach to reduce expected deployment costs and simplify service management.

STT and TTS remain logically separated to support maintainability and future model replacements.
### STT Model Selection - NVIDIA Parakeet
--REASONING FOR PARAKEET HERE --

### TTS Model Selection -- Kokoro
--REASONING FOR KOKORO HERE --

### FastAPI Framework
FastAPI was selected due to it straightforward request routing, built-in data validation, and support for Python type hints. FastAPI also offers automatically generated documentation that simplifies API testing and integration with the existing SAM backend.

### Data Privacy
The speech service is designed to use stateless processing, where each request is handled independently of previous requests. User audio, transcripts, input text, and generated speech are not retained after processing. This approach prioritizes user privacy by minimizing data retention, reducing the risk of sensitive information being leaked.

## Limitations and Trade-offs
- Shared dependency environment for STT and TTS. However, Kokoro and Nvidia Parakeet currently have compatible dependencies.
- STT and TTS may compete for CPU and GPU processing time due to the one-container approach. One-container should offer cheaper deployment.

## Future Considerations
- Real-time audio
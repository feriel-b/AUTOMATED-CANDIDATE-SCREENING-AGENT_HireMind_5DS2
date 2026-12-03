# HireMind — Automated Candidate Screening Agent

An AI interview-practice and screening prototype. A team of [LangChain](https://www.langchain.com/) agents, running on a local LLM served by [Ollama](https://ollama.com/) (default model: `phi4-mini`), selects interview questions, transcribes spoken answers, analyses voice and facial signals, scores the answers, flags possible cheating and writes an interview summary. It ships as a Streamlit demo and a FastAPI service.

## Features

- **Question selection** from a JSON question bank, filtered by category, difficulty and candidate performance
- **Speech-to-text** with the offline [Vosk](https://alphacephei.com/vosk/) engine
- **Voice analysis**: prosody and stress
- **Facial emotion recognition** from video ([DeepFace](https://github.com/serengil/deepface))
- **Answer evaluation** and an end-of-interview summary
- **Cheating detection** combining video analysis, audio fingerprinting, text perplexity and response timing; an LLM agent explains the signals in plain language with a confidence score
- **CV to avatar**: parses a CV and generates an avatar image with Stable Diffusion

## How it works

```
Streamlit demo ───────────┐
(agents/ui)               ├──> InterviewOrchestrator (agents/crews)
FastAPI service ──────────┘            │
(agents/services/                      ├── interviewer · speech-to-text · prosody · emotion
 interview_simulator)                  ├── evaluator · summarizer
                                       └── cheating detector · avatar generator
```

Each agent (`agents/interview_agents/`) uses an Ollama-hosted LLM (`agents/core/ollama_config.py`) and calls the analysis code in `agents/services/`.

## Requirements

- Python 3.10 or 3.11
- [Ollama](https://ollama.com/download) with the `phi4-mini` model
- Several GB of free disk space (TensorFlow, PyTorch, Stable Diffusion and speech/face models)

## Quick start

```bash
git clone https://github.com/feriel-b/AUTOMATED-CANDIDATE-SCREENING-AGENT_HireMind_5DS2.git
cd AUTOMATED-CANDIDATE-SCREENING-AGENT_HireMind_5DS2

python -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate
```

> **Before installing:** `requirements.txt` pins `pydantic==2.5.3` and `httpx==0.26.0`, which conflict with the LangChain/Ollama versions in `requirements_agents.txt` (they need `pydantic>=2.7.4` and `httpx>=0.27`). Remove those two version pins first. With that change, dependency resolution succeeds on Python 3.11; a full install has not been tested.

```bash
pip install -r requirements.txt -r requirements_agents.txt diffusers accelerate
```

`diffusers` is imported when the orchestrator loads (by the avatar generator), so it is required even if you never generate an avatar.

Then, from the `agents/` folder (data paths such as `data/qa_bank.json` are relative to it):

```bash
cd agents
python scripts/download_models.py   # sentence-transformers, DeepFace and spaCy models
                                    # (the small Vosk English model is already in data/)

ollama serve                        # skip if Ollama already runs as a service
ollama pull phi4-mini
```

Run the Streamlit demo:

```bash
streamlit run ui/demo_streamlit.py
```

or the API:

```bash
uvicorn services.interview_simulator.app:app --port 8001 --reload
```

Interactive API docs are at <http://localhost:8001/docs>.

## Configuration

| Environment variable | Default | Purpose |
|---|---|---|
| `OLLAMA_MODEL_NAME` | `phi4-mini` | Model used by every agent |
| `OLLAMA_BASE_URL` | `http://localhost:11434` | Ollama server address |

## API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Health check and system status (reports an error if Ollama isn't reachable) |
| GET | `/api/status` | Detailed status of the orchestrator, agents and tools |
| POST | `/api/select-questions` | Select questions. Form fields: `categories` (comma-separated), `difficulty` (`easy`/`medium`/`hard`), `num_questions`, `candidate_performance` (`low`/`average`/`high`) |
| POST | `/api/process-answer` | Process and score a candidate's answer (see `/docs` for all fields) |
| POST | `/api/generate-summary` | Generate the interview summary |

```bash
curl -X POST http://localhost:8001/api/select-questions \
  -F "categories=Python,Algorithms" -F "difficulty=medium" -F "num_questions=3"
```

## Tests

```bash
cd agents
pytest tests/test_cheating_detector.py
python tests/test_ollama_agents.py   # needs Ollama running
```

## Repository layout

```
agents/
  core/                 base agent, Ollama configuration, agent tools
  crews/                InterviewOrchestrator
  interview_agents/     one module per agent (interviewer, stt, prosody, emotion,
                        evaluator, summarizer, cheating detector, avatar)
  services/
    interview_simulator/  FastAPI app, speech-to-text, emotion, prosody, stress, evaluator, question bank
    cheating_detector/    video, audio-fingerprint, perplexity and timing checks
    avatar_generator/     CV parser and Stable Diffusion avatar generator
  ui/demo_streamlit.py  Streamlit demo
  data/                 question bank (qa_bank.json) and the Vosk model
  scripts/              model download, question-bank creation, audio/video recording tests
  tests/
cleaning/nlp_cleaning.ipynb   loads two job-postings CSVs (not included in this repo)
requirements.txt              core dependencies
requirements_agents.txt       LangChain / Ollama dependencies
requirements2.txt             alternative LangChain-focused dependency list
Recording 2025-11-11 120548.mp4   screen recording
```

## Status

Prototype.

- The cheating detector runs inside the agents and the demo; it is not a separate service (`agents/services/cheating_detector/app.py` is empty).
- `agents/requirements.txt` and `agents/Dockerfile` are empty; install from the repository root as shown above.

<!-- TODO: add a LICENSE file and fill in authors/credits (team members, course or supervisor). -->

# Rogan-Style Birthday Message Agent

Users want a fast, funny, personalized birthday message crafted in the conversational, comedic style associated with Joe Rogan that references a user-provided topic and recipient details, while staying positive, safe, and clearly framed as a playful homage rather than an actual endorsement.

## Installation

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Set up environment variables:
```bash
cp .env.example .env
# Edit .env with your OpenAI API key
```

## Usage

```bash
python run.py "Your input message here"
```

## Development

This agent is built using the OpenAI Agents SDK and follows canonical patterns from the official documentation.

### Files
- `agent.py` - Main agent implementation
- `run.py` - Command-line interface
- `requirements.txt` - Dependencies
- `.env.example` - Environment configuration template

# My First Google ADK Agent

This project contains my first agent built using Google ADK (Agent Development Kit) while following the official ADK course. It's a learning exercise to understand how to create and deploy AI agents.

## Project Overview

The agent is designed as a **Math Tutor** that assists students with algebra problems. It leverages Google's Gemini 2.5 Flash model to provide patient, step-by-step guidance for problem-solving.

### Agent Details
- **Name**: math_tutor_agent
- **Model**: gemini-2.5-flash
- **Purpose**: Help students learn algebra by guiding them through problem-solving steps
- **Personality**: Patient math tutor

## Prerequisites

- Python 3.11 or higher
- Google Cloud account with ADK access
- Git

## Installation

1. **Clone the repository**:
   ```bash
   git clone <your-repo-url>
   cd adk-workspace
   ```

2. **Create a virtual environment**:
   ```bash
   python -m venv .venv
   ```

3. **Activate the virtual environment**:
   - On Windows: `& .venv\Scripts\Activate.ps1`
   - On macOS/Linux: `source .venv/bin/activate`

4. **Install dependencies**:
   ```bash
   pip install google-adk
   ```

5. **Set up Google Cloud credentials** (if required for ADK):
   - Follow the ADK documentation for authentication

## Usage

1. **Run the agent locally**:
   ```bash
   adk run my_first_agent
   ```

2. **Interact with the agent**:
   - The agent will respond to algebra-related queries
   - Example: "Help me solve 2x + 3 = 7"

## Project Structure

```
adk-workspace/
├── .adk/                 # ADK configuration files
├── my_first_agent/       # Agent package
│   ├── __init__.py       # Package initialization
│   └── agent.py          # Agent definition
├── .gitignore           # Git ignore rules
├── .venv/               # Virtual environment (ignored)
└── README.md            # This file
```

## Learning Journey

This project is part of my ADK learning path. Key concepts covered:
- Agent creation with Google ADK
- Model selection (Gemini 2.5 Flash)
- Agent configuration (name, description, instructions)
- Basic agent deployment

## Next Steps

- [ ] Add more complex agent behaviors
- [ ] Implement multi-turn conversations
- [ ] Add evaluation metrics
- [ ] Deploy to Google Cloud

## Resources

- [Google ADK Documentation](https://developers.google.com/adk)
- [ADK Course](https://developers.google.com/learn/adk)
- [Gemini Models](https://ai.google.dev/models/gemini)

## Contributing

This is a personal learning project, but feel free to suggest improvements!

## License

This project is for educational purposes.
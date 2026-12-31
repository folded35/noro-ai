
# Noro AI — Language Learning Toolkit

Noro AI is an early-stage open-source project designed to make Norwegian language learning more accessible through AI-powered educational tools.

## Live Demo

[Launch Noro AI](https://folded35.github.io/noro-ai/)

Explore interactive Norwegian flashcards featuring:

- Norwegian-Ukrainian translations
- Original Noro illustrations
- Norwegian pronunciation audio
- Interactive double-sided flashcards
- Verb conjugations and practical examples
- Learning progress tracking

No installation or API keys required.

## Mission

To help immigrants, international workers, and independent learners study Norwegian through interactive vocabulary cards and practical examples.

## Prototype Features

- AI-powered vocabulary generation
- Norwegian-Ukrainian translations
- Interactive flashcards
- Verb conjugations and grammar examples
- Text-to-speech pronunciation
- AI-generated educational illustrations
- Automated content generation using n8n
- Structured JSON learning materials

## Technology Stack

- n8n
- JavaScript
- HTML and CSS
- JSON
- Generative AI
- Text-to-Speech APIs

## Development Status

This project is currently in early development.
Initial prototypes have been tested privately.
Source code and documentation are being prepared for public release.

## Roadmap

- [ ] Publish the initial n8n workflow
- [ ] Release the flashcard interface
- [ ] Improve Norwegian pronunciation
- [ ] Expand vocabulary datasets
- [ ] Add installation documentation
- [ ] Introduce automated testing
- [ ] Support additional languages

## Installation and Usage

### Requirements

- An n8n instance (Cloud or self-hosted)
- Google Gemini API credentials
- Microsoft Azure Speech credentials
- A modern web browser

### Setup

1. Download noro-workflow.json from this repository.
2. Open n8n and import the JSON workflow.
3. Configure your Google Gemini credentials.
4. Configure your Azure Speech credentials.
5. Adjust the vocabulary topic and learning level.
6. Execute the workflow.
7. Download the generated interactive HTML file.
8. Open the HTML file in your browser.

### Current Limitations

- The workflow is optimized for five vocabulary items.
- AI-generated translations require human verification.
- Audio may require regeneration after language corrections.
- The project is currently in alpha development.
- Full testing of the public workflow is pending.

## Privacy and Security

API credentials must be configured locally in n8n.
Never publish API keys or access tokens.

## Contributing

Community contributions, feedback, and suggestions are welcome as the project develops.

## Maintainer

Maks Korhun (@folded35)

## License

MIT License.

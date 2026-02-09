# Podcast Studio

Transform your content into professional podcasts with AI-powered text-to-speech and script generation.

## Features

- **Content Processing**: Support for multiple input formats (TXT, JSON, Markdown)
- **AI Script Generation**: Uses OpenAI LLM to create engaging podcast scripts
- **Text-to-Speech**: Generate professional audio using OpenAI TTS with multiple voice options
- **Flexible Styling**: Choose from different podcast styles (conversational, educational, interview, storytelling)
- **Audio Merging**: Combine multiple audio segments into a single podcast file
- **Web Interface**: User-friendly Gradio interface for easy podcast creation

## Project Structure

```
podcast-studio/
├── src/
│   ├── data_processor.py      # Handle input from various sources
│   ├── llm_processor.py        # LLM API integration
│   ├── tts_generator.py        # Text-to-speech generation
│   └── main.py                 # FastAPI/Gradio application
├── templates/                  # Gradio template files
├── requirements.txt
├── README.md
└── .env                        # API keys (not committed)
```

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/podcast-studio.git
cd podcast-studio
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Set up environment variables:
```bash
cp .env.example .env
# Edit .env and add your OpenAI API key
```

## Usage

### Using the Web Interface

Run the Gradio interface:
```bash
python src/main.py
```

Then open your browser to the provided URL (typically `http://localhost:7860`)

### Using the Python API

```python
from src.main import PodcastStudio

studio = PodcastStudio()

# Create podcast from file
result = studio.create_podcast_from_file(
    "content.txt",
    style="conversational",
    voice="nova"
)

# Or create from text
result = studio.create_podcast_from_text(
    "Your content here...",
    style="educational",
    voice="shimmer"
)

print(f"Status: {result['status']}")
print(f"Audio files: {result['audio_files']}")
```

## Configuration

### Available Voices
- nova (default)
- shimmer
- echo
- alloy
- onyx
- fable

### Podcast Styles
- conversational (default)
- educational
- interview
- storytelling

### Supported Input Formats
- .txt (plain text)
- .md (markdown)
- .json (JSON with 'content' field)

## Requirements

- Python 3.8+
- OpenAI API key
- ffmpeg (for audio merging)

## API Keys

You'll need an OpenAI API key to use this application. Get one at:
https://platform.openai.com/account/api-keys

## Cost Considerations

- **Text Generation**: Uses gpt-4o-mini model (~$0.0003 per 1K input tokens)
- **Text-to-Speech**: $0.015 per 1K characters
- **Storage**: Local MP3 files

## Error Handling

The application includes comprehensive error handling for:
- Missing or invalid API keys
- File not found errors
- Content length validation
- TTS generation failures
- Audio merging issues

## Future Enhancements

- [ ] Support for custom voice cloning
- [ ] Podcast editing interface
- [ ] Transcript generation
- [ ] Background music and sound effects
- [ ] Episode scheduling and publishing
- [ ] Analytics and listener tracking

## License

MIT License - see LICENSE file for details

## Support

For issues and questions, please open an issue on GitHub.

## Contributing

Contributions are welcome! Please feel free to submit pull requests.

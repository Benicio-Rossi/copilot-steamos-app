# GitHub Copilot Desktop for SteamOS

A native GTK desktop application for GitHub Copilot on SteamOS and Linux distributions. Provides code completion, AI-powered suggestions, and interactive chat with GitHub Copilot.

## Features

- 🤖 **AI Code Completion** - Real-time code suggestions powered by GitHub Copilot
- 💬 **Chat Interface** - Interactive conversation with Copilot for code generation and questions
- 🔍 **Code Analysis** - Analyze and refactor existing code
- 💾 **Local Caching** - Offline access to previous conversations and suggestions
- 🔐 **Secure Authentication** - Personal Access Token-based authentication
- 🎨 **Native GTK Interface** - Fast, responsive UI native to Linux/SteamOS
- ⚙️ **Configuration Management** - Customizable settings and preferences
- 📝 **Multi-file Support** - Work with multiple code files simultaneously

## System Requirements

- **OS**: SteamOS 3.x, Ubuntu 20.04+, Fedora 34+, or any modern Linux distribution
- **Python**: 3.8 or higher
- **Dependencies**: GTK 3.24+, libadwaita (optional, for modern UI)
- **RAM**: Minimum 2GB
- **Disk**: 500MB free space

## Installation

### From Source (Recommended)

```bash
# Clone the repository
git clone https://github.com/Benicio-Rossi/copilot-steamos-app.git
cd copilot-steamos-app

# Install dependencies
pip install -r requirements.txt

# Run the application
python -m copilot.main
```

### Flatpak Installation (SteamOS/Steam Deck)

```bash
# Install from Flatpak
flatpak install flathub com.github.copilot.desktop

# Run
flatpak run com.github.copilot.desktop
```

### System-wide Installation

```bash
# Install the package
pip install .

# Run from terminal
copilot-desktop
```

## Configuration

### Setting up Your GitHub Token

1. Go to [GitHub Settings > Developer settings > Personal access tokens](https://github.com/settings/tokens)
2. Create a new token with `copilot` scope
3. Launch the application and paste your token in Settings

Alternatively, set the environment variable:
```bash
export GITHUB_TOKEN="your_personal_access_token"
copilot-desktop
```

## Usage

### First Launch

1. Start the application
2. Click **Settings** (gear icon)
3. Enter your GitHub Personal Access Token
4. Click **Save & Test Connection**

### Code Completion

1. Paste or type code in the editor
2. Highlight the section you want suggestions for
3. Click **Get Suggestions** or press `Ctrl+Space`
4. Select from available completions

### Chat Mode

1. Click the **Chat** tab
2. Type your question or request
3. Copilot responds with code or explanations
4. Use **Copy** to insert code into your editor

### Code Analysis

1. Paste code in the editor
2. Click **Analyze Code**
3. View suggestions for improvements, bugs, and best practices

## API Integration

The application uses GitHub's Copilot API endpoints:

- `POST /copilot_internal/v2/token` - Get access tokens
- `POST /copilot_internal/v2/completions` - Code completions
- `POST /copilot_internal/v2/chat/completions` - Chat interface

All API calls include proper authentication and error handling.

## Architecture

### Core Modules

- **`api/client.py`** - GitHub Copilot API client
- **`api/auth.py`** - Authentication and token management
- **`ui/main_window.py`** - Main application window
- **`ui/chat_widget.py`** - Chat interface widget
- **`ui/code_widget.py`** - Code editor widget
- **`core/config.py`** - Configuration and settings
- **`core/cache.py`** - Local data caching
- **`core/logger.py`** - Application logging

### Threading Model

All API calls run on background threads to keep the UI responsive. The application uses Python's `threading` module with proper queue-based communication between threads.

## Security

- ⚠️ **Tokens stored locally** - Your GitHub token is encrypted and stored in `~/.config/copilot-desktop/`
- 🔒 **HTTPS only** - All API communication is encrypted
- 🚫 **No data collection** - This application does not collect or transmit telemetry
- ✅ **Open source** - Code is auditable and community-reviewed

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+Space` | Get code completions |
| `Ctrl+Enter` | Send chat message |
| `Ctrl+C` | Copy selected suggestion |
| `Ctrl+S` | Save current session |
| `Ctrl+Q` | Quit application |
| `F1` | Open help |

## Troubleshooting

### "Authentication Failed"
- Verify your GitHub Personal Access Token is valid
- Check internet connection
- Token may have expired - generate a new one

### "No Suggestions Available"
- Ensure you have a valid GitHub Copilot subscription
- Check your network connection
- Try restarting the application

### "UI not rendering properly"
- Ensure GTK 3.24+ is installed: `gtk-launch --version`
- On SteamOS: `flatpak update`
- Try running with: `GDK_SCALE=1 copilot-desktop`

### Application crashes on startup
- Check logs: `~/.config/copilot-desktop/copilot.log`
- Verify Python dependencies: `pip install -r requirements.txt --upgrade`
- Try removing cache: `rm -rf ~/.cache/copilot-desktop/`

## Development

### Running Tests

```bash
pytest tests/ -v
```

### Building Documentation

```bash
sphinx-build -b html docs/ docs/_build/
```

### Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit changes: `git commit -am 'Add feature'`
4. Push to branch: `git push origin feature/my-feature`
5. Submit a Pull Request

## Performance Optimization

- **Lazy Loading** - UI components load on demand
- **Connection Pooling** - Reuses API connections
- **Smart Caching** - Reduces redundant API calls
- **Background Processing** - Async tasks don't block UI

## Deployment

### SteamOS/Steam Deck
See [SteamOS Deployment Guide](docs/STEAMOS_DEPLOYMENT.md)

### Linux Distribution
See [Linux Deployment Guide](docs/LINUX_DEPLOYMENT.md)

### Docker Container
```bash
docker build -t copilot-steamos-app .
docker run -it --net=host -e DISPLAY=$DISPLAY copilot-steamos-app
```

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

## Acknowledgments

- GitHub Copilot API documentation
- GTK and Python communities
- SteamOS and Linux communities

## Support

- 📖 [Documentation](docs/)
- 🐛 [Report Issues](https://github.com/Benicio-Rossi/copilot-steamos-app/issues)
- 💬 [Discussions](https://github.com/Benicio-Rossi/copilot-steamos-app/discussions)
- 📧 Contact maintainer

---

**Note**: This application requires a valid GitHub Copilot subscription. Not affiliated with GitHub or Microsoft.

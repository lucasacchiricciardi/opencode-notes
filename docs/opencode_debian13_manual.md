# OpenCode Installation Manual for Debian 13 (Trixie)

## 1. Purpose
This manual guides users through installing and performing basic operations with OpenCode on Debian 13 (Trixie) Linux distribution.

## 2. Scope
This manual covers:
- Installation of OpenCode on Debian 13 (Trixie)
- Basic usage instructions for getting started with OpenCode
- Prerequisites and system requirements
- Verification steps to confirm successful installation
- References to additional resources for advanced usage

## 3. Target Audience
- Developers familiar with Linux command line
- Users new to OpenCode but experienced with terminal-based tools
- System administrators setting up development environments
- Anyone wanting to use OpenCode on Debian 13 systems

## 4. Prerequisites and System Requirements
Before installing OpenCode on Debian 13, ensure your system meets these requirements:

### Hardware Requirements
- Modern CPU (64-bit processor)
- 4GB+ RAM recommended for optimal performance

### Software Requirements
- Debian 13 (Trixie) - testing/unstable branch
- Required dependencies: `curl`, `bash`, `ca-certificates`
- Terminal emulator with true color and Unicode support:
  - Recommended: WezTerm, Alacritty, Ghostty, Kitty
  - Standard: GNOME Terminal, Konsole, XTerm
- Internet connectivity for installation and AI model access

### Important Compatibility Notes for Debian 13
Based on user reports, there are some known compatibility considerations:
- GLIBC version compatibility: Ensure your system has compatible GLIBC version
- CPU instruction sets: Some older CPUs may lack required instruction sets (e.g., AVX)
- If experiencing launch issues, consider alternative installation methods (npm vs. binary)

## 5. Installation Instructions

### Primary Installation Method (Recommended)
The official install script is the quickest way to get OpenCode running:

```bash
curl -fsSL https://opencode.ai/install | bash
```

This single command:
- Detects your OS and architecture automatically
- Downloads and installs the appropriate OpenCode binary
- Does not require Node.js or Go to be pre-installed

#### Verification of Installation Success
After installation completes, verify by running:
```bash
opencode --version
```
You should see the version number displayed (e.g., `opencode 1.1.52`).

### Alternative Installation Methods

#### Via npm (Node.js Required)
If you prefer or require Node.js-based installation:
```bash
# Ensure Node.js 18+ is installed
node --version  # Should be v18 or higher

# Install OpenCode globally
npm install -g opencode-ai
```

#### Via Homebrew (macOS and Linux)
```bash
brew install opencode
```

#### Other Package Managers
- Arch Linux: `sudo pacman -S opencode` or `paru -S opencode-bin`
- Nix: `nix run nixpkgs#opencode`
- Docker: Available from Docker Hub
- Building from source: See GitHub repository for instructions

### Post-Installation Configuration
After installation, you need to configure OpenCode to use an AI provider:

#### Method 1: Interactive TUI Configuration (Recommended)
1. Launch OpenCode: `opencode`
2. Run the connect command: `/connect`
3. Select a provider (for beginners, choose "opencode" for OpenCode Zen)
4. Follow the authentication steps (usually involves visiting a URL and entering a code)
5. You should see: "Credential added successfully"

#### Method 2: CLI Authentication
```bash
opencode auth login
```
Follow the prompts to select and authenticate with a provider.

#### Method 3: Environment Variables
Set API keys in your shell configuration file (`~/.bashrc` or `~/.zshrc`):
```bash
# Example for OpenAI
export OPENAI_API_KEY="your-openai-api-key-here"

# Example for Anthropic
export ANTHROPIC_API_KEY="your-anthropic-api-key-here"

# Apply changes
source ~/.bashrc  # or source ~/.zshrc
```

## 6. Basic Usage Instructions

### Launching OpenCode
Start OpenCode in your terminal:
```bash
# For current directory
opencode

# For specific project directory
opencode /path/to/your/project
```

### Initial Setup Workflow
Follow these steps for your first OpenCode session:

1. **Launch OpenCode**: `opencode`
2. **Connect to AI Provider**: Run `/connect` and follow authentication steps
3. **Initialize Project Context** (recommended for project work):
   - Navigate to your project: `cd /path/to/your/project`
   - Launch OpenCode: `opencode`
   - Run initialization: `/init`
   - This analyzes your project and creates an `AGENTS.md` file to help OpenCode understand your codebase

### Essential Commands and Shortcuts

#### Help System
- `opencode --help`: Show CLI help
- `/help` or `Ctrl+X H`: Show TUI help dialog with all commands
- `/models` or `Ctrl+X M`: List available AI models

#### Project Commands
- `/init` or `Ctrl+X I`: Create/update AGENTS.md file for project context
- `/new` or `Ctrl+X N`: Start a new session
- `/sessions` or `Ctrl+X L`: List and switch between sessions

#### Navigation and Interaction
- `Tab`: Toggle between Plan mode and Build mode
- `/`: Open command palette
- `@`: Fuzzy search for files in your project
- Arrow keys / Mouse wheel: Scroll through content
- `Ctrl+X C`: Compact/summarize current session
- `Ctrl+X D`: Toggle tool execution details
- `Ctrl+X E`: Open external editor for message composition
- `Ctrl+X Q` or `/exit` or `/quit` or `/q`: Exit OpenCode

#### Provider Management
- `/connect`: Add or configure AI providers
- `opencode auth list`: View configured providers
- `opencode auth logout`: Remove a provider

### Simple Example Workflow
Here's a basic example to test OpenCode functionality:

1. Open a terminal
2. Create a test directory: `mkdir opencode-test && cd opencode-test`
3. Launch OpenCode: `opencode`
4. Connect to a provider: `/connect` → select provider → authenticate
5. Once connected, ask a simple question like: "What is the capital of France?"
6. Observe the AI's response in the TUI
7. Exit OpenCode: `Ctrl+X Q` or type `/exit`

### Accessing Documentation and Support
- Built-in help: `/help` command
- Official documentation: https://docs.opencode.ai
- Troubleshooting guides: https://docs.opencode.ai/troubleshooting/
- Community support: Discord https://opencode.ai/discord
- Advanced configuration: https://docs.opencode.ai/config/
- Model provider setup: https://docs.opencode.ai/providers/
- GitHub repository and issues: https://github.com/anomalyco/opencode

## 7. Success Criteria
You have successfully completed the OpenCode setup on Debian 13 when:
1. You have followed the instructions to install OpenCode on Debian 13
2. You can launch OpenCode and see the TUI interface
3. You have successfully connected to an AI provider (via `/connect` or `opencode auth login`)
4. You can ask a simple question and receive a response from the AI
5. You have verified the installation with `opencode --version`
6. All steps have been tested and work on a fresh Debian 13 installation

## 8. Related Resources
Refer to these resources for additional information and advanced usage:

- **Official OpenCode Documentation**: https://docs.opencode.ai
- **Installation Guide**: https://docs.opencode.ai/installation/
- **Configuration Options**: https://docs.opencode.ai/config/
- **Provider Setup Instructions**: https://docs.opencode.ai/providers/
- **Troubleshooting Guide**: https://docs.opencode.ai/troubleshooting/
- **Community Discord**: https://opencode.ai/discord
- **GitHub Repository**: https://github.com/anomalyco/opencode
- **CLI Reference**: https://dev.opencode.ai/docs/cli/

## 9. Notes and Best Practices
- Keep OpenCode updated: Regularly run `opencode upgrade` to get latest features and security patches
- For Debian 13 compatibility issues: If the binary install fails, try the npm method instead
- Secure your API keys: Treat them like passwords and never share them publicly
- Project-specific configuration: Use `.env` files in your projects for API keys rather than global environment variables when possible
- Regular backups: Consider backing up your `~/.local/share/opencode/` directory which contains your credentials and session data
# AI Linux Command Assistant (Desktop App)

This project is a standalone desktop application that uses the Gemini API to translate natural language into Linux commands, provides safety-checked explanations, and can execute the commands directly in your local shell after confirmation.

## Why Desktop App?

This project allows users to interact with a desktop application using natural language; the system converts their input into executable terminal commands and runs them locally without restrictions, functioning like an intelligent assistant. It is designed as a desktop app rather than a web application because web apps cannot directly interact with the local terminal or perform system-level tasks securely.

## Features

- **Natural Language to Command**: Type a command in plain English.
- **AI-Powered Explanation**: Understand what a command does before you run it.
- **Dual-Layer Safety Check**: The AI assesses command safety, and the app performs an additional local check against dangerous patterns.
- **Direct Execution with Confirmation**: After generating a command, you can execute it with one click, but only after confirming in a safety dialog.
- **Real-Time Output**: The actual output from your executed command is displayed in the app.
- **Native UI**: A clean and simple UI built with CustomTkinter.

## Setup Instructions

### 1. Prerequisites

- Python 3.8 or later
- `pip` (Python package manager)
- `python3-tk` (for GUI)

### 2. Install System Dependencies

```bash
sudo apt install -y python3-tk python3-pip
```

### 3. Install Python Dependencies

Install the required Python packages:

```bash
pip install --user --break-system-packages -r requirements.txt
```

Or if you prefer using a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 4. Set Your API Key

The application requires a Google AI (Gemini) API key to function.

1. In the root directory of the project, ensure the `.env` file exists.
2. The `.env` file should contain:

    ```
    API_KEY="YOUR_GEMINI_API_KEY_HERE"
    ```

3. Save the file.

### 5. Run the Application

**Option 1: Using the run script (recommended)**

```bash
./run_desktop.sh
```

**Option 2: Manual execution**

```bash
export PATH="$HOME/.local/bin:$PATH"
export PYTHONPATH="$HOME/.local/lib/python3.12/site-packages:$PYTHONPATH"
python3 app.py
```

The desktop application window should now appear.

## How It Works

1. **Input**: Enter a task in the text box (e.g., "find all files larger than 10MB in my home directory").
2. **Generate**: Click "Generate". The app sends your request to the Gemini API.
3. **Review**: The application displays the generated command, an explanation, a safety badge, and a simulated preview.
4. **Execute**: If the command is deemed safe, you can click the "Execute Command" button. A dialog will pop up asking for final confirmation.
5. **View Output**: If you confirm, the command runs locally, and the real output appears in the "Execution Result" section.

## Project Structure

- `app.py` - Main desktop application (CustomTkinter GUI)
- `config.py` - Configuration and environment variable loading
- `executor.py` - Command execution module
- `safety.py` - Safety checking for dangerous commands
- `services/gemini_service.py` - Gemini API integration
- `.env` - Environment variables (API keys)
- `run_desktop.sh` - Helper script to run the application

## Security Notes

- The application includes multiple safety checks before executing commands
- Always review generated commands before execution
- Dangerous commands (like `rm -rf /`) are blocked by the safety system
- You will be prompted for confirmation before any command execution


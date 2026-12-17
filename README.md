# Albus for Windows

Albus is a local-first desktop assistant with chat, voice, and desktop actions. Liquid Glass opens by default in dark mode. Assistant replies appear progressively as they stream.

Download and extract [Albus-Windows-Source.zip](./Albus-Windows-Source.zip). On x64 Windows with Python 3.12 installed, open PowerShell in the extracted folder:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe main.py
```

Select **Set up local model** beside the message box to download the runtime and model. Open **Settings** with **Ctrl+,** to change the theme or choose a voice engine. **F8** opens quick voice by default, and **Snow** toggles the Rust snow effect.

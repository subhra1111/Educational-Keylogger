🔐 Educational Keylogger (Ethical Use Only)

  ⚠ DISCLAIMER — EDUCATIONAL & AUTHORIZED USE ONLY
  This project is strictly for learning, research, and authorized cybersecurity lab testing.
  Unauthorized monitoring, spying, or surveillance is illegal and unethical.
  The author is not responsible for any misuse of this tool.

📌 Project Description

  💠This is a Python-based educational keylogging tool designed for:
  
  💠Cybersecurity learning
  
  💠Malware analysis understanding
  
  💠Secure coding research
  
  💠Ethical hacking labs
  
  💠Red team / blue team testing (with permission)
  
  💠It demonstrates:
  
  💠Keyboard event capturing
  
  💠Secure socket communication
  
  💠Client-server logging
  
  💠Error handling & reconnection logic
  
  💠Cross-platform design principles

⚙️ Features

  💠Real-time keystroke capture
  
  💠TCP-based remote logging
  
  💠Auto reconnection handling
  
  💠Timestamped keystrokes
  
  💠Minimal system footprint
  
  💠Cross-platform (Windows / Linux)
  
  💠Optional console hiding (Windows only)
  
  💠Ethical consent enforcement before execution

📂 Project Structure
  Educational-Keylogger/
  │
  ├── keylogger.py              # Main program
  ├── keylogger.spec            # PyInstaller build configuration
  ├── lab_keylogger_debug.spec  # Debug build spec file
  ├── requirements.txt          # Required Python dependencies
  ├── README.md                 # Project documentation
  └── LICENSE                   # MIT License


🧠 How It Works (High-Level Overview)

  --> Captures keystrokes using Python keyboard hooks.
  
  --> Sends captured keystrokes securely to a listener server.
  
  --> Uses TCP socket communication.
  
  --> Auto reconnects if connection drops.
  
  -->Adds timestamps for logging clarity.

No data is stored locally. All logs are transmitted live.

🛠 Installation
1️⃣ Clone Repository
  git clone https://github.com/YOUR_USERNAME/Educational-Keylogger.git
  cd Educational-Keylogger
2️⃣ Install Dependencies
  pip install -r requirements.txt

Or manually:

pip install pynput
🚀 Usage (Lab / Authorized Environment Only)
Start Listener (Server Side)
nc -lvnp 4444
Run Keylogger (Client Side)
python3 keylogger.py

Listener IP

Listener Port

🧪 Educational Use Cases

  1. Malware behavior analysis
  
  2. Endpoint detection research
  
  3. Digital forensics learning
  
  4. Blue-team detection testing
  
  5. Red-team simulation (authorized only)

🛡 Security & Ethical Notice

This tool:

  ✔ Is designed for education only
  ✔ Should only be used on systems you own or have permission to test
  ❌ Must NOT be used for spying
  ❌ Must NOT be used for illegal surveillance

📜 License

  This project is licensed under the MIT License — free to use for educational and research purposes.

👨‍💻 Author

  Subhranil Bar
  Cybersecurity Student | Ethical Hacker | Security Researcher

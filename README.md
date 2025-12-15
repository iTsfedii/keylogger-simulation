# 🔐 Keylogger Simulation
A Python-based educational keylogger that demonstrates keystroke capture with console and GUI interfaces.  

![Python Version](https://img.shields.io/badge/python-3.7+-blue.svg) ![License](https://img.shields.io/badge/license-MIT-green.svg) ![Status](https://img.shields.io/badge/status-educational-orange.svg) ![Platform](https://img.shields.io/badge/platform-linux%20%7C%20windows%20%7C%20macos-lightgrey.svg)

---

## ⚠️ LEGAL DISCLAIMER
**EDUCATIONAL PURPOSE ONLY** - This software is developed strictly for educational purposes.  Unauthorized use of keylogging software is illegal and punishable by law. Use ethically and legally only. 

---

## 📋 Features
✅ Real-time Keystroke Logging - Captures keystrokes as they happen  
✅ Timestamp Recording - Millisecond-accurate timestamp for each keystroke  
✅ Dual Interfaces - Console and GUI versions available  
✅ File Logging - Automatically saves logs to organized files  
✅ Start/Stop Control - Easy control over logging sessions  
✅ Special Key Detection - Captures Enter, Space, ESC, and more  

## 🎯 Interface Options

| Interface | Best For | Features |
|-----------|----------|----------|
| Console 💻 | Terminal users, automation | Lightweight, fast, ESC to stop |
| GUI 🖥️ | Visual interface, beginners | Buttons, real-time display, user-friendly |

## 🚀 Quick Start

### Installation
```bash
git clone https://github. com/iTsfedii/keylogger-simulation.git
cd keylogger-simulation
pip3 install -r requirements.txt
```

### Usage
**Console Version:**
```bash
python3 keylogger_console. py
```

**GUI Version:**
```bash
python3 keylogger_gui.py
```

### View Logs
```bash
ls logs/
cat logs/keylog_console_*. txt
```

## 📖 Example Output

### Console Version
```
==================================================
  KEYLOGGER SIMULATION - CONSOLE VERSION
  Educational Purpose Only
==================================================

[+] Logging to: logs/keylog_console_20231204_143022.txt
[+] Press ESC to stop logging

[2023-12-04 14:30:25. 123] Key: h
[2023-12-04 14:30:25.234] Key: e
[2023-12-04 14:30:25. 345] Key: l
[2023-12-04 14:30:25.456] Key: l
[2023-12-04 14:30:25. 567] Key: o
[2023-12-04 14:30:26.123] Special: space

[! ] ESC pressed. Stopping keylogger... 

[+] Log saved to: logs/keylog_console_20231204_143022.txt
[+] Keylogger stopped. 
```

### GUI Version
```
==================================================
    🔐 KEYLOGGER SIMULATION - GUI
==================================================

Status: Logging Active ✅

[2023-12-04 14:32:15.123] Key: t
[2023-12-04 14:32:15. 234] Key: e
[2023-12-04 14:32:15.345] Key: s
[2023-12-04 14:32:15. 456] Key: t

==================================================
Log file: logs/keylog_gui_20231204_143215.txt
```

## 📂 Project Structure
```
keylogger-simulation/
├── keylogger_console.py      # Console version
├── keylogger_gui.py          # GUI version
├── logs/                     # Log files storage
├── README.md                 # Project documentation
├── LICENSE                   # MIT License
├── requirements.txt          # Dependencies
└── . gitignore                # Git ignore rules
```

## 🛠️ Requirements
- Python 3.7 or higher
- `pynput` library for keyboard event monitoring
- `tkinter` for GUI (included with Python)

## 🧪 Testing
```bash
# Test Console Version
python3 keylogger_console. py

# Test GUI Version
python3 keylogger_gui. py
```

Test cases cover:
- Regular character keys (a-z, 0-9)
- Special keys (Space, Enter, ESC, Backspace)
- Uppercase and lowercase characters
- Symbols and punctuation
- Real-time logging functionality

## 📚 How It Works

### 1. Initialization
- Creates timestamped log file in `logs/` directory
- Sets up keyboard event listener using `pynput`
- Initializes interface (console or GUI)

### 2.  Keystroke Capture
- **Regular keys:** Captured as characters (a-z, 0-9)
- **Special keys:** Captured with labels (Enter, Space, ESC)
- **Timestamp:** Format `YYYY-MM-DD HH:MM:SS. mmm`

### 3.  Logging
- **Console:** Prints to terminal + writes to file
- **GUI:** Displays in text widget + writes to file
- **File naming:** `keylog_{interface}_{timestamp}.txt`

### 4. Termination
- **Console:** Press ESC key to stop
- **GUI:** Click "Stop Logging" button

## 🔒 Security & Privacy

### Legal Notice
Using keyloggers without authorization is:
- ❌ **Illegal** in most jurisdictions
- ❌ **Unethical** and violates privacy
- ❌ **Punishable** by law

### Appropriate Use
✅ Learning keyboard event handling in Python  
✅ Educational demonstrations in controlled environments  
✅ Testing on **your own systems only**  
✅ Authorized security research  

### DO NOT Use For
❌ Monitoring others without consent  
❌ Stealing passwords or sensitive data  
❌ Any malicious or illegal activities  

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! 

### Ideas for Improvements:
- Add encryption for log files
- Implement clipboard monitoring
- Add mouse click tracking
- Create password masking feature
- Add network logging capabilities
- Web-based dashboard for log viewing

## 📝 License
This project is MIT licensed.

## 👤 Author
**iTsfedii**
- GitHub: [@iTsfedii](https://github.com/iTsfedii)

## 🙏 Acknowledgments
- Built as a cybersecurity learning project
- Developed on Kali Linux
- Inspired by ethical hacking education
- Uses `pynput` library for keyboard monitoring

## ⭐ Show Your Support
Give a ⭐️ if this project helped you learn!

---

<div align="center">

**Built with ❤️ for learning and cybersecurity awareness**

**Remember: With great power comes great responsibility.  Use ethically! ** 🛡️

</div>

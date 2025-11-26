# Hydra-like Brute Force Simulator

A Python-based educational tool that simulates the core functionality of the Hydra brute force tool with a user-friendly GUI interface. Developed for the CSCS 321 Cyber Security class project.

## 🚨 Important Disclaimer

**This tool is for EDUCATIONAL PURPOSES ONLY.**
- Only use on systems you own or have explicit written permission to test
- Unauthorized access to computer systems is illegal
- The developers are not responsible for any misuse
- Intended for cybersecurity education and authorized penetration testing

## 📋 Project Overview

This application demonstrates brute force attack mechanisms against web application authentication systems. It provides a graphical interface to configure and execute password attacks, helping students understand:

- Brute force attack methodologies
- Web application authentication security
- HTTP request/response handling
- GUI development for security tools
- Ethical hacking principles

## ✨ Features
- **User-Friendly GUI**: Built with Tkinter for easy configuration
- **Dual HTTP Method Support**: Both GET and POST requests
- **Real-time Logging**: Live attack progress monitoring
- **Threaded Execution**: Non-blocking GUI during attacks
- **Customizable Parameters**: Field names, URLs, authentication methods
- **Success Detection**: Multiple heuristics for identifying valid credentials
- **Educational Focus**: Clear logging and progress indicators

## 🛠️ Installation

### Prerequisites
- Python 3.6 or higher
- Kali Linux (recommended)
  
### Dependencies
```bash
pip3 install requests beautifulsoup4
```

### Quick Setup
```bash
# Clone the repository
git clone https://github.com/yourusername/hydra-simulator.git
cd hydra-simulator

# Install dependencies
pip3 install -r requirements.txt

# Run the application
python3 hydra_gui.py
```

## 🎯 Usage

### Basic Configuration
1. **Target URL**: The login page URL (e.g., `http://localhost/DVWA/login.php`)
2. **Username**: Target username to test
3. **Password File**: Text file containing password list
4. **Field Names**: Form field names (typically `username`/`password`)
5. **HTTP Method**: POST (recommended) or GET

### Running an Attack
1. Fill in all required fields in the GUI
2. Click "Start Attack" to begin
3. Monitor real-time progress in the log area
4. Successful credentials will be highlighted
5. Use "Stop Attack" to halt execution at any time

## 🧪 Testing Environment

We recommend using **DVWA (Damn Vulnerable Web Application)** for safe testing:

### DVWA Setup
```bash
# Install DVWA on Kali Linux
cd /var/www/html/
sudo git clone https://github.com/digininja/DVWA.git
sudo chown -R www-data:www-data DVWA/

# Configure services
sudo systemctl start apache2
sudo systemctl start mysql

# Access DVWA at: http://localhost/DVWA/
```

### Test Configurations
```python
# For DVWA Login (Real-world simulation)
URL: http://localhost/DVWA/login.php
Method: POST
Username: admin
Password Field: password

# For DVWA Brute Force Module (Educational)
URL: http://localhost/DVWA/vulnerabilities/brute/
Method: GET 
Username: admin
Password Field: password
```

## 📁 Project Structure
```
hydra-simulator/
├── hydra_gui.py          # Main application file
├── passwords.txt         # Sample password dictionary
├── requirements.txt      # Python dependencies
├── README.md            # This file
```

## 🔧 Technical Details

### Built With
- **Python 3** - Core programming language
- **Tkinter** - GUI framework
- **Requests** - HTTP library
- **Threading** - Background task management

### Key Components
- **GUI Layer**: User input and real-time feedback
- **Attack Engine**: Password iteration and request handling
- **Detection Module**: Success/failure analysis
- **Logging System**: Progress tracking and results display

### Success Detection Logic
The tool uses multiple heuristics to identify successful logins:
- HTTP status codes (301, 302 redirects)
- Response content analysis (success keywords)
- Error message absence detection
- Customizable detection patterns

## 🤝 Contributing
This is a class project, but suggestions are welcome:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request


## 🙏 Acknowledgments
- **CSCS 321 Course Staff** - Project guidance and requirements
- **DVWA Project** - Providing a safe testing environment
- **Python Community** - Excellent libraries and documentation

**Remember: Always obtain proper authorization before testing any system. Education without ethics is meaningless.**

*Developed for CSCS 321 Cyber Security - Fall 2025*

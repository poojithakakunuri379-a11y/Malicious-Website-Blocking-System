🛡️ Malicious Website Blocking System

📌 Overview

The Malicious Website Blocking System is a Python-based desktop application built using Tkinter that helps users detect and block access to malicious websites.

It allows users to:

- Check whether a website is malicious
- Maintain a custom blocklist
- Update blocklist from an external source
- Log all access and blocked attempts

---

🚀 Features

✅ URL normalization and validation
✅ Detect malicious websites using blocklist
✅ Add custom websites to blocklist
✅ Update blocklist from remote JSON source
✅ Logging system with timestamps
✅ User-friendly GUI using Tkinter

---

🛠️ Tech Stack

- Language: Python 3
- GUI: Tkinter
- Libraries: requests, json, datetime, urllib
- Storage: Local files ("blocklist.json", "website_access_log.txt")

---

📂 Project Structure

project-folder/
│
├── malware_web_blocker.py
├── blocklist.json
├── website_access_log.txt
└── README.md

---

⚙️ Installation

1. Clone the repository:

git clone https://github.com/poojithakakunuri379-a11y/malicious-website-blocker.git
cd malicious-website-blocker

2. Install dependencies:

pip install -r requirements.txt

---

▶️ Usage

Run the application:

python malware_web_blocker.py

---

🧪 How It Works

1. Enter a website URL
2. System normalizes domain
3. Checks against blocklist
4. If found → 🚫 Blocked
5. Else → ✅ Allowed
6. Logs the activity

---

🔄 Blocklist Update

The system can fetch updated malicious domains from an external API:

https://example.com/blocklist.json

⚠️ Replace with a real threat intelligence source for production use.

---

📜 Logs

All activities are recorded in:

website_access_log.txt

Format:

[YYYY-MM-DD HH:MM:SS] domain - Action

---

⚠️ Limitations

- Basic domain matching (no advanced threat detection)
- Depends on blocklist accuracy
- GUI-only (no web version)

---

🔮 Future Enhancements

- Integration with real threat intelligence APIs (VirusTotal, AbuseIPDB)
- Browser extension support
- Real-time monitoring
- Machine learning-based detection
- Dashboard analytics

---

👨‍💻 Author

Ajay -->Ajay-2266(github)

---

⭐ Use Case

This project is ideal for:

- Cybersecurity beginners
- SOC Analyst practice
- Academic mini projects
- Demonstrating Python + security skills

---# Malicious-Website-Blocking-System

# Phishing-tool

My first simple phishing simulation tool, built in Python with Flask for awareness training and authorized security tests.

> **Authorized use only.** Run this tool only inside an engagement where the target organization has given written permission. Never use it against people or systems you are not authorized to test.

## How it works

1. `pyphish.py` serves a fake login page (`templates/mail.html`) on `http://127.0.0.1:5001`.
2. When someone submits the form, the app **does not store the username or password**. It only records:
   - a unique event ID and the engagement ID,
   - the source IP and the User-Agent,
   - the timestamp,
   - whether a username and a password were filled in (`True`/`False`),
   - a SHA-256 hash of IP + User-Agent + timestamp, as evidence.
3. Each event is appended to `pentest_results.csv` (the header row is created automatically if the file is empty).
4. The user is redirected to a page explaining that this was a security test.
5. `report/result.py` reads the CSV and writes a summary in `pentest_report.txt` (number of submissions, first and last activity, top IPs, recommendations).

## Usage

```bash
python3 -m venv venv
source venv/bin/activate
pip install flask

python3 pyphish.py          # start the simulation on 127.0.0.1:5001
python3 report/result.py    # generate the report from pentest_results.csv
```

The app listens on `127.0.0.1` with Flask debug mode disabled. To expose it during an authorized test, put it behind a reverse proxy rather than binding Flask to `0.0.0.0`.

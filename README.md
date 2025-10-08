# CyberSecurityLab

This repository contains lab files for a cybersecurity workshop. It was initialized on Windows and prepared to be used on other OSes (for example, Zorin OS).

Quick setup

1. Initialize git locally (already done by maintainer):
   - git init
   - git add .
   - git commit -m "Initial commit"

Moving to Zorin OS

Option A — Push to a remote (recommended):
1. Create a remote repo on GitHub/GitLab.
2. Add remote on Windows and push:
   - git remote add origin <url>
   - git branch -M main
   - git push -u origin main
3. On Zorin OS: clone the repo with `git clone <url>` and continue.

Option B — Transfer directly (offline):
1. Create a bundle on Windows:
   - git bundle create lab.bundle --all
2. Copy `lab.bundle` to Zorin (USB/SSH) and run on Zorin:
   - git clone lab.bundle -b main lab

Notes
- Do not commit sensitive keys or VM images. The provided .gitignore excludes common files but review before pushing.
- If you want, I can push this to a remote for you (you'll need to provide or create the remote URL).

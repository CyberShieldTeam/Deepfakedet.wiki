# Quickstart — Run VERITAS Locally

## Requirements

- Git
- Node.js 22.12 or newer (Node.js 24 used in documented clean setup)
- npm
- Python 3.13 for the documented OCR demo preparation

## Windows PowerShell

```powershell
git clone https://github.com/CyberShieldTeam/Deepfakedet.git
cd Deepfakedet
npm ci
py -3.13 -m venv .venv-demo
.\.venv-demo\Scripts\python.exe -m pip install -r ai_service/requirements-demo-lock.txt
.\.venv-demo\Scripts\python.exe -m ai_service.download_ocr
npm run demo
```

The demo launcher uses an isolated case store and prints a temporary sign-in token in the terminal.

## Linux

```bash
git clone https://github.com/CyberShieldTeam/Deepfakedet.git
cd Deepfakedet
npm ci
python3.13 -m venv .venv-demo
.venv-demo/bin/python -m pip install -r ai_service/requirements-demo-lock.txt
.venv-demo/bin/python -m ai_service.download_ocr
npm run demo
```

## Node-only development

```bash
npm ci
npm run dev
```

Open http://localhost:3000. Some OCR, retrieval and classifier capabilities require separate setup.

For ports, recovery and verified environment notes, see [DEMO_SETUP.md](https://github.com/CyberShieldTeam/Deepfakedet/blob/main/docs/DEMO_SETUP.md).


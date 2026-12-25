# FreeArchAI (Beta v1.0)

**FreeArchAI** is an independent, lightweight, 100% offline local AI inference engine and OpenAI-compatible REST API server built to run smoothly on standard Windows/Linux machines.

## Key Features
- **100% Offline & Private:** Runs locally on your machine with zero cloud API fees or data tracking.
- **OpenAI-Compatible REST API:** Drop-in local endpoint (`http://127.0.0.1:7512/v1/chat/completions`) for building your own apps, bots, and tools.
- **Built-in Web Chat UI:** Clean browser interface included out of the box.
- **Auto Model Setup:** Automatically downloads and configures the `Qwen2.5-1.5B-Instruct` GGUF model (~1.12 GB) on first run.
- **Built-in Safety & Privacy Guardrails:** Refuses harmful/illegal prompts and keeps conversations clean.

---

## Quick Start (Windows / Linux)

### 1. Clone or Download the Repository
```bash
git clone https://github.com/kalkshrey-debug/FreeArchAI.git
cd FreeArchAI
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Start the FreeArchAI Server
```bash
python main.py
```
> **Note:** On the very first launch, FreeArchAI will automatically download the 1.5B offline model (~1.12 GB) into your local `.freearchai/models` folder. Every launch after that is instant and 100% offline!

---

## Using the Local API in Python

Once `main.py` is running on port `7512`, you can connect any Python script or app to it:

```python
import requests

url = "http://127.0.0.1:7512/v1/chat/completions"
headers = {"Authorization": "Bearer YOUR_API_KEY"}
data = {
    "messages": [
        {"role": "user", "content": "Give me 3 startup ideas for students."}
    ]
}

res = requests.post(url, json=data, headers=headers)
print(res.json()["choices"][0]["message"]["content"])
```

---

## Roadmap
- **Beta v1.0 (Current):** Core 1.5B offline engine, Web UI, and local REST API on port `7512`.
- **Beta v2.0 (Upcoming):** Local file upload & analysis (`.txt`, `.py`, `.csv`, `.json`) with unsupported format filtering.
- **Future Modules:** `FreeArch Imaginary` (Local Image Generation) & `FreeArch Vignary` (Video Generation).

---

## License
Released for educational, personal, and developer use.

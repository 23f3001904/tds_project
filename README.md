# TDS LLM Code Deployment

This app connects to GitHub using an API token and deploys an LLM-based project to Hugging Face Spaces.

## 🔧 Setup

1. **Clone this repository**

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

```
2. Create and activate virtual environment
```bash
python3 -m venv venv
source venv/bin/activate
```

3. Install dependencies
```bash
pip install -r requirements.txt
```

4. Set up environment variables
```bash
export GITHUB_TOKEN="your_github_token"
export HF_TOKEN="your_huggingface_token"
```

▶️ Run the App
```bash
python app.py
```

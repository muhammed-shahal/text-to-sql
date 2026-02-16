# Pre Requistis

Ollama
```sh
sudo apt-get install zstd
curl -fsSL https://ollama.com/install.sh | sh
ollama pull llama3
```

# Setup

```sh
python3 -m venv venv

pip install -r requirements.txt
```

# Create DB

```sh
python3 create_db.py
```

# Run App
```sh
streamlit run app.py
```

# Questions

“Show me all grades for Aman.”
“What is the average score in Math?”
“Who got a D?”
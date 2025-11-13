EdgeMind Analytics - POC Web Panel

Conteúdo:
- web_app/: painel Flask com autenticação básica (Flask-Login + SQLite)
- web_app/data/odds_hoje.csv: coloque seu CSV aqui
- Instruções rápidas:
    python -m venv venv
    source venv/bin/activate  # ou venv\Scripts\activate no Windows
    pip install -r requirements.txt
    python app.py
- Acesse http://127.0.0.1:5000
- Usuários são armazenados em SQLite (web_app/data/edgemind_users.db)

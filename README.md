# Система консультацій на основі мовної моделі

Навчальний прототип довідкової служби КПІ на основі RAG-підходу. Система приймає питання користувача, шукає релевантні фрагменти у локальній базі знань і формує відповідь. Якщо задано змінну `OPENAI_API_KEY`, використовується OpenAI Responses API; без ключа працює локальний екстрактивний режим.

## Запуск

```bash
python -m venv .venv
.venv\Scripts\activate  # Windows
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Відкрити браузер: `http://127.0.0.1:8000`.

## Тести

```bash
pytest -q
```

## Структура

- `app/main.py` - HTTP API та веб-інтерфейс.
- `app/retrieval.py` - індексатор, TF-IDF та ранжування.
- `app/generator.py` - генерація відповіді через LLM або локальний fallback.
- `app/storage.py` - журнал діалогів SQLite.
- `data/kpi_faq.json` - демонстраційна база знань.

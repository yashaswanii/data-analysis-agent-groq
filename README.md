# 📊 Data Analysis Agent (Groq + LangChain)

A natural-language data analysis agent that lets you **ask questions about your CSV/Excel data in plain English** and get instant answers — powered by [Groq](https://groq.com)'s blazing-fast LLM inference and [LangChain](https://www.langchain.com/)'s pandas dataframe agent.

No SQL. No manual pandas code. Just ask.

```
❓ Question: What is the total revenue by product?
✅ Answer: Laptop generated the highest revenue at $145,320, followed by Monitor at $98,450...
```

---

## ✨ Features

- 🗣️ **Natural language queries** — ask questions about your data like you'd ask a colleague
- ⚡ **Powered by Groq** — near-instant LLM responses using fast open models (Llama 3.3, Mixtral, etc.)
- 📁 **CSV & Excel support** — works with `.csv`, `.xlsx`, and `.xls` files
- 🎲 **Built-in sample dataset** — auto-generates demo sales data if no file is provided
- 💬 **Two modes** — ask a single question via CLI flag, or chat interactively
- 🐼 **Pandas under the hood** — the agent writes and executes real pandas code to answer your questions

---

## 🛠️ Tech Stack

| Component | Purpose |
|---|---|
| [LangChain](https://python.langchain.com/) | Agent orchestration |
| [langchain-experimental](https://github.com/langchain-ai/langchain-experimental) | Pandas dataframe agent |
| [langchain-groq](https://python.langchain.com/docs/integrations/chat/groq/) | Groq LLM integration |
| [Groq API](https://console.groq.com/) | Fast LLM inference (Llama 3.3 70B by default) |
| [pandas](https://pandas.pydata.org/) | Data manipulation |
| [python-dotenv](https://pypi.org/project/python-dotenv/) | Environment variable management |

---

## 📋 Prerequisites

- Python 3.9+
- A free [Groq API key](https://console.groq.com/keys)

---

## 🚀 Setup

### 1. Clone the repository
```bash
git clone https://github.com/yashaswanii/data-analysis-agent-groq.git
cd data-analysis-agent-groq
```

### 2. Create and activate a virtual environment
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Add your Groq API key
Create a `.env` file in the project root:
```
GROQ_API_KEY=your_groq_api_key_here
```

> ⚠️ Never commit your `.env` file — it's already excluded via `.gitignore`.

---

## ▶️ Usage

### Interactive mode
Ask multiple questions in a chat-like loop:
```bash
python agent.py --file sample_data.csv --allow-dangerous-code
```

### Single question mode
```bash
python agent.py --file sample_data.csv --question "Which region has the highest average order value?" --allow-dangerous-code
```

### Use your own dataset
```bash
python agent.py --file your_data.csv --allow-dangerous-code
python agent.py --file your_data.xlsx --allow-dangerous-code
```

### Change the Groq model
```bash
python agent.py --file sample_data.csv --model llama-3.1-8b-instant --allow-dangerous-code
```

If no `--file` is provided and `sample_data.csv` doesn't exist, the script auto-generates a demo sales dataset (200 rows: date, product, region, quantity, unit price, revenue).

### Example questions to try
- "What is the total revenue by product?"
- "Which region has the highest average order value?"
- "Show me the top 5 sales days"
- "What is the monthly revenue trend?"

---

## ⚠️ Security Note

This project uses LangChain's pandas dataframe agent with `allow_dangerous_code=True`, which means the LLM-generated Python code is **executed locally** on your machine to answer questions. This is by design (it's how the agent computes answers), but it means:

- Only run this with **trusted prompts**
- Avoid using it on **sensitive/confidential data** you wouldn't want processed by code the model writes on the fly
- The `--allow-dangerous-code` flag is required explicitly so you're always aware this is happening

---

## 📂 Project Structure

```
.
├── agent.py            # Main application
├── requirements.txt    # Python dependencies
├── .env                # API key (not committed)
├── .gitignore
└── sample_data.csv     # Auto-generated demo dataset (not committed)
```

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🙌 Acknowledgements

- [Groq](https://groq.com) for ultra-fast LLM inference
- [LangChain](https://www.langchain.com/) for the agent framework

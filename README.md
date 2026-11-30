# 📊 Sales Dashboard: Python → PostgreSQL → Power BI

> End-to-end data project: an **ETL pipeline in Python** loads sales data into a **PostgreSQL star schema**, which feeds an interactive **Power BI** dashboard.

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-dashboard-F2C811?logo=powerbi&logoColor=black)
![pytest](https://img.shields.io/badge/tests-pytest-0A9EDC?logo=pytest&logoColor=white)

---

## 📌 About

This project simulates a real business intelligence workflow:

1. **Extract:** generate realistic sales data with Faker
2. **Transform:** clean and standardize the data with pandas
3. **Load:** load it into PostgreSQL using a **dimensional model (star schema)**
4. **Analyze:** build a Power BI dashboard with DAX measures connected to the database

Design decisions are documented in [`DECISOES.md`](DECISOES.md).

## 📸 Dashboard

![Dashboard page 1](assets/dashboard-pagina1.png)
![Dashboard page 2](assets/dashboard-pagina2.png)
![Dashboard page 3](assets/dashboard-pagina3.png)

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| ETL | Python 3.11+, pandas, openpyxl, Faker |
| Database | PostgreSQL 16 (Docker), SQLAlchemy, psycopg2 |
| Data modeling | Star schema (fact and dimension tables) |
| Visualization | Power BI, DAX |
| Quality | pytest, loguru (logging), python-dotenv |

## 🏗️ Project Structure

```
painel-de-vendas/
├── src/
│   ├── gerar_dados.py   # Generate sample data (extract)
│   ├── limpeza.py       # Data cleaning (transform)
│   ├── carga_db.py      # Load into PostgreSQL (load)
│   └── pipeline.py      # Runs the full ETL pipeline
├── tests/
│   └── test_limpeza.py  # Unit tests for the cleaning step
├── data/processed/      # Processed data
├── assets/              # Dashboard screenshots
├── schema.sql           # Star schema DDL
├── docker-compose.yml   # PostgreSQL container
└── requirements.txt
```

## ▶️ Running Locally

**Prerequisites:** Python 3.11+, Docker Desktop, Power BI Desktop.

```bash
git clone https://github.com/annakkarolyne/painel-de-vendas.git
cd painel-de-vendas

python -m venv venv
# Windows: venv\Scripts\activate | Linux/macOS: source venv/bin/activate
pip install -r requirements.txt

docker-compose up -d        # start PostgreSQL
python src/pipeline.py      # run the ETL pipeline
pytest                      # run the tests
```

Then open the Power BI file and connect it to `localhost:5432` (database `painel_vendas`).

## 💡 What I Learned

- Designing a star schema for analytical queries
- Building a reproducible ETL pipeline with logging and tests
- Writing DAX measures and designing dashboards for business users

## 👩‍💻 Author

**Ana Caroline Bugatto**
[LinkedIn](https://www.linkedin.com/in/ana-caroline-bugatto-580336299/) · [GitHub](https://github.com/annakkarolyne)

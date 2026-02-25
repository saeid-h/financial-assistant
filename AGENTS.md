# AGENTS.md

## Cursor Cloud specific instructions

### Service overview

Financial Assistant is a single-process Python Flask web app with an embedded SQLite database. No external services (Docker, Redis, Postgres, etc.) are required.

- **Flask dev server**: `source venv/bin/activate && python src/app.py` — serves at `http://localhost:5001`
- **Database**: SQLite file at `data/financial_assistant.db` — created by `python src/init_db.py`

### Running the app

```bash
source venv/bin/activate
python src/app.py
```

The server runs on port 5001 with debug mode enabled.

### Database setup (first time only)

After installing dependencies, if `data/financial_assistant.db` does not exist:

```bash
python src/init_db.py        # creates schema and seeds 30 default categories
python src/seed_rules.py     # seeds 56 categorization rules
```

Then run all migrations (order matters):

```bash
python src/migrate_add_account_balance.py
python src/migrate_add_reference_date.py
echo "yes" | python src/migrate_add_transfer_categories.py
python src/migrate_add_notes_tags.py
python src/migrate_add_budgets.py
python src/migrate_add_recurring_transactions.py
python src/migrate_add_goals.py
```

**Gotcha**: The `init_db.py` schema does not include the `initial_balance` column on the `accounts` table, but the model (`src/models/account.py`) expects it. After running `migrate_add_account_balance.py` (which adds `current_balance`), you must manually add `initial_balance`:

```sql
ALTER TABLE accounts ADD COLUMN initial_balance DECIMAL(12, 2) DEFAULT 0.00;
```

### Testing

```bash
source venv/bin/activate
pytest
```

See `pytest.ini` for configuration. Tests use temporary SQLite databases (no shared state).

**Known issue**: 28 of 158 tests fail due to a pre-existing schema mismatch in `tests/conftest.py` — the `init_test_database` function creates accounts tables without `initial_balance`, `current_balance`, or `reference_date` columns that the model expects. The remaining 130 tests pass. This is not a setup issue.

### Lint

No dedicated linter is configured in this project. There is no `flake8`, `ruff`, `pylint`, or `mypy` configuration.

### Key commands reference

| Task | Command |
|---|---|
| Install deps | `pip install -r requirements.txt` |
| Run app | `python src/app.py` |
| Run tests | `pytest` |
| Tests with coverage | `pytest --cov=src --cov-report=html tests/` |

### Python version

The README states Python 3.13+, but the codebase works fine with Python 3.12. No 3.13-specific features are used.

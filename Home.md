# Data Engineering Learning Wiki
*Concepts learned from building StockStream Pipeline*

---

## Table of Contents
1. [[Database Concepts](https://claude.ai/chat/ad2d5504-a3af-4fd2-9d2a-6aa50a8f3e2d#database-concepts)](#database-concepts)
2. [[SQLAlchemy ORM](https://claude.ai/chat/ad2d5504-a3af-4fd2-9d2a-6aa50a8f3e2d#sqlalchemy-orm)](#sqlalchemy-orm)
3. [[Data Type Conversions](https://claude.ai/chat/ad2d5504-a3af-4fd2-9d2a-6aa50a8f3e2d#data-type-conversions)](#data-type-conversions)
4. [[Python Patterns](https://claude.ai/chat/ad2d5504-a3af-4fd2-9d2a-6aa50a8f3e2d#python-patterns)](#python-patterns)
5. [[API Integration](https://claude.ai/chat/ad2d5504-a3af-4fd2-9d2a-6aa50a8f3e2d#api-integration)](#api-integration)
6. [[Streamlit Dashboard](https://claude.ai/chat/ad2d5504-a3af-4fd2-9d2a-6aa50a8f3e2d#streamlit-dashboard)](#streamlit-dashboard)
7. [[Project Architecture](https://claude.ai/chat/ad2d5504-a3af-4fd2-9d2a-6aa50a8f3e2d#project-architecture)](#project-architecture)

---

## Database Concepts

### Indexes
**What:** A sorted lookup table that speeds up database queries

**Why:** Prevents full table scans. Instead of checking every row, the database can jump directly to the relevant data.

**When to use:** On columns you frequently query, filter, or sort by (especially in WHERE clauses and JOIN operations)

**Example:**
```python
Index('idx_ticker_timestamp', 'ticker', 'timestamp')
```

**What this optimizes:**
```python
# FAST queries (use the index):
session.query(StockPrice).filter_by(ticker='AAPL')
session.query(StockPrice).filter_by(ticker='AAPL', timestamp=some_time)
session.query(StockPrice).order_by(StockPrice.timestamp)
```

**Analogy:** Like a book index - instead of reading every page to find "Python", you look it up in the index and jump to page 47.

**Performance Impact:**
- Without index: O(n) - checks every row
- With index: O(log n) - binary search through sorted data

---

### UniqueConstraint
**What:** A database-level rule that prevents duplicate combinations of values

**Why:** 
- Ensures data integrity at the database level
- Prevents duplicate records even if application logic fails
- More reliable than checking in Python code

**When to use:** When a combination of columns should be unique (e.g., a stock ticker at a specific timestamp should only exist once)

**Example:**
```python
UniqueConstraint('ticker', 'timestamp', name='uix_ticker_timestamp')
```

**What it prevents:**
```
✅ ALLOWED:
Row 1: AAPL, 2:00 PM, $150
Row 2: AAPL, 3:00 PM, $151  (different time)
Row 3: GOOGL, 2:00 PM, $140 (different ticker)

❌ BLOCKED:
Row 4: AAPL, 2:00 PM, $150  (DUPLICATE - database rejects it)
```

**Similar to SQL:** Like `DISTINCT` but enforced as a permanent rule, not just for queries

---

### Primary Keys vs Unique Constraints
**Primary Key:**
- Only ONE per table
- Cannot be NULL
- Automatically indexed
- Used for relationships between tables

**Unique Constraint:**
- Multiple per table allowed
- Can be NULL (unless explicitly set NOT NULL)
- Can span multiple columns (composite)
- Used for data integrity rules

---

### Foreign Keys
**What:** A column that references the primary key of another table

**Why:** Maintains relationships between tables and ensures referential integrity

**Example:**
```python
class SentimentScore(Base):
    article_id = Column(Integer, ForeignKey('news_articles.id'))
```

**What it enforces:** You can't insert a sentiment score for article_id=999 if article 999 doesn't exist in the news_articles table.

---

### Table Args
**What:** Special SQLAlchemy attribute for table-level configurations

**Purpose:** Add constraints, indexes, and other database settings beyond just column definitions

**Example:**
```python
__table_args__ = (
    UniqueConstraint('ticker', 'timestamp', name='uix_ticker_timestamp'),
    Index('idx_ticker_timestamp', 'ticker', 'timestamp'),
)
```

**Think of it as:** Column definitions describe the data structure, `__table_args__` describes the rules and optimizations

---

## SQLAlchemy ORM

### What is an ORM?
**Object-Relational Mapping:** Converts between database tables and Python objects

**Benefits:**
- Write Python instead of SQL
- Prevents SQL injection attacks
- Database-agnostic (switch from PostgreSQL to MySQL easily)
- Automatic relationship handling

### Basic ORM Pattern
```python
# Define model (Python class = database table)
class StockPrice(Base):
    __tablename__ = 'stock_prices'
    id = Column(Integer, primary_key=True)
    ticker = Column(String(10))
    close = Column(Float)

# Create record (Python object)
stock = StockPrice(ticker='AAPL', close=150.00)

# Save to database
session.add(stock)
session.commit()

# Query database
results = session.query(StockPrice).filter_by(ticker='AAPL').all()
```

### Session Management
**What:** A session is a connection to the database that tracks changes

**Pattern:**
```python
session = get_session()
try:
    # Do database operations
    session.add(record)
    session.commit()  # Save changes
except Exception as e:
    session.rollback()  # Undo changes if error
finally:
    session.close()  # Always close connection
```

**Why try/except/finally:**
- `try`: Attempt database operations
- `except`: If error occurs, rollback prevents partial/corrupted data
- `finally`: Always close session to prevent connection leaks

### Common Query Patterns
```python
# Get all records
all_stocks = session.query(StockPrice).all()

# Filter by one field
aapl = session.query(StockPrice).filter_by(ticker='AAPL').all()

# Filter with conditions
recent = session.query(StockPrice).filter(StockPrice.timestamp > some_date).all()

# Order results
sorted_data = session.query(StockPrice).order_by(StockPrice.timestamp.desc()).all()

# Limit results
last_10 = session.query(StockPrice).limit(10).all()

# Chain methods
result = session.query(StockPrice)\
    .filter_by(ticker='AAPL')\
    .order_by(StockPrice.timestamp.desc())\
    .limit(100)\
    .all()

# Check if exists
exists = session.query(StockPrice).filter_by(ticker='AAPL', timestamp=now).first()
if not exists:
    # Insert new record
```

---

## Data Type Conversions

### The Problem
Pandas and NumPy use their own data types that PostgreSQL doesn't understand:
- `numpy.float64` ≠ Python `float`
- `numpy.int64` ≠ Python `int`
- `pandas.Timestamp` ≠ Python `datetime`

**Error you'll get:**
```
psycopg2.errors.InvalidSchemaName: schema "np" does not exist
```

### The Solution
Convert to Python native types before inserting:

```python
# Pandas Timestamp → Python datetime
timestamp.to_pydatetime()

# NumPy float → Python float
float(row['Open'])
float(row['High'])

# NumPy int → Python int
int(row['Volume'])
```

### Complete Example
```python
for timestamp, row in data.iterrows():
    stock_price = StockPrice(
        ticker=ticker,
        timestamp=timestamp.to_pydatetime(),  # Convert!
        open=float(row['Open']),              # Convert!
        high=float(row['High']),              # Convert!
        low=float(row['Low']),                # Convert!
        close=float(row['Close']),            # Convert!
        volume=int(row['Volume'])             # Convert!
    )
```

### Why This Happens
- yfinance returns pandas DataFrames
- DataFrames use NumPy arrays internally
- PostgreSQL expects standard Python types
- SQLAlchemy passes the types directly, so you must convert

---

## Python Patterns

### Error Handling
**Basic Pattern:**
```python
try:
    # Code that might fail
    risky_operation()
except Exception as e:
    # Handle the error
    print(f"Error: {e}")
```

**Best Practice for Data Pipelines:**
```python
for ticker in tickers:
    try:
        # Process one ticker
        fetch_data(ticker)
        session.commit()
    except Exception as e:
        # One failure doesn't stop everything
        print(f"Failed {ticker}: {e}")
        session.rollback()
        continue  # Move to next ticker
```

**Why per-item error handling:** If AAPL fails, you still get data for GOOGL, MSFT, etc.

### Logging
**Why use logging instead of print:**
- Saves to file (review later)
- Timestamp automatically added
- Different levels (INFO, ERROR, DEBUG)
- Can be turned on/off easily

**Basic Setup:**
```python
import logging

logging.basicConfig(
    filename='logs/pipeline.log',
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s'
)

# Use it
logging.info("Pipeline started")
logging.error(f"Failed to fetch {ticker}: {error}")
```

**Levels:**
- `DEBUG`: Detailed info for debugging
- `INFO`: General informational messages
- `WARNING`: Something unusual but not critical
- `ERROR`: Something failed
- `CRITICAL`: System-breaking error

### List Comprehensions
**Instead of:**
```python
tickers = []
for symbol in data:
    tickers.append(symbol['ticker'])
```

**More Pythonic:**
```python
tickers = [symbol['ticker'] for symbol in data]
```

---

## API Integration

### Using yfinance
**Basic Pattern:**
```python
import yfinance as yf

# Create ticker object
stock = yf.Ticker('AAPL')

# Get historical data
data = stock.history(period='5d', interval='1h')

# Returns pandas DataFrame with columns:
# Open, High, Low, Close, Volume
```

**Period Options:**
- `1d`, `5d`, `1mo`, `3mo`, `6mo`, `1y`, `2y`, `5y`, `max`

**Interval Options:**
- `1m`, `2m`, `5m`, `15m`, `30m`, `1h`, `1d`, `1wk`, `1mo`

**Checking for Empty Data:**
```python
if data.empty:
    print(f"No data returned for {ticker}")
    continue
```

### Duplicate Prevention Pattern
```python
# Check if record already exists
existing = session.query(StockPrice).filter_by(
    ticker=ticker,
    timestamp=timestamp
).first()

# Only insert if new
if not existing:
    session.add(new_record)
```

**Why this matters:** Your pipeline runs every 15 minutes. Without duplicate checking, you'd insert the same data repeatedly.

---

## Streamlit Dashboard

### Basic Structure
```python
import streamlit as st

# Page configuration (must be first)
st.set_page_config(
    page_title="My Dashboard",
    page_icon="📈",
    layout="wide"
)

# Header
st.title("Dashboard Title")
st.markdown("Description text")

# Sidebar
with st.sidebar:
    st.header("Controls")
    selection = st.selectbox("Choose:", options)

# Columns layout
col1, col2, col3 = st.columns(3)
with col1:
    st.metric("Price", "$150")

# Display data
st.dataframe(df)

# Charts
st.plotly_chart(fig)
```

### Caching (Important!)
**Without caching:** Database query runs every time user clicks anything (SLOW)

**With caching:** Query runs once, results stored for 5 minutes (FAST)

```python
@st.cache_data(ttl=300)  # Cache for 300 seconds (5 minutes)
def get_stock_data(ticker):
    # Query database
    return data
```

**When cache refreshes:**
- After TTL expires (300 seconds)
- When function parameters change (`ticker` changes)
- When you click "Refresh" (if you call `st.cache_data.clear()`)

### Plotly Candlestick Charts
```python
import plotly.graph_objects as go

fig = go.Figure(data=go.Candlestick(
    x=df['timestamp'],
    open=df['open'],
    high=df['high'],
    low=df['low'],
    close=df['close']
))

fig.update_layout(
    title='Stock Price',
    yaxis_title='Price ($)',
    xaxis_title='Time'
)

st.plotly_chart(fig, use_container_width=True)
```

**Why candlestick charts:** Shows open, high, low, close in one visual - standard in finance

---

## Project Architecture

### Folder Structure
```
stockstream_pipeline/
├── src/                    # Source code
│   ├── ingestion/         # Data collection
│   ├── processing/        # Data transformation
│   ├── database/          # Database layer
│   └── dashboard/         # Visualization
├── data/                  # Raw data files
├── logs/                  # Application logs
├── run_pipeline.py        # Single run script
├── auto_pipeline.py       # Continuous automation
├── requirements.txt       # Dependencies
├── .env                   # Secrets (not committed)
├── .gitignore            # Files to exclude
└── README.md             # Documentation
```

### Separation of Concerns
**Principle:** Each file/folder has ONE responsibility

**Bad:**
```python
# everything.py - 500 lines
# Fetches data, processes it, saves to DB, creates dashboard
```

**Good:**
```
ingestion/stock_fetcher.py    # Only fetches data
database/models.py            # Only defines schema
dashboard/app.py              # Only displays data
```

**Benefits:**
- Easier to debug (know where to look)
- Easier to test (test one thing at a time)
- Reusable (import functions elsewhere)
- Team-friendly (different people work on different files)

### Environment Variables (.env)
**Never hardcode secrets:**
```python
# ❌ BAD - visible in code, pushed to GitHub
password = "my_secret_password"
```

**Use environment variables:**
```python
# ✅ GOOD - stored in .env file
import os
from dotenv import load_dotenv

load_dotenv()
password = os.getenv('DB_PASSWORD')
```

**.env file (never commit this):**
```
DB_HOST=localhost
DB_PORT=5432
DB_PASSWORD=secret123
```

**.gitignore:**
```
.env
```

**Why:** Keeps secrets out of version control and GitHub

---

## SQL Commands Reference

### Creating Tables
```sql
CREATE TABLE stock_prices (
    id SERIAL PRIMARY KEY,
    ticker VARCHAR(10) NOT NULL,
    timestamp TIMESTAMP NOT NULL,
    close FLOAT
);
```

### Altering Tables
```sql
-- Change column type
ALTER TABLE stock_prices ALTER COLUMN volume TYPE BIGINT;

-- Add column
ALTER TABLE stock_prices ADD COLUMN sector VARCHAR(50);

-- Drop column
ALTER TABLE stock_prices DROP COLUMN sector;
```

### Common Queries
```sql
-- Select all
SELECT * FROM stock_prices;

-- Filter
SELECT * FROM stock_prices WHERE ticker = 'AAPL';

-- Order
SELECT * FROM stock_prices ORDER BY timestamp DESC;

-- Limit
SELECT * FROM stock_prices LIMIT 10;

-- Count
SELECT COUNT(*) FROM stock_prices;

-- Distinct
SELECT DISTINCT ticker FROM stock_prices;
```

---

## Interview Talking Points

### Technical Decisions

**Why PostgreSQL over SQLite?**
- Concurrent writes (multiple data sources)
- ACID compliance (data integrity)
- Better for production systems
- Handles large datasets efficiently

**Why SQLAlchemy ORM?**
- Security (prevents SQL injection)
- Database-agnostic (easy to switch databases)
- Pythonic (write Python not SQL)
- Handles relationships automatically

**Why indexed on ticker + timestamp?**
- Time-series data queries are common
- Dashboard filters by ticker constantly
- Enables sub-second query performance
- Composite index optimizes both columns together

**Why separate ticker_loader module?**
- Single Responsibility Principle
- Reusable across different scripts
- Easier to test independently
- Maintains clean separation of concerns

---

## Common Errors & Solutions

### ModuleNotFoundError
**Error:** `No module named 'src'`

**Cause:** Running file from wrong directory or incorrect imports

**Solution:** Run from project root with module syntax:
```bash
python -m src.ingestion.fetch_stock
```

### NumericValueOutOfRange
**Error:** `numeric field overflow`

**Cause:** Number too large for column type

**Solution:** Use `BigInteger` for large numbers like volume:
```python
volume = Column(BigInteger)
```

### InvalidSchemaName: schema "np" does not exist
**Error:** PostgreSQL doesn't understand NumPy types

**Cause:** Trying to insert numpy.float64 or numpy.int64

**Solution:** Convert to Python native types:
```python
float(row['Open'])
int(row['Volume'])
```

### FileNotFoundError: pipeline.log
**Cause:** Logs directory doesn't exist

**Solution:** Create it automatically:
```python
os.makedirs('logs', exist_ok=True)
```

---

## Metrics to Track

### Pipeline Performance
```python
total_inserted = 0
total_errors = 0
start_time = time.time()

# ... run pipeline ...

end_time = time.time()
duration = end_time - start_time
success_rate = (total - errors) / total * 100

print(f"Duration: {duration:.2f}s")
print(f"Success Rate: {success_rate:.1f}%")
print(f"Records/second: {total_inserted/duration:.1f}")
```

### Database Metrics
```sql
-- Total records
SELECT COUNT(*) FROM stock_prices;

-- Records per ticker
SELECT ticker, COUNT(*) FROM stock_prices GROUP BY ticker;

-- Date range
SELECT MIN(timestamp), MAX(timestamp) FROM stock_prices;

-- Database size
SELECT pg_size_pretty(pg_database_size('stockstream'));
```

---

## Next Steps for Learning

### Concepts to Explore Next
1. **Technical Indicators** - RSI, MACD, Moving Averages
2. **Sentiment Analysis** - VADER, news processing
3. **Data Validation** - Pydantic, data quality checks
4. **Testing** - pytest, unit tests
5. **CI/CD** - GitHub Actions, automated deployment
6. **Containerization** - Docker for consistent environments

### Practice Projects
- Weather data pipeline (simpler)
- Twitter sentiment tracker
- Cryptocurrency price monitor
- Sports statistics aggregator

---

*Last updated: [Current Date]*
*Project: StockStream Pipeline*
# Conversational BI Assistant

An interactive Databricks notebook that turns natural-language business questions into grounded SQL, executes it against a gold star schema, and returns concise answers in Indian Rupees. It keeps recent conversation history so follow-up questions such as `top 5 of those` or `now break that down by month` stay in context.

**Data coverage:** 2024-01-01 to 2025-12-31

**Gold fact grain:** one row per order line

**Fact rows:** 75,200

**LLM:** `system.ai.gpt-oss-120b` through the Databricks Unity AI Gateway

## What it does

1. Reads the live Databricks schema for the gold tables.
2. Grounds the model with verified metric and join conventions.
3. Generates a Databricks SQL `SELECT` from a business question.
4. Executes the SQL, retries up to twice when Spark returns an error, and shows the result.
5. Sends the actual result rows back to the model for a short business answer.
6. Retains the last six exchanges for conversational follow-ups.

```text
Business question
      |
      v
Grounded system prompt + schema + conversation history
      |
      v
Unity AI Gateway: system.ai.gpt-oss-120b
      |
      v
Databricks SQL -> Spark result
      |
      v
Formatted table + concise natural-language answer
```

## Architecture

The project uses a medallion-style data flow:

```mermaid
flowchart LR
    A[Bronze<br/>Raw source data] --> B[Silver<br/>Cleaned and standardized]
    B --> C[Gold<br/>Star schema]
    C --> D[Conversational BI Assistant]
    D --> E[SQL and business answer]
```

The assistant queries these gold tables:

| Table | Role | Key columns |
|---|---|---|
| `workspace.gold.fact_orders` | Order-line facts | `order_id`, `item_seq`, `customer_key`, `product_key`, `seller_key`, date keys, `net_line_amount` |
| `workspace.gold.dim_customer` | Customer attributes | `customer_key`, city, state, tier, signup details |
| `workspace.gold.dim_product` | Product attributes | `product_key`, category, brand, and product details |
| `workspace.gold.dim_seller` | Seller attributes | `seller_key`, seller name, tier, and onboarding details |
| `workspace.gold.dim_date` | Calendar attributes | `date_key`, date, year, quarter, and month |

The fact table is one row per order line, identified by `order_id + item_seq`. Use `COUNT(DISTINCT order_id)` for order counts and `SUM(net_line_amount)` for revenue.

## How it works

The main notebook is divided into three runnable parts:

1. **Setup and grounding**

   Builds live table/column context and defines revenue, AOV, late-delivery, join, freshness, and sentinel-value rules.

2. **LLM client and `ask()`**

   Calls the Unity AI Gateway, extracts the generated SQL, executes it with Spark, retries SQL errors, formats the result, and asks the model for a business answer.

3. **Chat loop**

   Accepts interactive questions and follow-ups until `exit` or `quit` is entered.

### Grounding conventions

| Convention | Rule |
|---|---|
| Fact grain | `fact_orders` has 75,200 order-line rows; never use `COUNT(*)` for order counts |
| Order count | `COUNT(DISTINCT f.order_id)` |
| Revenue | `SUM(f.net_line_amount)` |
| Average order value | `SUM(f.net_line_amount) / COUNT(DISTINCT f.order_id)` |
| Fact joins | Join on surrogate keys to customer, product, seller, and date dimensions |
| Sentinel values | Exclude `n/a` from category and payment-method breakdowns |
| Late delivery | `delivered_date_key > promised_date_key`; exclude null or zero delivered dates |
| Date freshness | The latest date is the anchor for `last quarter`, `this year`, and `latest` |

All generated statements are restricted to read-only SQL: the assistant must return one valid Databricks `SELECT` or `WITH ... SELECT`.

## Quick start

### Prerequisites

- Access to a Databricks workspace with the Unity AI Gateway
- Permission to access `workspace.gold` tables
- Databricks Runtime or a notebook environment with:
  - `pyspark`
  - `requests`
  - `databricks-sdk`
- The `system.ai.gpt-oss-120b` model service available to your workspace

### Run

1. Import or open `Conversational BI Assistant.ipynb` in Databricks.
2. Run **Setup and grounding**.
3. Run **LLM client and `ask()`**.
4. Run **Chat loop**.
5. Ask a question, for example:

```text
What was our total revenue last quarter?
Which product categories generated the most revenue?
Now show the top five categories by month.
```

To keep the chat loop and call the assistant directly:

```python
sql, result_df, answer = ask(
    "What was our average order value in 2025?",
    show=True,
    verbose=True,
)
```

| Option | Default | Purpose |
|---|---:|---|
| `show` | `True` | Displays SQL results and the natural-language answer |
| `verbose` | `False` | Displays generated SQL and retry details |

To use another chat-completions model service, update:

```python
MODEL = "system.ai.gpt-oss-120b"
```

## Example questions

The companion notebook `20 BI Questions.ipynb` contains 20 business questions across five areas:

- Sales and revenue
- Customers
- Sellers
- Operations and payments
- Pricing and promotion

Useful starter prompts include:

```text
What was our total revenue last quarter, and how did it compare year over year?
What is the month-over-month revenue trend for 2025?
Which product categories generate the most revenue?
What percentage of revenue comes from repeat customers?
What percentage of orders are delivered after the promised date?
Which 20 customers have the highest lifetime value?
Does charging a shipping fee change average order value?
How is payment-method mix shifting?
```

## Verified results

The notebook's grounding and 20-question set were validated against this gold dataset:

| Benchmark | Ground truth |
|---|---:|
| 2025 total revenue | ₹107,311,509.55 |
| 2025 unique orders | 53,364 |
| Verified assistant benchmark | 3/3 |

Representative findings supported by the data include:

- Repeat customers contributed approximately 93.1% of revenue.
- Free-shipping orders had an average order value of approximately ₹1,317.
- Shipping-fee orders had an average order value of approximately ₹2,584.

## Project structure

```text
.
├── Conversational BI Assistant.ipynb  # Setup, grounded ask() engine, and chat loop
├── 20 BI Questions.ipynb              # 20-question BI validation and exploration set
└── README.md
```

## Security and authentication

- The notebook uses Databricks unified authentication through `WorkspaceClient`.
- It does not require a personal access token.
- API credentials are resolved from the active Databricks session configuration.
- Keep workspace credentials and notebook secrets out of source control.

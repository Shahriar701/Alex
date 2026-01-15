# Understanding the Alex Database Schema - Beginner's Guide

## 🎯 Overview: What is a Database Schema?

Think of a database schema like a **filing cabinet** with different drawers (tables). Each drawer holds a specific type of information, and the drawers are connected to each other so you can find related information quickly.

Alex has **5 main tables** (drawers):
1. **`users`** - Information about each person using Alex
2. **`instruments`** - Reference data about stocks/ETFs (shared by all users)
3. **`accounts`** - Each user's investment accounts (401k, IRA, etc.)
4. **`positions`** - What stocks/ETFs are in each account
5. **`jobs`** - Tracks AI agent work (analysis, reports, etc.)

---

## 📊 The Five Tables Explained

### 1. `users` Table - Who Uses Alex

**Purpose**: Stores information about each person using the platform.

**Key Fields**:
- `clerk_user_id` - Unique ID from Clerk (authentication system) - **This is the PRIMARY KEY**
- `display_name` - User's name
- `years_until_retirement` - When they plan to retire
- `target_retirement_income` - How much they want per year in retirement
- `asset_class_targets` - Their ideal mix (e.g., 70% stocks, 30% bonds)
- `region_targets` - Their ideal geographic mix (e.g., 50% US, 50% international)

**Example Row**:
```
clerk_user_id: "user_abc123"
display_name: "John Doe"
years_until_retirement: 25
target_retirement_income: 100000.00
asset_class_targets: {"equity": 70, "fixed_income": 30}
```

**Why it's separate**: Each user has their own retirement goals and preferences.

---

### 2. `instruments` Table - The Stock/ETF Catalog

**Purpose**: Reference data about financial instruments (stocks, ETFs, bonds). **This is SHARED by all users** - like a library catalog.

**Key Fields**:
- `symbol` - Ticker symbol (e.g., "SPY", "AAPL") - **This is the PRIMARY KEY**
- `name` - Full name (e.g., "SPDR S&P 500 ETF Trust")
- `instrument_type` - Type (e.g., "etf", "stock", "bond")
- `current_price` - Current market price
- `allocation_regions` - Geographic breakdown (e.g., 60% North America, 20% Europe)
- `allocation_sectors` - Industry breakdown (e.g., 30% Technology, 20% Healthcare)
- `allocation_asset_class` - Asset type breakdown (e.g., 80% Equity, 20% Bonds)

**Example Row**:
```
symbol: "SPY"
name: "SPDR S&P 500 ETF Trust"
instrument_type: "etf"
current_price: 450.25
allocation_regions: {"north_america": 100}
allocation_sectors: {"technology": 25, "healthcare": 15, ...}
```

**Why it's separate**: This is **reference data** - everyone uses the same information about SPY. If SPY's price changes, we update it once, and all users see the new price.

---

### 3. `accounts` Table - User's Investment Accounts

**Purpose**: Each user can have multiple investment accounts (401k, Roth IRA, taxable account, etc.).

**Key Fields**:
- `id` - Unique ID for this account (UUID) - **This is the PRIMARY KEY**
- `clerk_user_id` - **FOREIGN KEY** → Links to `users` table
- `account_name` - Name like "My 401k" or "Roth IRA"
- `account_purpose` - Why this account exists
- `cash_balance` - Uninvested cash in the account
- `cash_interest` - Interest rate on cash (e.g., 0.045 = 4.5%)

**Example Row**:
```
id: "550e8400-e29b-41d4-a716-446655440000"
clerk_user_id: "user_abc123"  ← Links to users table
account_name: "My 401k"
cash_balance: 5000.00
```

**Why it's separate**: One user can have multiple accounts. This keeps them organized.

---

### 4. `positions` Table - What's Actually in Each Account

**Purpose**: Tracks what stocks/ETFs you own in each account, and how many shares.

**Key Fields**:
- `id` - Unique ID for this position - **This is the PRIMARY KEY**
- `account_id` - **FOREIGN KEY** → Links to `accounts` table
- `symbol` - **FOREIGN KEY** → Links to `instruments` table
- `quantity` - Number of shares (supports fractional shares like 0.5)
- `as_of_date` - When this position was recorded

**Example Row**:
```
id: "660e8400-e29b-41d4-a716-446655440001"
account_id: "550e8400-e29b-41d4-a716-446655440000"  ← Links to accounts
symbol: "SPY"  ← Links to instruments
quantity: 10.5
as_of_date: "2024-01-15"
```

**Why it's separate**: One account can have many positions (SPY, AAPL, BND, etc.). This keeps each position as a separate row.

---

### 5. `jobs` Table - AI Agent Work Queue

**Purpose**: Tracks analysis jobs that the AI agents are working on (portfolio analysis, retirement projections, etc.).

**Key Fields**:
- `id` - Unique job ID - **This is the PRIMARY KEY**
- `clerk_user_id` - **FOREIGN KEY** → Links to `users` table
- `job_type` - What kind of analysis (e.g., "portfolio_analysis", "retirement_projection")
- `status` - Current state ("pending", "running", "completed", "failed")
- `request_payload` - Input parameters for the job
- `report_payload` - Results from Reporter agent
- `charts_payload` - Results from Charter agent
- `retirement_payload` - Results from Retirement agent
- `summary_payload` - Final summary from Planner agent

**Example Row**:
```
id: "770e8400-e29b-41d4-a716-446655440002"
clerk_user_id: "user_abc123"  ← Links to users table
job_type: "portfolio_analysis"
status: "completed"
report_payload: {"analysis": "Your portfolio is well-diversified..."}
```

**Why it's separate**: Jobs are independent operations that can take time. This tracks their progress.

---

## 🔗 Foreign Keys (FK) - The Connections

### What is a Foreign Key?

A **Foreign Key** is like a **reference** or **pointer** from one table to another. It creates a relationship between tables.

**Real-world analogy**: 
- In a library, a book checkout card has a "book_id" that points to the book catalog
- The checkout card doesn't store the book's title, author, etc. - it just references the book
- If the book's information changes, you only update it in one place

### Foreign Keys in Alex's Schema

#### 1. `accounts.clerk_user_id` → `users.clerk_user_id`
```
accounts table:
  id: "550e8400..."
  clerk_user_id: "user_abc123"  ← Points to users table
  
users table:
  clerk_user_id: "user_abc123"  ← The target
  display_name: "John Doe"
```

**What this means**: Every account belongs to a specific user. You can't create an account without a valid user.

**What happens if user is deleted**: `ON DELETE CASCADE` means if you delete a user, all their accounts are automatically deleted too (keeps data clean).

#### 2. `positions.account_id` → `accounts.id`
```
positions table:
  id: "660e8400..."
  account_id: "550e8400..."  ← Points to accounts table
  symbol: "SPY"
  
accounts table:
  id: "550e8400..."  ← The target
  clerk_user_id: "user_abc123"
  account_name: "My 401k"
```

**What this means**: Every position belongs to a specific account. You can't have a position floating without an account.

**What happens if account is deleted**: `ON DELETE CASCADE` means if you delete an account, all its positions are deleted too.

#### 3. `positions.symbol` → `instruments.symbol`
```
positions table:
  id: "660e8400..."
  account_id: "550e8400..."
  symbol: "SPY"  ← Points to instruments table
  
instruments table:
  symbol: "SPY"  ← The target
  name: "SPDR S&P 500 ETF Trust"
  current_price: 450.25
```

**What this means**: Every position references a valid instrument. You can't own "XYZ123" if it doesn't exist in the instruments table.

**Note**: This one doesn't have `ON DELETE CASCADE` because instruments are shared reference data - we don't want to delete all positions if we remove an instrument from the catalog.

#### 4. `jobs.clerk_user_id` → `users.clerk_user_id`
```
jobs table:
  id: "770e8400..."
  clerk_user_id: "user_abc123"  ← Points to users table
  job_type: "portfolio_analysis"
  
users table:
  clerk_user_id: "user_abc123"  ← The target
  display_name: "John Doe"
```

**What this means**: Every job belongs to a specific user. You can't have a job without knowing who requested it.

**What happens if user is deleted**: `ON DELETE CASCADE` means if you delete a user, all their jobs are deleted too.

---

## 🔍 Joins - Connecting the Dots

### What is a JOIN?

A **JOIN** is how you combine data from multiple tables to get complete information.

**Real-world analogy**: 
- You have a list of book checkouts (positions table)
- Each checkout has a "book_id" (symbol)
- To see the book's title, you need to "join" with the book catalog (instruments table)

### Common JOIN Examples in Alex

#### Example 1: Get All Positions with Instrument Details

**Question**: "Show me all positions in account X, including the instrument names and prices"

**SQL**:
```sql
SELECT 
    p.quantity,
    p.symbol,
    i.name AS instrument_name,
    i.current_price,
    (p.quantity * i.current_price) AS position_value
FROM positions p
JOIN instruments i ON p.symbol = i.symbol
WHERE p.account_id = '550e8400-e29b-41d4-a716-446655440000';
```

**What happens**:
1. Start with `positions` table (aliased as `p`)
2. JOIN with `instruments` table (aliased as `i`)
3. Match where `p.symbol = i.symbol`
4. Filter to one specific account

**Result**:
```
quantity | symbol | instrument_name              | current_price | position_value
---------|--------|------------------------------|---------------|---------------
10.5     | SPY    | SPDR S&P 500 ETF Trust       | 450.25        | 4727.63
5.0      | BND    | Vanguard Total Bond Market   | 75.50         | 377.50
```

#### Example 2: Get User's Complete Portfolio

**Question**: "Show me all positions for user X, with account names and instrument details"

**SQL**:
```sql
SELECT 
    u.display_name,
    a.account_name,
    p.symbol,
    i.name AS instrument_name,
    p.quantity,
    i.current_price,
    (p.quantity * i.current_price) AS position_value
FROM users u
JOIN accounts a ON u.clerk_user_id = a.clerk_user_id
JOIN positions p ON a.id = p.account_id
JOIN instruments i ON p.symbol = i.symbol
WHERE u.clerk_user_id = 'user_abc123';
```

**What happens**:
1. Start with `users` table
2. JOIN `accounts` (find all accounts for this user)
3. JOIN `positions` (find all positions in those accounts)
4. JOIN `instruments` (get instrument details)

**Result**:
```
display_name | account_name | symbol | instrument_name        | quantity | price  | value
-------------|--------------|--------|------------------------|----------|--------|-------
John Doe     | My 401k      | SPY    | SPDR S&P 500 ETF Trust | 10.5     | 450.25 | 4727.63
John Doe     | My 401k      | BND    | Vanguard Total Bond    | 5.0      | 75.50  | 377.50
John Doe     | Roth IRA      | AAPL   | Apple Inc.             | 20.0     | 175.00 | 3500.00
```

#### Example 3: Get All Jobs for a User with Status

**Question**: "Show me all analysis jobs for user X and their current status"

**SQL**:
```sql
SELECT 
    j.id,
    j.job_type,
    j.status,
    j.created_at,
    j.completed_at,
    u.display_name
FROM jobs j
JOIN users u ON j.clerk_user_id = u.clerk_user_id
WHERE u.clerk_user_id = 'user_abc123'
ORDER BY j.created_at DESC;
```

---

## ⚡ Triggers - Automatic Updates

### What is a Trigger?

A **Trigger** is like an **automatic rule** that runs whenever something happens in the database.

**Real-world analogy**: 
- Like a motion sensor light that turns on automatically when you walk in
- Or a thermostat that adjusts the temperature automatically

### Triggers in Alex's Schema

#### The `update_updated_at_column()` Trigger

**Purpose**: Automatically update the `updated_at` timestamp whenever a row is modified.

**How it works**:
1. A function is created that sets `updated_at = NOW()` before any update
2. This function is attached as a trigger to multiple tables
3. Every time you UPDATE a row, the trigger fires automatically

**Example**:
```sql
-- Without trigger, you'd have to remember to do this:
UPDATE accounts 
SET account_name = 'Updated 401k', 
    updated_at = NOW()  -- Easy to forget!
WHERE id = '550e8400...';

-- With trigger, you just do:
UPDATE accounts 
SET account_name = 'Updated 401k'  -- updated_at is set automatically!
WHERE id = '550e8400...';
```

**Which tables have this trigger**:
- `users`
- `instruments`
- `accounts`
- `positions`
- `jobs`

**Why it's useful**: You always know when data was last modified, without having to remember to update the timestamp manually.

---

## 🏗️ Data Separation: User-Specific vs Shared

### User-Specific Data (Each User Has Their Own)

These tables store data that belongs to individual users:

1. **`users`** - Each user's personal information and preferences
2. **`accounts`** - Each user's investment accounts
3. **`positions`** - Each user's holdings in their accounts
4. **`jobs`** - Each user's analysis jobs

**Key Point**: These are connected via `clerk_user_id` or `account_id`, so users can only see their own data.

### Shared Reference Data (Everyone Uses the Same)

1. **`instruments`** - The catalog of all available stocks/ETFs

**Key Point**: This is like a library catalog - everyone uses the same information about SPY. If SPY's price changes, we update it once, and all users see the new price.

**Why this matters**:
- **Efficiency**: Store SPY's information once, not once per user
- **Consistency**: Everyone sees the same price and allocation data
- **Maintenance**: Update prices in one place, not thousands

---

## 📋 Summary: The Big Picture

### How Data Flows

```
1. User logs in (Clerk provides clerk_user_id)
   ↓
2. User creates accounts (stored in accounts table, linked to user)
   ↓
3. User adds positions (stored in positions table, linked to account AND instrument)
   ↓
4. User requests analysis (creates job in jobs table)
   ↓
5. AI agents read positions, join with instruments to get prices, calculate portfolio value
   ↓
6. Results stored back in jobs table
```

### Key Concepts Recap

1. **Primary Key**: Unique identifier for each row (like a Social Security Number)
2. **Foreign Key**: A reference to another table (like a pointer)
3. **JOIN**: Combining data from multiple tables to get complete information
4. **Trigger**: Automatic action that happens when data changes
5. **CASCADE**: When parent is deleted, children are automatically deleted

### Why This Design?

- **Data Integrity**: Foreign keys ensure you can't create invalid relationships
- **Efficiency**: Shared reference data (instruments) stored once
- **Scalability**: Can handle millions of users, each with their own data
- **Maintainability**: Update prices once, everyone sees the change
- **Security**: Users can only access their own data (via clerk_user_id filtering)

---

## 🎓 Practice Questions

1. **If you delete a user, what happens to their accounts?**
   - Answer: They're automatically deleted (CASCADE)

2. **If you delete an instrument, what happens to positions that reference it?**
   - Answer: Nothing automatically (no CASCADE), but you'd get an error if you tried to create new positions with that symbol

3. **How would you find the total value of all positions in a user's portfolio?**
   - Answer: JOIN positions with instruments, multiply quantity × price, sum it up

4. **Why is the instruments table separate from positions?**
   - Answer: Instruments are shared reference data - everyone uses the same SPY information. If we stored it with positions, we'd duplicate data and have inconsistency issues.

---

I hope this helps! The key is understanding that tables are like drawers in a filing cabinet, and foreign keys are the connections between them. Joins let you pull information from multiple drawers at once to get the complete picture.

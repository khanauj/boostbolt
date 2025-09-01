# Supabase Integration Setup Guide

## Quick Setup Steps

### 1. Create Supabase Table
Go to your Supabase SQL Editor and run:

```sql
CREATE TABLE IF NOT EXISTS transactions (
    id SERIAL PRIMARY KEY,
    transaction_id VARCHAR(50),
    customer_id VARCHAR(50),
    product VARCHAR(255),
    quantity INTEGER,
    price DECIMAL(10,2),
    total_amount DECIMAL(10,2),
    date DATE,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Create indexes for better performance
CREATE INDEX IF NOT EXISTS idx_transactions_customer_id ON transactions(customer_id);
CREATE INDEX IF NOT EXISTS idx_transactions_product ON transactions(product);
CREATE INDEX IF NOT EXISTS idx_transactions_date ON transactions(date);
```

### 2. Get Your Supabase Keys
1. Go to your Supabase dashboard: https://kozvzdypsqlakpigeozw.supabase.co
2. Navigate to Settings > API
3. Copy your `anon` `public` key

### 3. Set Environment Variable
Create a `.env` file in the backend directory:

```bash
SUPABASE_ANON_KEY=your_actual_anon_key_here
```

### 4. Install Dependencies
```bash
pip install supabase python-dotenv
```

### 5. Migrate Your Data
```bash
cd backend
python migrate_to_supabase.py
```

## API Endpoints Added

- `GET /api/supabase/status` - Check connection status
- `POST /api/supabase/migrate` - Migrate CSV to Supabase  
- `POST /api/supabase/add-transaction` - Add new transaction
- `GET /api/supabase/customer/<id>` - Get customer transactions

## Features
- **Automatic Fallback**: If Supabase is unavailable, system falls back to CSV
- **Batch Upload**: Handles large datasets efficiently
- **Real-time Data**: Dashboard now works with live database
- **Scalable**: Ready for production with proper indexing

<img width="579" height="511" alt="ERD Banking Transaction" src="https://github.com/user-attachments/assets/934b511a-d580-4f91-80cb-badb3b385e19" />

# Thought process
* I assume that each user can only have one account in a given currency (i.e user John Doe can only have **exactly** one account in USD currency, but might have another account in JPY currency).
* Each table has its own `created_at, created_by, updated_at`, and `updated_by` for audit trail/traceability.
* Currency is its own table for scalability. It'll be easier to work with if in the future a new currency get added (or deleted!). 
* Conversely, `account` `status` and `transaction` `type, status` are enums because I think it'll be very unlikely for a new one to get added.
* `account` `opened_at_branch` should be a Foreign Key pointing to the bank master branch table, _but_ it's a plain string for simplicity sake and because branch is outside the scope. Same thing for `closed_at_branch`.
* I choose SQLite because it's simple, lightweight, and can be embedded. In real production environment, I'd use more 'advanced' DB.
* SQLite decimal 

# DDL
CREATE TABLE user (
    user_id TEXT PRIMARY KEY,
    full_name TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    phone_number TEXT,
    created_at TEXT NOT NULL,
    created_by TEXT NOT NULL,
    updated_at TEXT,
    updated_by TEXT
);

CREATE TABLE currency (
    currency_id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    created_at TEXT NOT NULL,
    created_by TEXT NOT NULL,
    updated_at TEXT,
    updated_by TEXT
);

CREATE TABLE account (
    account_id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL REFERENCES user(user_id),
    currency_id TEXT NOT NULL REFERENCES currency(currency_id),
    iban TEXT UNIQUE NOT NULL,
    balance TEXT NOT NULL,
    status TEXT NOT NULL CHECK (status IN ('ACTIVE', 'CLOSED', 'SUSPENDED')),
    created_at TEXT NOT NULL,
    created_by TEXT NOT NULL,
    updated_at TEXT,
    updated_by TEXT
);

CREATE TABLE transaction (
    transaction_id TEXT PRIMARY KEY,
    currency_id TEXT NOT NULL REFERENCES currency(currency_id),
    account_id TEXT NOT NULL REFERENCES account(account_id),
    date TEXT UNIQUE NOT NULL,
    type TEXT NOT NULL CHECK (type IN ('INCOMING', 'OUTGOING')),
    amount TEXT NOT NULL,
    status TEXT NOT NULL CHECK (status IN ('PENDING', 'FINISHED', 'CANCELED')),
    description TEXT,
    created_at TEXT NOT NULL,
    created_by TEXT NOT NULL,
    updated_at TEXT,
    updated_by TEXT
);

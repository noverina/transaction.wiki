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

CREATE TABLE txn (
    transaction_id TEXT PRIMARY KEY,
    currency_id TEXT NOT NULL REFERENCES currency(currency_id),
    account_id TEXT NOT NULL REFERENCES account(account_id),
    date TEXT NOT NULL,
    type TEXT NOT NULL CHECK (type IN ('INCOMING', 'OUTGOING')),
    amount TEXT NOT NULL,
    description TEXT,
    created_at TEXT NOT NULL,
    created_by TEXT NOT NULL,
    updated_at TEXT,
    updated_by TEXT
);

# DML for dummy data
INSERT INTO user (
  user_id, full_name, email, phone_number, created_at, created_by, updated_at, updated_by
) VALUES
  ('1f07d7c3-7a54-64c0-abf0-649f93e28d3d', 'Adi Gunawan', 'adi.gunawan@example.co.id', '6281398765432', '2025-08-05T14:30:00Z', 'SYSTEM', NULL, NULL),
  ('1f07d7c3-b795-6730-9d93-76a116fab594', 'Bob Wijaya', 'bob.wijaya@example.co.id', '6281398765432', '2025-08-05T14:30:00Z', 'SYSTEM', NULL, NULL),
  ('1f07d7c3-f673-6330-a87c-42647979fd12', 'Citra Dewi', 'citra.dewi@example.id', NULL, '2025-07-25T08:00:00Z', 'SYSTEM', NULL, NULL);

INSERT INTO currency (
  currency_id,
  name,
  created_at,
  created_by,
  updated_at,
  updated_by
) VALUES
  ('EUR', 'Euro', '2025-08-19T09:30:00Z', 'SYSTEM', NULL, NULL),
  ('GBP', 'Pound Sterling', '2025-08-18T12:15:00Z', 'SYSTEM', NULL, NULL),
  ('NOK', 'Norwegian Krone', '2025-08-18T12:15:00Z', 'SYSTEM', NULL, NULL),
  ('AED', 'UAE Dirham', '2025-08-18T12:15:00Z', 'SYSTEM', NULL, NULL);

INSERT INTO account (
  account_id, user_id, currency_id, iban, balance, status, created_at, created_by, updated_at, updated_by
) VALUES
  ('1f07d86e-66d2-6e50-91c9-d227190b082c', '1f07d7c3-7a54-64c0-abf0-649f93e28d3d', 'GBP', 'GB29NWBK60161331926819', 'GBP 150', 'ACTIVE', '2025-08-10T09:15:00Z', 'SYSTEM', NULL, NULL),
  ('1f07d882-3ea7-6e80-907b-4413c9bfcadf', '1f07d7c3-7a54-64c0-abf0-649f93e28d3d', 'EUR', 'FR7630004028379876543210943', 'EUR 300', 'ACTIVE', '2025-08-10T09:15:00Z', 'SYSTEM', NULL, NULL),
  ('1f07d882-deba-6e90-b44f-f0cf3f45c95e', '1f07d7c3-7a54-64c0-abf0-649f93e28d3d', 'NOK', 'NO9386011117947', 'NOK 0', 'CLOSED', '2025-08-10T09:15:00Z', 'SYSTEM', NULL, NULL),
  ('1f07d883-5523-6690-aa1e-5b36ce9c982d', '1f07d7c3-b795-6730-9d93-76a116fab594', 'EUR', 'IT60X0542811101000000123456', 'EUR 500', 'ACTIVE', '2025-08-10T09:15:00Z', 'SYSTEM', NULL, NULL),
  ('1f07d883-b1e4-6870-9ca1-d65369a0bd90', '1f07d7c3-b795-6730-9d93-76a116fab594', 'AED', 'AE070331234567890123456', 'AED 250', 'SUSPENDED', '2025-08-10T09:15:00Z', 'SYSTEM', NULL, NULL),
  ('1f07d883-ec8b-62d0-bf94-9130b8619646', '1f07d7c3-f673-6330-a87c-42647979fd12', 'EUR', 'IT12L1234512345123456789012', 'EUR 300', 'ACTIVE', '2025-08-10T09:15:00Z', 'SYSTEM', NULL, NULL),
  ('1f07d884-2ac2-6e90-afcb-499a9bee0ea4', '1f07d7c3-f673-6330-a87c-42647979fd12', 'GBP', 'GB92BARC20005275849855', 'GBP 350', 'ACTIVE', '2025-08-10T09:15:00Z', 'SYSTEM', NULL, NULL);



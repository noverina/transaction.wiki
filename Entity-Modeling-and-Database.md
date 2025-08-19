<img width="579" height="511" alt="ERD Banking Transaction" src="https://github.com/user-attachments/assets/28e22abf-843d-4efa-9b8b-545c04909075" />

My thought process when designing this database:
* I assume that each user can only have one account in a given currency (i.e user John Doe can only have **exactly** one account in USD currency, but might have another account in JPY currency).
* Each table has its own `created_at, created_by, updated_at`, and `updated_by` for audit trail/traceability.
* Currency is its own table for scalability. It'll be easier to work with if in the future a new currency get added (or deleted!). 
* Conversely, `account` `status` and `transaction` `type, status` are enums because I think it'll be very unlikely for a new one to get added.
* `account` `opened_at_branch` should be a Foreign Key pointing to the bank master branch table, _but_ it's a plain string for simplicity sake and because branch is outside the scope. Same thing for `closed_at_branch`.
* I choose SQLite because it's simple, lightweight, and can be embedded. In real production environment, I'd use more 'advanced' DB.


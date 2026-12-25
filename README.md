# Little Lemon Database Capstone

A MySQL 8.0 project starter for the Meta Database Engineer Capstone peer-reviewed assessment.

## Included
- `sql/01_create_database_and_tables.sql` — database, relational tables, keys and constraints
- `sql/02_sample_data.sql` — sample customers, employees, menu items, bookings and orders
- `sql/03_stored_procedures.sql` — the five procedures named in the Coursera grading criteria
- `sql/04_test_procedures.sql` — example calls to test the procedures
- `docs/ER_DIAGRAM.md` — Mermaid ER diagram (can be rendered by GitHub)
- `python/db_config.example.py` — safe configuration template
- `python/little_lemon_client.py` — Python client examples using `mysql-connector-python`

## Requirements
- MySQL Server 8.0+
- Python 3.10+
- `mysql-connector-python`

Install the Python dependency:
```bash
python3 -m pip install mysql-connector-python
```

## Run the SQL scripts
Open MySQL Workbench and run these scripts in order:
1. `sql/01_create_database_and_tables.sql`
2. `sql/02_sample_data.sql`
3. `sql/03_stored_procedures.sql`
4. `sql/04_test_procedures.sql` (optional; review the sample calls first)

Alternatively, run each file from a terminal:
```bash
mysql -u root -p < sql/01_create_database_and_tables.sql
mysql -u root -p < sql/02_sample_data.sql
mysql -u root -p < sql/03_stored_procedures.sql
```

## Configure Python
Copy `python/db_config.example.py` to `python/db_config.py` and update the host, username and password for your own MySQL server. `db_config.py` is intentionally not included in the ZIP because it contains local credentials.

Run:
```bash
cd python
python3 little_lemon_client.py
```

The client provides examples for reading the maximum quantity and calling the booking procedures.

## Stored procedure interfaces
The project defines these procedures:
- `GetMaxQuantity()` — returns the largest quantity in `Orders`.
- `ManageBooking(IN p_booking_date, IN p_table_number)` — checks whether a table is already booked on a date and returns a clear status.
- `UpdateBooking(IN p_booking_id, IN p_booking_date, IN p_table_number)` — updates a booking.
- `AddBooking(IN p_customer_id, IN p_booking_date, IN p_table_number, IN p_employee_id)` — inserts a booking after checking table availability.
- `CancelBooking(IN p_booking_id)` — removes a booking.

These interfaces are an implementation for the grading criteria shown in the provided screenshot. If your Coursera instructions specify different parameter names or signatures, follow those exact instructions.

## Tableau
Connect Tableau Desktop to the MySQL database `LittleLemonDB` using the MySQL connector. Select the `Customers`, `Bookings`, `Orders`, `Menu`, and `OrderDeliveryStatus` tables. Use the relationships shown in the ER diagram. Tableau may require its own MySQL driver.

## Important submission note
This ZIP contains the project files, not a published GitHub repository. Create a GitHub repository and upload the extracted folder. Before submitting, run the SQL scripts on your own MySQL server and verify the procedure calls. Do not upload your database password.

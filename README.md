# 🧪 ETL Lab Experiment — SQL Server → PostgreSQL

## 🎯 Objective

This lab experiment provides practical experience in performing **ETL (Extract, Transform, Load)** using **SQL Server** and **PostgreSQL**.
It guides participants through:

* Installing required tools
* Configuring databases
* Creating roles and users
* Writing ETL scripts in Python
* Validating data transfer between SQL Server and PostgreSQL

---

## ✅ Outcomes

By completing this lab, you will be able to:

1. Install and configure **SQL Server Express**, **SSMS**, **PostgreSQL**, and **pgAdmin**.
2. Restore and work with the **AdventureWorks** sample database.
3. Create and manage **roles and users** with correct privileges in SQL Server and PostgreSQL.
4. Use **Python** (with libraries such as `pandas`, `psycopg2`, `sqlalchemy`, `pyodbc`) for ETL tasks.
5. Extract data from SQL Server, transform it using Python, and load it into PostgreSQL.
6. Validate and query loaded tables in pgAdmin to confirm successful ETL execution.

---

## 🧰 Materials Required

1. **SQL Server Express** + **SQL Server Management Studio (SSMS)**
2. **AdventureWorks Sample Database** (`.bak` file)
3. **PostgreSQL** + **pgAdmin** *(optional but recommended)*
4. **Python 3.9+** with libraries:

   ```bash
   pip install psycopg2-binary pandas sqlalchemy pyodbc
   ```
5. **ODBC Driver 17 for SQL Server**

---

## ⚙️ Lab Procedure

### **Stage 1: Install Required Software**

1. Install **SQL Server Express** using default settings.
2. Install **SSMS** to manage SQL Server.
3. Install **PostgreSQL** and optionally **pgAdmin**.
4. Install required Python libraries:

   ```bash
   pip install psycopg2-binary pandas sqlalchemy pyodbc
   ```

---

### **Stage 2: Set Up SQL Server (SSMS)**

1. Connect to the SQL Server instance (e.g., `.\SQLEXPRESS`).
2. Restore the **AdventureWorks** database from the `.bak` file.
3. Create a login and user for ETL using the following script:

   ```sql
   USE master;
   CREATE LOGIN etl WITH PASSWORD = 'demopass', DEFAULT_DATABASE = AdventureWorksDW2022;

   USE AdventureWorksDW2022;
   CREATE USER etl FOR LOGIN etl;
   GRANT CONNECT TO etl;
   ```

---

### **Stage 3: Set Up PostgreSQL (pgAdmin)**

1. Create a new database named **adventureworks**.
2. Create an ETL role with the following privileges:

   ```sql
   CREATE ROLE etl WITH LOGIN PASSWORD 'demopass';

   GRANT ALL PRIVILEGES ON DATABASE adventureworks TO etl;
   GRANT USAGE, CREATE ON SCHEMA public TO etl;
   GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO etl;
   GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO etl;

   ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL PRIVILEGES ON TABLES TO etl;
   ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL PRIVILEGES ON SEQUENCES TO etl;
   ```

---

### **Stage 4: Configure and Run the Python ETL Script**

```

#### 🔧 Instructions

1. Replace `DESKTOP-XXXX\SQLEXPRESS` in the SQL Server connection string with your actual server name.
2. Run the script:

   ```bash
   python etl_script.py
   ```
3. Watch the console for extraction, transformation, and loading logs.

---

### **Stage 5: Validate Data in PostgreSQL**

1. Open **pgAdmin** → **Databases** → `adventureworks` → **Schemas** → `public` → **Tables**
2. Verify that the following tables have been loaded successfully:

   * `stg_dimproduct`
   * `stg_dimproductcategory`
   * `stg_dimproductsubcategory`
   * `stg_dimsalesterritory`
   * `stg_factinternetsales`
3. Right-click a table → **View/Edit Data** → confirm that records have been successfully transferred.

---

## 📄 Notes

* Ensure both SQL Server and PostgreSQL services are **running** before executing the ETL script.
* Use the same username/password (`etl` / `demopass`) for simplicity during testing.
* For production environments, always enforce **stronger passwords** and **least-privilege roles**.
* The sample ETL script can be modified to transfer multiple tables or automate the entire process.

---

## 🧠 Summary

This lab demonstrates a complete **ETL workflow** using open-source and Microsoft tools.
You gain hands-on experience connecting two different RDBMS systems, managing permissions, scripting data transfers, and validating results — key skills for any **data engineer** or **database developer**.


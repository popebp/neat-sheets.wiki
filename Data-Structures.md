Entry
* Entry Id : BIGINT AUTOINCREMENT PK
* Date : DATETIME
* Account Id : INT
* Payee Id : INT
* Category Id : INT
* Memo : VARCHAR
* Outflow : FLOAT ??
* Inflow : FLOAT ??
* Cleared : ENUM ( Uncleared, Cleared, Reconciled )
* Last Modified : DATETIME

Account
* Account Id : INT AUTOINCREMENT PK
* Name : VARCHAR UNIQUE
* Notes : TEXTBLOB
* Type Id : INT
* Off-Budget : BOOLEAN
* Closed : BOOLEAN
* Deleted : BOOLEAN

Account Type:
* Type Id : INT AUTO PK
* Name : VARCHAR
* Deleted : BOOLEAN

Payee
* Payee Id
* Name

Category
* Category Id
* Category
* Parent Category Id (NULL for parents, set for children)

Monthly Budget
* Category Id
* Date (the Month/Year)
* Budgeted Amount
* Notes

Transaction Log
* Action : ENUM (ADD, MODIFY, DELETE)
* Log Timestamp : DATETIME (NOW)
* Table : ENUM ( ... )
* PK Id : INT
* New Object : Object

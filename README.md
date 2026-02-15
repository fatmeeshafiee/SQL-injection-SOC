# SQL Injection Assessment using sqlmap (SOC Project)

## 📌 Project Overview

This project documents a SQL Injection assessment performed in a controlled lab environment using Kali Linux and sqlmap.

The objective of this project was to:

- Identify SQL Injection vulnerability
- Confirm injection type
- Understand database exposure risks
- Document findings in a professional SOC-style report

---

## 🛠 Tools Used

- Kali Linux
- sqlmap
- Browser (for manual parameter testing)


---
## 🔍 Testing Method

The target parameter was tested for SQL Injection vulnerability using automated scanning.

The testing process included:

- Parameter analysis
- Injection detection
- Database fingerprinting
- Confirmation of vulnerability

---

## ⚠️ Ethical Notice

This project was conducted for educational purposes in a controlled lab environment.

No sensitive data is published in this repository.
---

sqlmap was used to test the vulnerable parameter in a controlled environment.

Command structure used:

```text
sqlmap -u "<target_url>" --batch --dbs
sqlmap -u "<target_ourl>" -D <database name> --tables
sqlmap -u "<target_ourl>" -D <database name> -T <Table name> --column
sqlmap -u "<target_ourl>" -D <database name> -T <Table name> -C <Column name> --dump



```

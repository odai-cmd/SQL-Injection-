# SQL Injection Practical Exploitation using DVWA

 📌 Overview

This project demonstrates the identification and exploitation of an SQL Injection vulnerability using the Damn Vulnerable Web Application (DVWA). The purpose is to understand how improper input handling can lead to database compromise and how such vulnerabilities can be mitigated.

All testing was performed in a controlled lab environment for educational purposes.


 🛠 Tools & Environment

- Kali Linux
- Damn Vulnerable Web Application (DVWA)
- XAMPP (Apache + MySQL)
- Manual SQL Injection techniques
- SQLMap (automated testing tool)


🎯 Target Application

- Application: DVWA (Damn Vulnerable Web Application)
- Module: SQL Injection
- Security Level: LOW
- URL: http://DVWA/vulnerabilities/sqli/

  

## 🔍 Vulnerability Identification

The application accepts user input through the `id` parameter:
     > ?id=1&Submit=Submit

Initial tests showed that user input was not sanitized and was directly included in SQL queries.

🧪 Manual Exploitation

Boolean-Based Injection
True condition:
      > ?id=1 OR 1=1&Submit=Submit 

False condition:
      > ?id=1 AND 1=2&Submit=Submit


The behavior confirmed SQL Injection vulnerability.


 UNION-Based Injection

Steps performed:

1. Identify number of columns using ORDER BY
2. Use UNION SELECT to inject custom queries
3. Extract database name
4. Retrieve table names
5. Dump sensitive data from users table

This resulted in successful database enumeration and data extraction.


🤖 Automated Testing (SQLMap)

SQLMap was used with multiple configurations:

- Session cookies
- Increased risk and level
- Forced UNION-based techniques

Although SQLMap faced challenges due to DVWA redirects and response behavior, manual exploitation confirmed the vulnerability.


📊 Impact

The vulnerability allowed:

- Unauthorized database access
- Exposure of usernames and password hashes
- Potential authentication bypass
- Data modification or deletion

Severity: **Critical**



🛡 Mitigation Techniques

To prevent SQL Injection attacks:

- Use prepared statements (parameterized queries)
- Validate and sanitize all inputs
- Use ORM frameworks
- Apply least privilege to database accounts
- Hide SQL error messages
- Deploy Web Application Firewalls (WAF)


📚 Learning Outcomes

- Understanding SQL Injection fundamentals
- Manual vulnerability exploitation
- Automated testing limitations
- Real-world impact analysis
- Secure coding practices

⚠ Disclaimer

This project was conducted strictly for educational purposes in a controlled environment.  
Do not attempt to exploit vulnerabilities on systems without proper authorization.


## 👨‍💻 Author
         ODAI WAHIB 






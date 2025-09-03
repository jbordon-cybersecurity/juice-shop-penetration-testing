### OWASP Juice Shop – Hands-On Penetration Testing Lab
Overview

This project documents my hands-on practice exploiting vulnerabilities in the OWASP Juice Shop
 — an intentionally vulnerable web application used for security testing and education.

The goal was to practice common web vulnerabilities like SQL Injection, JWT manipulation, and API exploitation in a controlled lab environment.

### Lab Setup
Environment

Component	Details

Host OS	Windows 11 (VirtualBox VM)
VM 1	Windows 11 (Juice Shop server)
VM 2	Kali Linux (attacker machine)
Tools	Burp Suite Community, Postman, Firefox, Node.js, Git, NPM
Steps

Installed Juice Shop locally:

git clone https://github.com/juice-shop/juice-shop.git
cd juice-shop
npm install
npm start


Verified Juice Shop was running at:

http://192.168.56.10:3000


Configured Burp Suite and browser proxy:

HTTP Proxy: 127.0.0.1
Port: 8080


Imported Burp CA certificate into Firefox for HTTPS interception.

### Exploitation Walkthrough

1. SQL Injection – Login Bypass

Captured the login request using Burp Suite.

### Login Page

[Login Screenshot](images/Login.png)

Modified the payload in the email field:

' OR 1=1--

Successfully bypassed authentication and accessed the app.

### Admin Panel Access ###

[Admin Panel Screenshot](images/admin-login.png)

2. JWT Token Manipulation

Captured the token from an authenticated session.

Decoded the JWT using jwt.io
:

{
  "email": "admin@juice-sh.op",
  "role": "admin"
}


### Replaced the browser’s local storage token:

```js
localStorage.setItem('token', '<modified_admin_token>');


### Token Injection

Replaced the browser’s local storage token with the admin token to gain elevated privileges:

```js
localStorage.setItem('token', '<admin_token_redacted>');


3. API Exploitation

Used Postman to interact with backend endpoints.

Example request:

GET /api/Products/6
Host: 192.168.56.10:3000


Retrieved sensitive internal data.

### Captured Traffic in Burp Suite ###

![Burp Suite Traffic](images/traffic.png)


### Lessons Learned

SQL Injection allows bypassing login controls due to lack of input validation.

JWTs without proper signing or validation are vulnerable to privilege escalation.

Misconfigured APIs expose sensitive internal data that attackers can use.
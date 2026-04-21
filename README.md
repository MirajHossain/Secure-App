# Secure Nginx Web Server with HTTPS & Reverse Proxy

# Project Overview

This project demonstrates how to set up a secure production-like web server using **Nginx on Linux**. 
It includes static website hosting, HTTPS configuration using self-signed SSL, HTTP to HTTPS redirection, and reverse proxy integration with a backend server.

---

# Features Implemented

* Static Website Hosting using Nginx
* HTTPS enabled using Self-Signed SSL (OpenSSL)
* Automatic HTTP → HTTPS Redirection
* Reverse Proxy to Node.js Backend (Port 3000)
* Secure server configuration

---

# Technologies Used

* Nginx
* OpenSSL
* Node.js (Express)
* Linux (Ubuntu / WSL)

---

## Project Structure

```
Secure-App/
│
├── index.html                # Frontend static file
├── README.md
└── backend/
    ├── server.js             # Node.js backend
    ├── package.json
```

---

## Part 1: Basic Setup

### Install Nginx & OpenSSL

```bash
sudo apt update
sudo apt install nginx openssl -y
```

### Create Web Directory

```bash
sudo mkdir -p /var/www/secure-app
```

### Add HTML File

```bash
sudo nano /var/www/secure-app/index.html
```

Example:

```html
<h1>Secure Server Running via Nginx</h1>
```

---

##  Part 2: SSL Configuration

### Generate Self-Signed SSL Certificate (365 days)

```bash
sudo mkdir -p /etc/nginx/ssl
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout /etc/nginx/ssl/secure-app.key \
-out /etc/nginx/ssl/secure-app.crt
```

---

##  Part 3: Nginx Configuration

### Create Config File

```bash
sudo nano /etc/nginx/sites-available/secure-app
```

### Configuration:

```nginx
server {
    listen 80;
    server_name _;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name _;

    ssl_certificate /etc/nginx/ssl/secure-app.crt;
    ssl_certificate_key /etc/nginx/ssl/secure-app.key;

    root /var/www/secure-app;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:3000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Enable Config

```bash
sudo ln -s /etc/nginx/sites-available/secure-app /etc/nginx/sites-enabled/
```

### Restart Nginx

```bash
sudo nginx -t
sudo systemctl restart nginx
```

---

## 🔹 Part 4: Backend Setup (Reverse Proxy)

### Create Backend

```bash
mkdir ~/backend
cd ~/backend
npm init -y
npm install express
```

### server.js

```js
const express = require('express');
const app = express();

app.get('/', (req, res) => {
    res.send('Backend Running on Port 3000');
});

app.listen(3000, () => console.log('Server running on port 3000'));
```

### Run Backend

```bash
node server.js
```

---

## Part 5: Testing

### Test Nginx Config

```bash
sudo nginx -t
```

### Test Redirect

```
http://localhost → https://localhost
```

### Test HTTPS

```
https://localhost
```

### Test Backend via Nginx

```
https://localhost/api/
```

---

## Screenshots
* Nginx Test
  <img width="1467" height="753" alt="6" src="https://github.com/user-attachments/assets/3b6a089f-e1e1-4851-8f19-bfb47a3c47de" />


*  Backend running
  <img width="1465" height="703" alt="17" src="https://github.com/user-attachments/assets/ffb27d41-3ee5-4e97-9da0-79c7bf0efad6" />

  <img width="515" height="452" alt="10" src="https://github.com/user-attachments/assets/ca6739ad-39a7-48c0-bbb0-33ad6edcdae7" />

*  HTPS Working
   <img width="700" height="405" alt="20" src="https://github.com/user-attachments/assets/cf46006b-d6db-4a8f-ba34-f16938641308" />

* SSL Key & Crt
  <img width="1470" height="750" alt="16" src="https://github.com/user-attachments/assets/d31d0b31-79be-43f6-a803-988b8d568f3f" />

 


##  Conclusion

This project successfully demonstrates a secure web server setup using Nginx with HTTPS and reverse proxy.
It simulates a production-like environment with proper routing and security practices.

---

## Author

**Miraj Hossain**
GitHub: https://github.com/MirajHossain

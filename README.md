# PMATCH-web

## Project Structure

PMATCH-web is a web application that uses a REST API to provide information about clinical trials and drug approvals.

### Client

The `client` directory contains the frontend application built with React and Vite.

### Server

The `server` directory contains the backend API built with Express and MongoDB.

## Running the Project

To run the project, you need to start both the server and the client. Before you start the server you must place the DB_URI and PASS into the .env file, as shown in .env.example

### Server (news-api)

```bash
# From the top level of the project PMATCH-web/ run the following
npm install
npm start
```

### Client (web-ui)

```bash
# From the top level of the project PMATCH-web/ run the following
cd client
npm install
npm run dev
```


## Deployment
The following instructions are for deploying the project to a production server.

### Server (news-api)

Go to your project directory (PMATCH-web)
```bash
npm install
```

```bash
# Add database credentials here
sudo vi .env
```

```bash
# Install PM2 globally
npm install -g pm2
```

```bash
# start the server
pm2 start app.js
```

### Client (web-ui)
Instructions are for deploying the web-ui to a server running nginx.

Go to your project directory (PMATCH-web)

```bash
cd client && npm install && npm run build
```

```bash
#install nginx
sudo apt-get update
sudo apt-get install nginx -y
```

```bash
cd /etc/nginx/sites-available
```

```bash
sudo vi pmatch.nginx
```

Paste the following into your file
```bash
server {
    server_name pmatch.ca www.pmatch.ca;
    root /var/www/PMATCH-web/client/dist; 
    index index.html;
    
    location / {
        try_files $uri $uri/ /index.html;
        add_header Cache-Control "no-cache";
    }

    location /static {
        expires 1y;
        add_header Cache-Control "public";
    }

    location /api {
        include proxy_params;
        proxy_pass http://localhost:2000;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/pmatch.nginx /etc/nginx/sites-enabled/pmatch.nginx
```

```bash
sudo nginx -t
```

```bash
sudo systemctl reload nginx
```


This is assuming you have a Linux VPS.

1. Install Node.js
\n
```curl -fsSL https://deb.nodesource.com/setup_21.x | sudo -E bash - && sudo apt-get install -y nodejs ```

2. Install PM2
\n
```npm install pm2@latest -g```

3. Clone the git repo
\n
```git clone https://github.com/55gms/55GMS.git```

4. Install dependencies
\n
```cd 55GMS\n
npm install``` 

5. Start the program using pm2
```pm2 start index.js```


For Port forwarding instructions, visit your routers settings, and for SSL and Custom domains, check out Nginx Proxy Manager


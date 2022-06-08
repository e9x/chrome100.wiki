Deploying Chrome100 is very easy.

1. Clone the repository
```sh
git clone https://github.com/sysce/chrome100.git
cd chrome100
```
2. Install modules
```sh
npm install
```
3. Build the website
```sh
npm run build
```
4. Start the server
```sh
npm start
```
Optional: Start the server on a port and host
```sh
npm start -- --port 8080 --host 8.8.8.8
```

Optional: Start the server on a port and host using [PM2](https://pm2.keymetrics.io/)
```sh
pm2 start npm --name chrome100 -- start -- --port 8080 --host 8.8.8.8
```

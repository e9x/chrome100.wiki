# Hosting Quickstart

Deploying Chrome100 is straightforward.

## Setup

Your setup will look like this:

### Development

- `packages/website` running on an arbitrary port (e.g. 8080)
- `packages/backend` running on the website port + 1 (e.g. 8081)

The website package assumes on localhost or 127.0.0.1 that the port + 1 is hosting the API. There are no hardcoded variables by default.

### Production

- `packages/website` running on an arbitrary port (e.g. 8080), live at https://example.org/
- `packages/backend` running on the arbitrary port (e.g. 7050`), live at https://example.org/api/

The website assumes that the backend runs on the path /api/, likely done via a proxy pass.

NGINX:

```nginx
server {
    listen 80;
    server_name chrome100.dev www.chrome100.dev;

    index index.html;
    # compiled website:
    root /root/chrome100/packages/website/dist;

    location /api/ {
        proxy_pass http://127.0.0.1:10081/;
    }
}
```

## Quickstart

1. Clone the repository

```sh
$ git clone https://github.com/sysce/chrome100.git
> Cloning into chrome100...
$ cd chrome100
```

2. Install modules

```sh
$ npm install
```

### Website

1. Build the website

```sh
$ cd packages/website
$ npm run build
```

2. Start the website server

```sh
$ npm start
```

Start the website server on a port:

```sh
$ npm start --port 8080
$ PORT=8080 npm start
```

Start the website server on a port and run it in the background with [PM2](https://pm2.keymetrics.io/):

```sh
$ pm2 start "npm start --port 8080" --name chrome100-website
```

### Backend

1. Build the backend

```sh
$ cd packages/backend
$ npm run build
```

2. Start the backend server

```sh
$ npm start
```

Start the backend server on a port:

```sh
$ npm start --port 8081
$ PORT=8081 npm start
```

Start the backend server on a port and run it in the background with [PM2](https://pm2.keymetrics.io/):

```sh
$ pm2 start "npm start --port 8081" --name chrome100-backend
```

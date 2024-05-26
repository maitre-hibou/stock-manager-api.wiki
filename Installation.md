Project is based on a Laravel Sail stack.

> ⚠️ This project development stack is primarily made to run behind a Traefik reverse proxy. If you don't want to use it, simply uncomment line #12 in `docker-compose.yml`.

- Clone project
- Map domain `stock-manager.local` to `127.0.0.1` in your hosts file.

Inside your project directory :

- Run `make prepare` to initialize packages installation and `.env` file.
- Run `make start`

> ⚠️ Depending on your configuration you may need to wait a few seconds between these 2 commands for MySQL container to run properly

- Install project with `make install`

Access your project to [http://stock-manager.local](http://stock-manager.local)
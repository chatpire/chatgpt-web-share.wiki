Notice: English guide is now outdated, please temporarily refer to the Chinese version.

# Preparation

Before deployment, you need a server with a stable IP address that can use OpenAI services without frequent changes to avoid the risk of account suspension. Additionally, it is recommended to use a ChatGPT Plus account.

# Deployment

## Using Docker

It is recommended to deploy using docker-compose. First, create a directory `cws` on your server:

```
mkdir cws
cd cws
```

### Configure `docker-compose.yml`

Create a file `docker-compose.yml` in the directory with the following content:

```yaml
version: "3"

services:
  chatgpt-share:
    image: ghcr.io/moeakwak/chatgpt-web-share:latest
    container_name: chatgpt-web-share
    restart: always
    network_mode: bridge
    ports:
      - 8080:80 # web port
      # - 6060:6060 # optional: this is the port for ChatGPT-Proxy-V4 reverse proxy, you can expose it for other services
    volumes:
      - ./data:/data # store database files and statistics data
      - ./config.yaml:/app/backend/api/config/config.yaml # backend configuration file
      - ./logs:/app/logs # store log files
```

### Configure `config.yaml`

Create `config.yaml` with the following content (no need to modify projects not specifically mentioned):

```yaml
print_sql: false
host: "127.0.0.1"
port: 8000
data_dir: /data # <------ added in v0.3.0
database_url: "sqlite+aiosqlite:////data/database.db" # Note: there are four slashes here, indicating that the file is located in the /data directory and using an absolute path.
run_migration: false # whether to run database migration at startup, currently unnecessary

jwt_secret: "your jwt secret" # used for generating jwt token, fill in a random string
jwt_lifetime_seconds: 86400 # jwt token expiration time
cookie_max_age: 86400 # cookie expiration time
user_secret: "your user secret" # used for generating user passwords, fill in a random string

sync_conversations_on_startup: true # whether to synchronize conversations in ChatGPT on startup, recommended. When enabled, it will automatically synchronize newly added conversations in ChatGPT to the database and mark conversations no longer in ChatGPT as invalid.
create_initial_admin_user: true # whether to create an initial administrator user
initial_admin_username: admin # initial administrator username
initial_admin_password: password # initial administrator password
ask_timeout: 600    # used to limit the maximum time of a conversation

chatgpt_access_token: "your access_token" # needs to be obtained from ChatGPT, see below
chatgpt_paid: true # whether it is a ChatGPT Plus user

# Note! If you are a plus user, please uncomment the following and fill in reverse_proxy_puid as explained later in the document.
# chatgpt_base_url: http://127.0.0.1:6060/api/
# run_reverse_proxy: true
# reverse_proxy_port: 6060
# reverse_proxy_binary_path: /app/backend/ChatGPT-Proxy-V4
# reverse_proxy_puid: "_puid value from cookie"
# auto_refresh_reverse_proxy_puid: true # whether to update puid automatically

log_dir: /app/logs # log storage location, do not modify casually
console_log_level: INFO # log level, set to DEBUG to obtain more information

# Note: the following are added in v0.3.0 for statistics
request_log_counter_time_window: 2592000 # request log time range, default is the last 30 days
request_log_counter_interval: 1800 # request log statistics granularity, default is 30 minutes
ask_log_time_window: 2592000 # conversation log time range, default is the last 7 days
sync_conversations_regularly: yes # whether sync conversations from chatgpt account every 12 hours
```

Here are some explanations.

### Obtaining `chatgpt_access_token`

To obtain `chatgpt_access_token`: log in to chat.openai.com and open https://chat.openai.com/api/auth/session to obtain the `accessToken` field.

### About Reverse Proxy

Currently using [revChatGPT](https://github.com/acheong08/ChatGPT), which uses reverse proxy to bypass Cloudflare verification and is subject to request limits and no long-term stability guarantee. In addition, [OpenAI may block accounts using V1 Proxy](https://github.com/acheong08/ChatGPT/issues/1158).

Therefore, if you have a Plus account, it is strongly recommended to use [Custom Proxy](https://github.com/acheong08/ChatGPT-Proxy-V4).

This proxy program is now integrated into the docker image. If you are a Plus user, you can enable the built-in V4 Proxy in the image to reduce the risk. Follow the instructions in the configuration file above. (Note: This requires your IP address to be able to use ChatGPT normally)

```yaml
chatgpt_base_url: http://127.0.0.1:6060/api/
run_reverse_proxy: true
reverse_proxy_port: 6060
reverse_proxy_binary_path: /app/backend/ChatGPT-Proxy-V4
reverse_proxy_puid: "_puid value from cookie"
auto_refresh_reverse_proxy_puid: true # whether to update puid automatically
```

Among them, `reverse_proxy_puid` needs to be obtained from your browser: open https://chat.openai.com/, open the developer tools, find the `_puid` field in the cookie, and fill its value into `reverse_proxy_puid`.

`reverse_proxy_binary_path` is the executable file path of the reverse proxy service, and if you use Docker, it is included in the image at the `/app/backend/ChatGPT-Proxy-V4` path.

`chatgpt_base_url` can also be set to the address of another reverse proxy service. If `run_reverse_proxy` is enabled, please ensure that the port of `chatgpt_base_url` matches `reverse_proxy_port`.

Finally, run `docker-compose up -d` to deploy.

## Self-Deployment (Using Caddy or Nginx)

### Frontend

Nodejs and pnpm need to be installed first, and then run:

```bash
cd frontend
pnpm install
pnpm run build
```

### Backend

Poetry needs to be installed first, and then place `config.yaml` in the `backend/api/config` directory, and run:

```bash
cd backend
poetry install
poetry run python main.py
```

After installing Caddy, use the Caddyfile file provided in project, and start Caddy using `caddy start`. If you wish to use Nginx, please refer to the Caddyfile file to configure Nginx.

# Upgrading Version

It is recommended to upgrade the version frequently because it is currently in beta stage and updates very frequently. But please note that it is best to back up your data before upgrading, such as copying the data folder.

To update to the latest version, run `docker-compose pull` to pull the image, and then run `docker-compose up -d` again.

## Upgrading to v0.3.0 and above

Please refer to the above configuration example to add the new sections.

# FAQ

TBD
```
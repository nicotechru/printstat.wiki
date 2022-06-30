1. Run Linux machine with internet access, docker daemon and docker-compose installed
2. Download docker-compose resources from this repo and extract files from postgres+daemon+agent+webgui to /opt/printstat directory
3. Remove all the README.md files
4. Set up permissions
```
chown -R 185 daemon/data
chown -R 185 agent/data
chmod +x agent/data/walk.sh
chmod +x agent/data/walk-internal.sh
```
5. Set machine's hostname in variables:
- **INSTANCE_DAEMON_API_URL** in ```daemon/daemon.env``` file
- **QUARKUS_REST_CLIENT_DAEMON_URL** in ```agent/agent.env``` file
- **API_URL** & **WS_URL** in ```docker-compose.yml``` file
- **server.server_name** and **upstream.agent.server** in ```nginx/nginx.conf``` file
6. Create and run Printstat services by
```docker-compose up -d```

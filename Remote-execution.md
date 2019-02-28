# Enable remote execution on target host
```bash
## Create config file
mkdir -p /etc/systemd/system/docker.service.d/ && \
cat <<EOT >> /etc/systemd/system/docker.service.d/startup_options.conf
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd -H fd:// -H tcp://0.0.0.0:2375
EOT

## Restart docker daemon
systemctl daemon-reload && \
systemctl reload docker.service && \
systemctl restart docker.service
```
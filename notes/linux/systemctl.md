## systemctl

### caddy example

```
# ~/.config/systemd/user/aionui.service
[Unit]
Description=AionUi Desktop Application
# After=network-online.target
# Wants=network-online.target
After=graphical-session.target

[Service]
Type=simple
Type=simple
User=username
Group=username
# Environment="PI_WEB_ALLOWED_HOSTS=example.com"
# EnvironmentFile=-/home/username/project/backend/.env
# 👇 修改为你的实际安装路径
ExecStart=/home/username/github/aionui-web/aionui-web
# ExecStart=/usr/bin/zsh -lic 'exec npx @deepseek-ai/dsh web'
Restart=on-failure
RestartSec=5

# 加固：根文件系统只读挂载，仅 journald 留日志
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=read-only
PrivateTmp=true

[Install]
# WantedBy=default.target
WantedBy=multi-user.target
```

```shell
# sudo install -m 644 deploy/aionui.service /etc/systemd/system/
cp aionui.service ~/.config/systemd/user/aionui.service
systemctl --user daemon-reload
systemctl --user enable --now aionui

sudo ln -s glider.service /etc/systemd/system/multi-user.target.wants/glider.service
# sudo ln -s glider.service /etc/systemd/system/glider.service
# sudo ln -s glider.service /etc/lib/systemd/system/glider.service
sudo systemctl daemon-reload
sudo systemctl reload-or-restart glider.service

sudo journalctl -u glider.service -f
```

# supervisor & systemctl

## supervisor

### 安装

```
yay --noconfirm -S supervisor

# or install with pip

pip install supervisor
sudo ~/.venv/py3/bin/echo_supervisord_conf > /etc/supervisord.conf
# config /etc/supervisord.conf
supervisord
```

### 配置: 后缀为 conf 或 ini

```shell
[program:frp_ssh]

command     = /home/user/frp/frpc -c /home/user/frp/config.ini
directory = /home/user/somedir
user = user
autostart = true
autorestart = true
startsecs   = 3

redirect_stderr         = true
stdout_logfile_maxbytes = 50MB
stdout_logfile_backups  = 10
stdout_logfile          = /home/user/frp/log
```

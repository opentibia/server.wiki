Pre-Requisites:
* Create user called `otserv`
* All server data is over `/etc/otserv`

Edit: `/etc/systemd/system/otserv.service`

```ini
[Unit]
Description=Open Tibia Server
After=network.target

[Service]
Type=simple
User=otserv
ExecStart=cd /etc/otserv && /bin/otserv -s
Restart=on-abort


[Install]
WantedBy=multi-user.target
```

Then you need to enable the service:
`systemctl enable otserv`

Finally you can start/stop the server using:
* `service otserv start`
* `service otserv stop`
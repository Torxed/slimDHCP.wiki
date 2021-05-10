```ini
[Unit]
Description=half-arsed service script for slimDHCP
Wants=network.target
Before=network.target

[Service]
Type=simple
ExecStart=/usr/bin/screen -S "slimDHCP" -D -m python3 /srv/slimDHCP-master/slimDHCP.py --interface=eth0 --subnet="172.22.0.0/24" --gateway="172.22.0.1" --cache_dir="/tmp" --cache_db="dhcp_leases.json" --is_gateway
ExecStop=/usr/bin/screen -X -S "slimDHCP" quit

[Install]
WantedBy=multi-user.target
```

Requires:
 * screen
 * python3
 * slimDHCP-master zip-file to be unzipped into `/srv/slimDHCP-master`
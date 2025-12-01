1. Download zabbix schema: wget https://cdn.zabbix.com/zabbix/sources/stable/7.4/zabbix-7.4.5.tar.gz
2. Extraction file 
3. cat /home/it-taweechok/Documents/zabbix/zabbix-7.4.5/database/postgresql/timescaledb/schema.sql | docker compose exec -T postgres-server psql -U zabbix -d zabbix

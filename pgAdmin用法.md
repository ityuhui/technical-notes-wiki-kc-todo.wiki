配置pg server的访问权限
/var/lib/pgsql/data/pg_hba.conf

配置防火墙
5432端口
/sbin/iptables -I INPUT -i eth0 -m state --state NEW -p tcp --dport 5432 -j ACCEPT
/sbin/iptables -I INPUT -i eth1 -m state --state NEW -p tcp --dport 5432 -j ACCEPT
service iptables save 



/sbin/iptables -I INPUT -i eth0 -m state --state NEW -p tcp --dport 18080 -j ACCEPT
service iptables save 
/sbin/iptables -I INPUT -i eth0 -m state --state NEW -p tcp --dport 5432 -j ACCEPT

/sbin/iptables -I INPUT -i eth1 -m state --state NEW -p tcp --dport 5432 -j ACCEPT

service iptables save 
hypervisor所在的机器

1. 打开ipv4转发
编辑/etc/stsctl.conf文件，把其中的net.ipv4.ip_forward = 0修为net.ipv4.ip_forward = 1
sysctl –p

2. 通过iptables进行转发
iptables -t nat -A POSTROUTING -o br0 -j MASQUERADE



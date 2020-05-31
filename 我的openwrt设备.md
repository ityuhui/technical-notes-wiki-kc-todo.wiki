型号

OpenWRT设备，具体型号是RG100A
使用

ssh和web都可以用登录

    登录账号是root

    密码是admin

LAN的IP范围改成了192.168.18.x

快速向导 不好用，以后不要使用了

常用的是 网络->接口
默认的WAN口是LAN4 其他的LAN都都是LAN口



刷机

    关闭电源
    用牙签按住RESET键开机
    所有的灯包括power都不亮
    访问192.168.1.1
    用户名telecomadmin密码nE7jA%5m
    刷机时要等待



开启wifi master

    登陆web portal
    进入administration >> Network >> Interfaces，查看br-lan是否已经开启
    进入administration >> Network >> Wifi,激活无线
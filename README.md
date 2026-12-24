# lesson_28
ДЗ. Архитектура сетей

# Домашнее задание
Разворачиваем сетевую лабораторию

# Исполнитель
Павел Смирнов

# Цель
Цель:
Научиться менять базовые сетевые настройки в Linux-based системах;

Описание/Пошаговая инструкция выполнения домашнего задания:
Для выполнения домашнего задания используйте методичку

Что нужно сделать?

otus-linux
Vagrantfile - для стенда урока 9 - Network.

Дано
https://github.com/erlong15/otus-linux/tree/network
(ветка network)

Vagrantfile с начальным построением сети

inetRouter
centralRouter
centralServer
тестировалось на virtualbox


Планируемая архитектура
построить следующую архитектуру
```
Сеть office1
192.168.2.0/26 - dev1
192.168.2.64/26 - test servers1
192.168.2.128/26 - managers
192.168.2.192/26 - office hardware1

Сеть office2
192.168.1.0/25 - dev2
192.168.1.128/26 - test servers2
192.168.1.192/26 - office hardware2

Сеть central
192.168.0.0/28 - directors
192.168.0.32/28 - office hardware
192.168.0.64/26 - wifi
```
<img width="424" height="376" alt="image" src="https://github.com/user-attachments/assets/e4382c4a-927a-4432-8252-73f0ca7e7502" />


Итого должны получится следующие сервера
```
inetRouter
centralRouter
office1Router
office2Router
centralServer
office1Server
office2Server

Теоретическая часть

- Найти свободные подсети
- Посчитать сколько узлов в каждой подсети, включая свободные
- Указать broadcast адрес для каждой подсети
- проверить нет ли ошибок при разбиении

Практическая часть

- Соединить офисы в сеть согласно схеме и настроить роутинг
- Все сервера и роутеры должны ходить в инет черз inetRouter
- Все сервера должны видеть друг друга
- у всех новых серверов отключить дефолт на нат (eth0), который вагрант поднимает для связи
при нехватке сетевых интервейсов добавить по несколько адресов на интерфейс
```
# Среда выполнения
  VirtualBox 7.0.10, Vagrant 2.4.9, хост Windows-10, ВМ-ы - Ubuntu 22.04,
  
# Протокол выполнения

```
Теоретическая часть

- Найти свободные подсети
- Посчитать сколько узлов в каждой подсети, включая свободные
- Указать broadcast адрес для каждой подсети
- проверить нет ли ошибок при разбиении


```
|Подразделение|Сеть|Маска|Кол-во адресов|Первый адрес в сети|Последний адрес в сети|Broadcast — адрес|
|---|---|---|---:|---|---|---|
||**Central Network**|
|Directors|192.168.0.0/28|255.255.255.240|14|192.168.0.1|192.168.0.14|192.168.0.15|
|Office hardware|192.168.0.32/28|255.255.255.240|14|192.168.0.33|192.168.0.46|192.168.0.47|
|Wifi(mgt network)|192.168.0.64/26|255.255.255.192|62|192.168.0.65|192.168.0.126|192.168.0.127|
||**Office 1 network**|
|Dev1|192.168.2.0/26|255.255.255.192|62|192.168.2.1|192.168.2.62|192.168.2.63|
|Test1|192.168.2.64/26|255.255.255.192|62|192.168.2.65|192.168.2.126|192.168.2.127|
|Managers|192.168.2.128/26|255.255.255.192|62|192.168.2.129|192.168.2.190|192.168.2.191|
|Office hardware1|192.168.2.192/26|255.255.255.192|62|192.168.2.193|192.168.2.254|192.168.2.255|
||**Office 2 network**|
|Dev2|192.168.1.0/25|255.255.255.128|126|192.168.1.1|192.168.1.126|192.168.1.127|
|Test2|192.168.1.128/26|255.255.255.192|62|192.168.1.129|192.168.1.190|192.168.1.191|
|Office hardware2|192.168.1.192/26|255.255.255.192|62|192.168.1.193|192.168.1.254|192.168.1.255|
||**InetRouter — CentralRouter network**|
|Inet — central|192.168.255.0/30|255.255.255.252|2|192.168.255.1|192.168.255.2|192.168.255.3|

```
При разбиении ошибок не обнаружено. Из свободных сетей можно выделить:
192.168.0.16/28 
192.168.0.48/28
192.168.0.128/25
192.168.255.64/26
192.168.255.32/27
192.168.255.16/28
192.168.255.8/29  
192.168.255.4/30 
```


2. Практическая часть

Изучив таблицу топологии сети и Vagrant-стенд из задания, мы можем построить полную схему сети:

<img width="689" height="844" alt="image" src="https://github.com/user-attachments/assets/093ac502-5e66-461e-b556-e2f6dfdffa1b" />

Знак облака означает сеть, которую необходимо будет настроить на сервере, значки роутеров и серверов означают хосты, которые нам нужно будет создать.
На схеме, мы сразу можем увидеть, что нам потребуется создать дополнительно 2 сети (на схеме обозначены полужирными фиолетовыми линиями):
Для соединения office1Router c centralRouter 
Для соединения office2Router c centralRouter 

На основании этой схемы мы получаем готовый список серверов с адресами.



<table border="1">
  <tr>
    <th style="font-weight: bold;">Server</th>
    <th style="font-weight: bold;">IP and Bitmask</th>
  </tr>
  <tr>
    <td rowspan=2>inetRouter</td>
    <td>Default-NAT address VirtualBox</td>
  </tr>
  <tr>
    <td>192.168.255.1/30</td>
  </tr>
  <tr>
    <td rowspan=6>centralRouter</td>
    <td>192.168.255.2/30</td>
  </tr>
  <tr>
    <td>192.168.0.1/28</td>
  </tr>
  <tr>
    <td>192.168.0.33/28</td>
  </tr>
  <tr>
    <td>192.168.0.65/26</td>
  </tr>
  <tr>
    <td>192.168.255.9/30</td>
  </tr>
  <tr>
    <td>192.168.255.5/30</td>
  </tr>
  <tr>
    <td>centralServer</td>
    <td>192.168.0.2/28</td>
  </tr>
  <tr>
    <td rowspan=5>officelRouter</td>
    <td>192.168.255.10/30</td>
  </tr>
  <tr>
    <td>192.168.2.1/26</td>
  </tr>
  <tr>
    <td>192.168.2.65/26</td>
  </tr>
  <tr>
    <td>192.168.2.129/26</td>
  </tr>
  <tr>
    <td>192.168.2.193/26</td>
  </tr>
  <tr>
    <td>office1Server</td>
    <td>192.168.2.130/26</td>
  </tr>
  <tr>
    <td rowspan=4>office2Router</td>
    <td>192.168.255.6/30</td>
  </tr>
  <tr>
    <td>192.168.1.1/26</td>
  </tr>
  <tr>
    <td>192.168.1.129/26</td>
  </tr>
  <tr>
    <td>192.168.1.193/26</td>
  </tr>
  <tr>
    <td>office2Server</td>
    <td>192.168.1.2/26</td>
  </tr>
</table>

```
Все виртуальные машины у нас будут работать на Ubuntu 22.04.

План следующий.
1. Разворачиваю 7 виртуальных машин;
2. Произвожу настройку двигаясь сверху вниз по схеме, параллельно проверяя сетевую связность устройств;
   2.1 Настройка NAT на пограничном маршрутизаторе inetRouter (iptables -t nat -A POSTROUTING ! -d 192.168.0.0/16 -o <имя внешнего интерфейса> -j MASQUERADE);
   2.2 Включаю маршрутизацию транзитных пакетов на всех роутерах, путем включения net.ipv4.conf.all.forwarding = 1;
   2.3 Отключаю маршруты по умолчанию интерфейса Vagrant, везде кроме inetRouter;
   2.4 Настраиваю соответствующие маршруты на всех хостах где это необходимо;
3. Финальное тестирование - traceroute 8.8.8.8 с хоста office1Server;

Сразу столкнулся с проблемой, моя домашняя сеть 192.168.0.0/24 и как выяснилось начиная с Ubuntu 20.04 user-routes=false не отключает хост-маршрут до шлюза полученного по DHCP (192.168.0.1). Для того чтобы исключить пересечение с лабораторной сетью принял решение изменить интерфейс Vagrant с DHCP на Static для всех хостов через секцию provision vagrantfile.
Вторая проблема, заключалась в том, что в Ubuntu настройка сети через netplan и восстановление правил /etc/network/if-pre-up.d/iptables
соответственно не работало, пришлось запускать скрипт через unit systemd (restore-iptables.service) для inetRouter.

Настройка Ansible. В силу особенностей домашней инфраструктуры (базовая машина Windows), для настройки через Ansible служит отдельная вм - srv2 (192.168.57.5). Плейбук arcnet.yml, inventory.ini и вспомогательные файлы в приложении (папка ansible).

```

**inetRouter**

Подключаемся, проверяем, отключаем файервол.
```
root@inetRouter:/etc/netplan#
root@inetRouter:/etc/netplan#
root@inetRouter:/etc/netplan# systemctl status ufw
? ufw.service - Uncomplicated firewall
     Loaded: loaded (/lib/systemd/system/ufw.service; enabled; vendor preset: enabled)
     Active: active (exited) since Sun 2026-12-20 20:09:01 UTC; 25min ago
       Docs: man:ufw(8)
   Main PID: 404 (code=exited, status=0/SUCCESS)
        CPU: 1ms

Dec 20 20:09:01 inetRouter systemd[1]: Starting Uncomplicated firewall...
Dec 20 20:09:01 inetRouter systemd[1]: Finished Uncomplicated firewall.
root@inetRouter:/etc/netplan# systemctl stop ufw
root@inetRouter:/etc/netplan# systemctl disable ufw
Synchronizing state of ufw.service with SysV service script with /lib/systemd/systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install disable ufw
Removed /etc/systemd/system/multi-user.target.wants/ufw.service.
root@inetRouter:/etc/netplan#
root@inetRouter:/etc/netplan# systemctl status ufw
0 ufw.service - Uncomplicated firewall
     Loaded: loaded (/lib/systemd/system/ufw.service; disabled; vendor preset: enabled)
     Active: inactive (dead)
       Docs: man:ufw(8)

Dec 20 20:09:01 inetRouter systemd[1]: Starting Uncomplicated firewall...
Dec 20 20:09:01 inetRouter systemd[1]: Finished Uncomplicated firewall.
Dec 20 20:34:42 inetRouter systemd[1]: Stopping Uncomplicated firewall...
Dec 20 20:34:42 inetRouter ufw-init[1729]: Skip stopping firewall: ufw (not enabled)
Dec 20 20:34:42 inetRouter systemd[1]: ufw.service: Deactivated successfully.
Dec 20 20:34:42 inetRouter systemd[1]: Stopped Uncomplicated firewall.
root@inetRouter:/etc/netplan#
root@inetRouter:/etc/netplan#
root@inetRouter:/etc/netplan# nano /etc/iptables_rules.ipv4
root@inetRouter:/etc/netplan# nano /etc/network/if-pre-up.d/iptables
root@inetRouter:/etc/netplan# chmod +x /etc/network/if-pre-up.d/iptables
root@inetRouter:/etc/netplan#
root@inetRouter:/etc/netplan#
root@inetRouter:/etc/netplan# shutdown -h now
```
Хук с /etc/network/if-pre-up.d не получился, потому что netplan, по этому реализация через unit. Сразу не обратил внимание на имя целевого интерфейса (eth0) изменил его в конце.

<img width="891" height="310" alt="image" src="https://github.com/user-attachments/assets/5a8672d2-3df9-4e76-b2ce-54a598e3851c" />

```
vagrant@inetRouter:~$ sudo -i
root@inetRouter:~# nano /etc/systemd/system/restore-iptables.service
root@inetRouter:~#
root@inetRouter:~# systemctl daemon-reload
root@inetRouter:~# system enable restore-iptables.service
Command 'system' not found, did you mean:
  command 'systemd' from deb systemd (249.11-0ubuntu3.9)
  command 'system3' from deb simh (3.8.1-6.1)
Try: apt install <deb name>
root@inetRouter:~# systemctl enable restore-iptables.service
Created symlink /etc/systemd/system/multi-user.target.wants/restore-iptables.service > /etc/systemd/system/restore-iptables.service.
root@inetRouter:~# systemctl start restore-iptables.service
root@inetRouter:~# iptables-save
# Generated by iptables-save v1.8.7 on Mon Dec 21 08:44:37 2026
*filter
:INPUT ACCEPT [35:2012]
:FORWARD ACCEPT [0:0]
:OUTPUT ACCEPT [19:1692]
-A INPUT -p icmp -j ACCEPT
-A INPUT -i lo -j ACCEPT
-A INPUT -p tcp -m state --state NEW -m tcp --dport 22 -j ACCEPT
COMMIT
# Completed on Mon Dec 21 08:44:37 2026
# Generated by iptables-save v1.8.7 on Mon Dec 21 08:44:37 2026
*nat
:PREROUTING ACCEPT [1:76]
:INPUT ACCEPT [1:76]
:OUTPUT ACCEPT [1:76]
:POSTROUTING ACCEPT [1:76]
-A POSTROUTING ! -d 192.168.0.0/16 -o eth0 -j MASQUERADE
COMMIT
# Completed on Mon Dec 21 08:44:37 2026
root@inetRouter:~#
root@inetRouter:~# reboot

Last login: Tue Dec 22 12:08:51 2026 from 10.0.2.2
vagrant@inetRouter:~$ ping mail.ru
PING mail.ru (185.180.201.1) 56(84) bytes of data.
64 bytes from mail.ru (185.180.201.1): icmp_seq=1 ttl=64 time=185 ms
64 bytes from mail.ru (185.180.201.1): icmp_seq=2 ttl=64 time=154 ms
^C
--- mail.ru ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 153.950/169.404/184.858/15.454 ms
vagrant@inetRouter:~$ iptables-save
iptables-save v1.8.7 (nf_tables): Could not fetch rule set generation id: Permission denied (you must be root)

vagrant@inetRouter:~$ sudo -i
root@inetRouter:~# iptables-save
# Generated by iptables-save v1.8.7 on Tue Dec 22 18:40:46 2026
*filter
:INPUT ACCEPT [1036:131506]
:FORWARD ACCEPT [0:0]
:OUTPUT ACCEPT [986:131537]
-A INPUT -p icmp -j ACCEPT
-A INPUT -i lo -j ACCEPT
-A INPUT -p tcp -m state --state NEW -m tcp --dport 22 -j ACCEPT
COMMIT
# Completed on Tue Dec 22 18:40:46 2026
# Generated by iptables-save v1.8.7 on Tue Dec 22 18:40:46 2026
*nat
:PREROUTING ACCEPT [113:8809]
:INPUT ACCEPT [107:5353]
:OUTPUT ACCEPT [48:3454]
:POSTROUTING ACCEPT [48:3454]
-A POSTROUTING ! -d 192.168.0.0/16 -o eth0 -j MASQUERADE
COMMIT
# Completed on Tue Dec 22 18:40:46 2026
root@inetRouter:~# ip r
default via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100
8.8.8.8 via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15 metric 100
10.0.2.2 dev enp0s3 proto dhcp scope link src 10.0.2.15 metric 100
192.168.0.1 via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100
192.168.57.0/24 dev enp0s19 proto kernel scope link src 192.168.57.10
192.168.255.0/30 dev enp0s8 proto kernel scope link src 192.168.255.1
root@inetRouter:~# cd /etc/netplan
root@inetRouter:/etc/netplan# ls
50-cloud-init.yaml  50-vagrant.yaml
root@inetRouter:/etc/netplan# nano 50-vagrant.yaml
root@inetRouter:/etc/netplan# cat 50-vagrant.yaml
---
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      addresses:
      - 192.168.255.1/30
      routes:
      - to: 192.168.0.0/16
        via: 192.168.255.2
    enp0s19:
      addresses:
      - 192.168.57.10/24
root@inetRouter:/etc/netplan# netplan apply
```

Добавил маршрут не centralRouter, включил проброс транзитного трафика и заменил имя интерфейса в правиле iptables для NAT

```
root@inetRouter:/etc/netplan# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=64 time=51.5 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=64 time=51.2 ms
^C
--- 8.8.8.8 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 51.154/51.325/51.496/0.171 ms
root@inetRouter:/etc/netplan# sysctl net.ipv4.ip_forward
net.ipv4.ip_forward = 1
root@inetRouter:/etc/netplan#
root@inetRouter:/etc/netplan# ls
50-cloud-init.yaml  50-vagrant.yaml
root@inetRouter:/etc/netplan# cat 50-cloud-init.yaml
# This file is generated from information provided by the datasource.  Changes
# to it will not persist across an instance reboot.  To disable cloud-init's
# network configuration capabilities, write a file
# /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg with the following:
# network: {config: disabled}
network:
    ethernets:
        enp0s3:
            dhcp4: true
            match:
                macaddress: 02:44:a4:14:45:81
            set-name: enp0s3
    version: 2

root@inetRouter:/etc/netplan# nano /etc/iptables_rules.ipv4
root@inetRouter:/etc/netplan# /sbin/iptables-restore < /etc/iptables_rules.ipv4
root@inetRouter:/etc/netplan#
root@inetRouter:/etc/netplan# iptables-save
# Generated by iptables-save v1.8.7 on Tue Dec 22 19:46:09 2026
*filter
:INPUT ACCEPT [33:1860]
:FORWARD ACCEPT [0:0]
:OUTPUT ACCEPT [19:1444]
-A INPUT -p icmp -j ACCEPT
-A INPUT -i lo -j ACCEPT
-A INPUT -p tcp -m state --state NEW -m tcp --dport 22 -j ACCEPT
COMMIT
# Completed on Tue Dec 22 19:46:09 2026
# Generated by iptables-save v1.8.7 on Tue Dec 22 19:46:09 2026
*nat
:PREROUTING ACCEPT [0:0]
:INPUT ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
:POSTROUTING ACCEPT [0:0]
-A POSTROUTING ! -d 192.168.0.0/16 -o enp0s3 -j MASQUERADE
COMMIT
# Completed on Tue Dec 22 19:46:09 2026
root@inetRouter:/etc/netplan#
root@inetRouter:/etc/netplan#
root@inetRouter:/etc/netplan# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=64 time=51.4 ms
^C
--- 8.8.8.8 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 51.439/51.439/51.439/0.000 ms
root@inetRouter:/etc/netplan#

```

**centralRouter**

```

vagrant@centralRouter:~$ sudo -i
root@centralRouter:~#
root@centralRouter:~#
root@centralRouter:~#
root@centralRouter:~# cd /etc/netplan/
root@centralRouter:/etc/netplan# ls
50-cloud-init.yaml  50-vagrant.yaml
root@centralRouter:/etc/netplan# nano 50-vagrant.yaml
root@centralRouter:/etc/netplan# nano 50-cloud-init.yaml
root@centralRouter:/etc/netplan# netplan try
Do you want to keep these settings?


Press ENTER before the timeout to accept the new configuration


Changes will revert in  91 seconds
Configuration accepted.
root@centralRouter:/etc/netplan# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
From 10.0.2.15 icmp_seq=1 Destination Host Unreachable
From 10.0.2.15 icmp_seq=2 Destination Host Unreachable
From 10.0.2.15 icmp_seq=3 Destination Host Unreachable
^C
--- 8.8.8.8 ping statistics ---
5 packets transmitted, 0 received, +3 errors, 100% packet loss, time 4080ms
pipe 4
root@centralRouter:/etc/netplan# echo "net.ipv4.conf.all.forwarding = 1" >> /etc/sysctl.conf
root@centralRouter:/etc/netplan# sysctl -p
net.ipv4.conf.all.forwarding = 1
root@centralRouter:/etc/netplan# sysctl net.ipv4.conf.all.forwarding
net.ipv4.conf.all.forwarding = 1
root@centralRouter:/etc/netplan# nano 50-vagrant.yaml
root@centralRouter:/etc/netplan# cat 50-vagrant.yaml
---
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      addresses:
      - 192.168.255.2/30
    enp0s9:
      addresses:
      - 192.168.0.1/28
    enp0s10:
      addresses:
      - 192.168.0.33/28
    enp0s16:
      addresses:
      - 192.168.0.65/26
    enp0s17:
      addresses:
      - 192.168.255.9/30
      routes:
      - to: 192.168.2.0/24
        via: 192.168.255.10
    enp0s18:
      addresses:
      - 192.168.255.5/30
      routes:
      - to: 192.168.1.0/24
        via: 192.168.255.6
    enp0s19:
      addresses:
      - 192.168.57.11/24
root@centralRouter:/etc/netplan# netplan try
Do you want to keep these settings?


Press ENTER before the timeout to accept the new configuration


Changes will revert in 119 seconds
Configuration accepted.
root@centralRouter:/etc/netplan#


Last login: Tue Dec 22 11:33:07 2026 from 10.0.2.2
vagrant@centralRouter:~$ ping 8.8.8.8
ping: connect: Network is unreachable
vagrant@centralRouter:~$ ip r
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15
192.168.0.0/28 dev enp0s9 proto kernel scope link src 192.168.0.1
192.168.0.32/28 dev enp0s10 proto kernel scope link src 192.168.0.33
192.168.0.64/26 dev enp0s16 proto kernel scope link src 192.168.0.65
192.168.57.0/24 dev enp0s19 proto kernel scope link src 192.168.57.11
192.168.255.0/30 dev enp0s8 proto kernel scope link src 192.168.255.2
192.168.255.4/30 dev enp0s18 proto kernel scope link src 192.168.255.5
192.168.255.8/30 dev enp0s17 proto kernel scope link src 192.168.255.9
vagrant@centralRouter:~$ sudo -i
root@centralRouter:~# cd /etc/netplan
root@centralRouter:/etc/netplan# ls
50-vagrant.yaml  60-nat-static.yaml
root@centralRouter:/etc/netplan# nano 50-vagrant.yaml
root@centralRouter:/etc/netplan# sysctl net.ipv4.ip_forward
net.ipv4.ip_forward = 1
root@centralRouter:/etc/netplan# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=62 time=52.2 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=62 time=51.5 ms
^C
--- 8.8.8.8 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 51.522/51.866/52.211/0.344 ms
root@centralRouter:/etc/netplan# cat 50-vagrant.yaml
---
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      addresses:
      - 192.168.255.2/30
      routes:
      - to: default
        via: 192.168.255.1
    enp0s9:
      addresses:
      - 192.168.0.1/28
    enp0s10:
      addresses:
      - 192.168.0.33/28
    enp0s16:
      addresses:
      - 192.168.0.65/26
    enp0s17:
      addresses:
      - 192.168.255.9/30
    enp0s18:
      addresses:
      - 192.168.255.5/30
    enp0s19:
      addresses:
      - 192.168.57.11/24
root@centralRouter:/etc/netplan# nano 50-vagrant.yaml
root@centralRouter:/etc/netplan# cat 50-vagrant.yaml
---
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      addresses:
      - 192.168.255.2/30
      routes:
      - to: default
        via: 192.168.255.1
    enp0s9:
      addresses:
      - 192.168.0.1/28
    enp0s10:
      addresses:
      - 192.168.0.33/28
    enp0s16:
      addresses:
      - 192.168.0.65/26
    enp0s17:
      addresses:
      - 192.168.255.9/30
      routes:
      - to: 192.168.2.0/24
        via: 192.168.255.10
    enp0s18:
      addresses:
      - 192.168.255.5/30
      routes:
      - to: 192.168.1.0/24
        via: 192.168.255.6
    enp0s19:
      addresses:
      - 192.168.57.11/24
root@centralRouter:/etc/netplan# netplan apply
root@centralRouter:/etc/netplan#
root@centralRouter:/etc/netplan#
root@centralRouter:/etc/netplan# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=62 time=52.0 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=62 time=51.7 ms
^C
--- 8.8.8.8 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 51.744/51.886/52.029/0.142 ms
root@centralRouter:/etc/netplan#
```

**centralServer**

```

Last login: Wed Dec 23 08:47:19 2026 from 10.0.2.2
vagrant@centralServer:~$ ping 8.8.8.8
ping: connect: Network is unreachable
vagrant@centralServer:~$
vagrant@centralServer:~$ sudo -i
root@centralServer:~# cd /etc/netplan
root@centralServer:/etc/netplan# sysctl net.ipv4.ip_forward
net.ipv4.ip_forward = 0
root@centralServer:/etc/netplan# nano 50-vagrant.yaml
root@centralServer:/etc/netplan# cat 50-vagrant.yaml
---
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      addresses:
      - 192.168.0.2/28
      routes:
      - to: default
        via: 192.168.0.1
    enp0s19:
      addresses:
      - 192.168.57.12/24
root@centralServer:/etc/netplan# netplan try
Do you want to keep these settings?


Press ENTER before the timeout to accept the new configuration


Changes will revert in 118 seconds
Configuration accepted.
root@centralServer:/etc/netplan# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=60 time=53.5 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=60 time=51.6 ms
^C
--- 8.8.8.8 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1000ms
rtt min/avg/max/mdev = 51.602/52.556/53.511/0.954 ms
root@centralServer:/etc/netplan#
```

**office1Router**
```
E:\Vagrant\arcnet>vagrant ssh office1Router
Welcome to Ubuntu 22.04.2 LTS (GNU/Linux 5.15.0-71-generic x86_64)



 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Tue Dec 22 19:56:45 UTC 2026

  System load:              0.00390625
  Usage of /:               5.2% of 38.70GB
  Memory usage:             26%
  Swap usage:               0%
  Processes:                89
  Users logged in:          0
  IPv4 address for enp0s10: 192.168.2.65
  IPv4 address for enp0s16: 192.168.2.129
  IPv4 address for enp0s17: 192.168.2.193
  IPv4 address for enp0s19: 192.168.57.20
  IPv4 address for enp0s3:  10.0.2.15
  IPv6 address for enp0s3:  fd17:625c:f037:2:44:a4ff:fe14:4581
  IPv4 address for enp0s8:  192.168.255.10
  IPv4 address for enp0s9:  192.168.2.1


Expanded Security Maintenance for Applications is not enabled.

290 updates can be applied immediately.
212 of these updates are standard security updates.
To see these additional updates run: apt list --upgradable

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status

New release '24.04.5 LTS' available.
Run 'do-release-upgrade' to upgrade to it.


vagrant@office1Router:~$ sudo -i
root@office1Router:~#
root@office1Router:~#
root@office1Router:~# cd /etc/netplan/
root@office1Router:/etc/netplan# ls
50-vagrant.yaml  60-nat-static.yaml
root@office1Router:/etc/netplan# ip r
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15
192.168.2.0/26 dev enp0s9 proto kernel scope link src 192.168.2.1
192.168.2.64/26 dev enp0s10 proto kernel scope link src 192.168.2.65
192.168.2.128/26 dev enp0s16 proto kernel scope link src 192.168.2.129
192.168.2.192/26 dev enp0s17 proto kernel scope link src 192.168.2.193
192.168.57.0/24 dev enp0s19 proto kernel scope link src 192.168.57.20
192.168.255.8/30 dev enp0s8 proto kernel scope link src 192.168.255.10
root@office1Router:/etc/netplan# echo "net.ipv4.conf.all.forwarding = 1" >> /etc/sysctl.conf
root@office1Router:/etc/netplan# sysctl -p
net.ipv4.conf.all.forwarding = 1
root@office1Router:/etc/netplan# sysctl net.ipv4.conf.all.forwarding
net.ipv4.conf.all.forwarding = 1
root@office1Router:/etc/netplan# nano 50-vagrant.yaml
root@office1Router:/etc/netplan# cat 50-vagrant.yaml
---
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      addresses:
      - 192.168.255.10/30
      routes:
      - to: default
        via: 192.168.255.9
    enp0s9:
      addresses:
      - 192.168.2.1/26
    enp0s10:
      addresses:
      - 192.168.2.65/26
    enp0s16:
      addresses:
      - 192.168.2.129/26
    enp0s17:
      addresses:
      - 192.168.2.193/26
    enp0s19:
      addresses:
      - 192.168.57.20/24
root@office1Router:/etc/netplan# netplan try
Do you want to keep these settings?


Press ENTER before the timeout to accept the new configuration


Changes will revert in 119 seconds
Configuration accepted.
root@office1Router:/etc/netplan#
root@office1Router:/etc/netplan#
root@office1Router:/etc/netplan# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=60 time=52.7 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=60 time=51.5 ms
^C
--- 8.8.8.8 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 51.497/52.093/52.690/0.596 ms
root@office1Router:/etc/netplan#

```

**office1Server**

Здесь прописал маршрут по умолчанию, прописал на интерфейсе dns в nameservers (на листинге нет), установил traceroute и провел проверку.

<img width="798" height="819" alt="image" src="https://github.com/user-attachments/assets/968411c5-41e2-4fc5-a55e-7e14ce2b7972" />

```
vagrant@office1Server:~$ sudo -i
root@office1Server:~# cd /etc/netplan/
root@office1Server:/etc/netplan# ls
50-vagrant.yaml  60-nat-static.yaml
root@office1Server:/etc/netplan# ip r
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15
192.168.2.128/26 dev enp0s8 proto kernel scope link src 192.168.2.130
192.168.57.0/24 dev enp0s19 proto kernel scope link src 192.168.57.21
root@office1Server:/etc/netplan#
root@office1Server:/etc/netplan# nano 50-vagrant.yaml
root@office1Server:/etc/netplan# cat 50-vagrant.yaml
---
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      addresses:
      - 192.168.2.130/26
      routes:
      - to: default
        via: 192.168.2.129
    enp0s19:
      addresses:
      - 192.168.57.21/24
root@office1Server:/etc/netplan# ip r
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15
192.168.2.128/26 dev enp0s8 proto kernel scope link src 192.168.2.130
192.168.57.0/24 dev enp0s19 proto kernel scope link src 192.168.57.21
root@office1Server:/etc/netplan# netplan apply
root@office1Server:/etc/netplan# ip r
default via 192.168.2.129 dev enp0s8 proto static
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15
192.168.2.128/26 dev enp0s8 proto kernel scope link src 192.168.2.130
192.168.57.0/24 dev enp0s19 proto kernel scope link src 192.168.57.21
root@office1Server:/etc/netplan#
root@office1Server:/etc/netplan# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=58 time=52.9 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=58 time=52.2 ms
^C
--- 8.8.8.8 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 52.184/52.525/52.867/0.341 ms
root@office1Server:/etc/netplan#



Last login: Tue Dec 22 20:23:30 2026 from 10.0.2.2
vagrant@office1Server:~$ sudo -i
root@office1Server:~# traceroute
Command 'traceroute' not found, but can be installed with:
apt install traceroute            # version 1:2.1.0-2, or
apt install inetutils-traceroute  # version 2:2.2-2ubuntu0.2
root@office1Server:~# apt install traceroute
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following NEW packages will be installed:
  traceroute
0 upgraded, 1 newly installed, 0 to remove and 294 not upgraded.
Need to get 45.4 kB of archives.
After this operation, 152 kB of additional disk space will be used.
Ign:1 http://archive.ubuntu.com/ubuntu jammy/universe amd64 traceroute amd64 1:2.1.0-2
Ign:1 http://archive.ubuntu.com/ubuntu jammy/universe amd64 traceroute amd64 1:2.1.0-2
Ign:1 http://archive.ubuntu.com/ubuntu jammy/universe amd64 traceroute amd64 1:2.1.0-2
Err:1 http://archive.ubuntu.com/ubuntu jammy/universe amd64 traceroute amd64 1:2.1.0-2
  Temporary failure resolving 'archive.ubuntu.com'
E: Failed to fetch http://archive.ubuntu.com/ubuntu/pool/universe/t/traceroute/traceroute_2.1.0-2_amd64.deb  Temporary failure resolving 'archive.ubuntu.com'
E: Unable to fetch some archives, maybe run apt-get update or try with --fix-missing?
root@office1Server:~#
root@office1Server:~#
root@office1Server:~# cd /etc/netplan/
root@office1Server:/etc/netplan# ls
50-vagrant.yaml  60-nat-static.yaml
root@office1Server:/etc/netplan# nano 50-vagrant.yaml
root@office1Server:/etc/netplan# netplan try
/etc/netplan/50-vagrant.yaml:12:19: Error in network definition: expected mapping (check indentation)
      nameservers:
                  ^
root@office1Server:/etc/netplan# nano 50-vagrant.yaml
root@office1Server:/etc/netplan# netplan try
Do you want to keep these settings?


Press ENTER before the timeout to accept the new configuration


Changes will revert in 116 seconds
Configuration accepted.
root@office1Server:/etc/netplan# ping mail.ru
PING mail.ru (90.156.232.4) 56(84) bytes of data.
64 bytes from mail.ru (90.156.232.4): icmp_seq=1 ttl=58 time=93.9 ms
^C
--- mail.ru ping statistics ---
2 packets transmitted, 1 received, 50% packet loss, time 1001ms
rtt min/avg/max/mdev = 93.896/93.896/93.896/0.000 ms
root@office1Server:/etc/netplan# apt install traceroute
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following NEW packages will be installed:
  traceroute
0 upgraded, 1 newly installed, 0 to remove and 294 not upgraded.
Need to get 45.4 kB of archives.
After this operation, 152 kB of additional disk space will be used.
Get:1 http://archive.ubuntu.com/ubuntu jammy/universe amd64 traceroute amd64 1:2.1.0-2 [45.4 kB]
Fetched 45.4 kB in 1s (65.9 kB/s)
Selecting previously unselected package traceroute.
(Reading database ... 93474 files and directories currently installed.)
Preparing to unpack .../traceroute_1%3a2.1.0-2_amd64.deb ...
Unpacking traceroute (1:2.1.0-2) ...
Setting up traceroute (1:2.1.0-2) ...
update-alternatives: using /usr/bin/traceroute.db to provide /usr/bin/traceroute (traceroute) in auto mode
update-alternatives: using /usr/bin/traceroute6.db to provide /usr/bin/traceroute6 (traceroute6) in auto mode
update-alternatives: using /usr/bin/lft.db to provide /usr/bin/lft (lft) in auto mode
update-alternatives: using /usr/bin/traceproto.db to provide /usr/bin/traceproto (traceproto) in auto mode
update-alternatives: using /usr/sbin/tcptraceroute.db to provide /usr/sbin/tcptraceroute (tcptraceroute) in auto mode
Processing triggers for man-db (2.10.2-1) ...
Scanning processes...
Scanning linux images...

Running kernel seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
root@office1Server:/etc/netplan#
root@office1Server:/etc/netplan#
root@office1Server:/etc/netplan# traceroute 8.8.8.8
traceroute to 8.8.8.8 (8.8.8.8), 30 hops max, 60 byte packets
 1  _gateway (192.168.2.129)  0.351 ms  0.382 ms  0.316 ms
 2  192.168.255.9 (192.168.255.9)  0.664 ms  0.639 ms  0.821 ms
 3  192.168.255.1 (192.168.255.1)  1.705 ms  1.596 ms  1.568 ms
 4  10.0.2.2 (10.0.2.2)  2.207 ms  2.443 ms  2.364 ms
 5  10.0.2.2 (10.0.2.2)  3.253 ms  3.110 ms  3.083 ms
root@office1Server:/etc/netplan#
```
**office2Router**

```

vagrant@office2Router:~$ sudo -i
root@office2Router:~#
root@office2Router:~#
root@office2Router:~# ping 8.8.8.8
ping: connect: Network is unreachable
root@office2Router:~#
root@office2Router:~# cd /etc/netplan
root@office2Router:/etc/netplan# ls
50-vagrant.yaml  60-nat-static.yaml
root@office2Router:/etc/netplan# ip r
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15
192.168.1.0/25 dev enp0s9 proto kernel scope link src 192.168.1.1
192.168.1.128/26 dev enp0s10 proto kernel scope link src 192.168.1.129
192.168.1.192/26 dev enp0s16 proto kernel scope link src 192.168.1.193
192.168.57.0/24 dev enp0s19 proto kernel scope link src 192.168.57.30
192.168.255.4/30 dev enp0s8 proto kernel scope link src 192.168.255.6
root@office2Router:/etc/netplan# nano 50-vagrant.yaml
root@office2Router:/etc/netplan# netplan apply
root@office2Router:/etc/netplan# ip r
default via 192.168.255.5 dev enp0s8 proto static
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15
192.168.1.0/25 dev enp0s9 proto kernel scope link src 192.168.1.1
192.168.1.128/26 dev enp0s10 proto kernel scope link src 192.168.1.129
192.168.1.192/26 dev enp0s16 proto kernel scope link src 192.168.1.193
192.168.57.0/24 dev enp0s19 proto kernel scope link src 192.168.57.30
192.168.255.4/30 dev enp0s8 proto kernel scope link src 192.168.255.6
root@office2Router:/etc/netplan#
root@office2Router:/etc/netplan# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=60 time=53.2 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=60 time=51.6 ms
^C
--- 8.8.8.8 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 51.611/52.393/53.176/0.782 ms
root@office2Router:/etc/netplan# cat 50-vagrant.yaml
---
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      addresses:
      - 192.168.255.6/30
      routes:
      - to: default
        via: 192.168.255.5
    enp0s9:
      addresses:
      - 192.168.1.1/25
    enp0s10:
      addresses:
      - 192.168.1.129/26
    enp0s16:
      addresses:
      - 192.168.1.193/26
    enp0s19:
      addresses:
      - 192.168.57.30/24
root@office2Router:/etc/netplan#

vagrant@office2Router:/etc/netplan$ cat 50-vagrant.yaml
---
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      addresses:
      - 192.168.255.6/30
      routes:
      - to: default
        via: 192.168.255.5
    enp0s9:
      addresses:
      - 192.168.1.1/25
    enp0s10:
      addresses:
      - 192.168.1.129/26
    enp0s16:
      addresses:
      - 192.168.1.193/26
    enp0s19:
      addresses:
      - 192.168.57.30/24
vagrant@office2Router:/etc/netplan$ ping 192.168.1.2
PING 192.168.1.2 (192.168.1.2) 56(84) bytes of data.
64 bytes from 192.168.1.2: icmp_seq=1 ttl=64 time=0.347 ms
64 bytes from 192.168.1.2: icmp_seq=2 ttl=64 time=0.317 ms
^C
--- 192.168.1.2 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1007ms
rtt min/avg/max/mdev = 0.317/0.332/0.347/0.015 ms
vagrant@office2Router:/etc/netplan$ sysctl net.ipv4.ip_forward
net.ipv4.ip_forward = 0
vagrant@office2Router:/etc/netplan$ echo "net.ipv4.conf.all.forwarding = 1" >> /etc/sysctl.conf
-bash: /etc/sysctl.conf: Permission denied
vagrant@office2Router:/etc/netplan$ sudo -i
root@office2Router:~# echo "net.ipv4.conf.all.forwarding = 1" >> /etc/sysctl.conf
root@office2Router:~# sysctl -p
net.ipv4.conf.all.forwarding = 1
root@office2Router:~#
```

**office2Server**

```
vagrant@office2Server:/etc/netplan$
vagrant@office2Server:/etc/netplan$ sudo -i
root@office2Server:~# cd /etc/netplan
root@office2Server:/etc/netplan# ls
50-vagrant.yaml  60-nat-static.yaml
root@office2Server:/etc/netplan# nano 50-vagrant.yaml
root@office2Server:/etc/netplan# netplan apply
WARNING:root:Cannot call Open vSwitch: ovsdb-server.service is not running.
root@office2Server:/etc/netplan# ip r
default via 192.168.1.1 dev enp0s8 proto static
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15
192.168.1.0/25 dev enp0s8 proto kernel scope link src 192.168.1.2
192.168.57.0/24 dev enp0s19 proto kernel scope link src 192.168.57.31
root@office2Server:/etc/netplan#
root@office2Server:/etc/netplan#
root@office2Server:/etc/netplan# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=58 time=52.8 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=58 time=51.9 ms
^C
--- 8.8.8.8 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 51.938/52.388/52.838/0.450 ms
root@office2Server:/etc/netplan#

```
**Итоговые маршруты**

**inetRouter**

```
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      addresses:
      - 192.168.255.1/30
      routes:
      - to: 192.168.0.0/16
        via: 192.168.255.2
    enp0s19:
      addresses:
      - 192.168.57.10/24
```

**centralRouter**

```
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      addresses:
      - 192.168.255.2/30
      routes:
      - to: default
        via: 192.168.255.1
    enp0s9:
      addresses:
      - 192.168.0.1/28
    enp0s10:
      addresses:
      - 192.168.0.33/28
    enp0s16:
      addresses:
      - 192.168.0.65/26
    enp0s17:
      addresses:
      - 192.168.255.9/30
      routes:
      - to: 192.168.2.0/24
        via: 192.168.255.10
    enp0s18:
      addresses:
      - 192.168.255.5/30
      routes:
      - to: 192.168.1.0/24
        via: 192.168.255.6
    enp0s19:
      addresses:
      - 192.168.57.11/24
```

**centralServer**

```
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      addresses:
      - 192.168.0.2/28
      routes:
      - to: default
        via: 192.168.0.1
    enp0s19:
      addresses:
      - 192.168.57.12/24
```

**office1Router**

```
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      addresses:
      - 192.168.255.10/30
      routes:
      - to: default
        via: 192.168.255.9
    enp0s9:
      addresses:
      - 192.168.2.1/26
    enp0s10:
      addresses:
      - 192.168.2.65/26
    enp0s16:
      addresses:
      - 192.168.2.129/26
    enp0s17:
      addresses:
      - 192.168.2.193/26
    enp0s19:
      addresses:
      - 192.168.57.20/24
```

**office1Server**

```
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      addresses:
      - 192.168.2.130/26
      routes:
      - to: default
        via: 192.168.2.129
    enp0s19:
      addresses:
      - 192.168.57.21/24
```

**office2Router**

```
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      addresses:
      - 192.168.255.6/30
      routes:
      - to: default
        via: 192.168.255.5
    enp0s9:
      addresses:
      - 192.168.1.1/25
    enp0s10:
      addresses:
      - 192.168.1.129/26
    enp0s16:
      addresses:
      - 192.168.1.193/26
    enp0s19:
      addresses:
      - 192.168.57.30/24
```

**office2Server**

```
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s8:
      addresses:
      - 192.168.1.2/25
      routes:
      - to: default
        via: 192.168.1.1
    enp0s19:
      addresses:
      - 192.168.57.31/24
```

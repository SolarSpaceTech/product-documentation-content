---
id: 269
seoTitle: Дополнительные настройки безопасности, настройка фаервола
seoDescription: Дополнительные настройки безопасности — настройка фаервола. Примеры настроек для популярных фаерволов — iptables, UFW, nftables, firewalld
displayName: Дополнительные настройки безопасности
order: 5
published: true
historyName: Дополнительные настройки безопасности
historyDescription: Информация по дополнительным настройкам безопасности
category: Настройка ресурсов
categoryName: Дополнительные настройки безопасности
categoryDescription: Примеры настроек для популярных фаерволов
categoryOrder: 4
categoryIcon: https://img.solarspace.pro/docs/domain-and-ssl.svg
---

# [Дополнительные настройки безопасности](additional-security-settings)

## [Настройка фаервола](configuring-firewall)

{{if SCOPE='internal'}}

Мы рекомендуем запретить подключения к целевому серверу с любых адресов, кроме адресов Solar Space, с которых осуществляется проксирование запросов. Для этого в фаерволе создайте правила на блокировку любых запросов, кроме запросов из доверенных сетей Solar Space.

{{end-if}}

{{if SCOPE='external'}}

Рекомендуется запретить подключения к целевому серверу с любых адресов, кроме адресов проксирующей сети. Для этого в фаерволе создайте правила на блокировку любых запросов, кроме запросов из доверенных сетей.

{{end-if}}

Список сетей, которые необходимо добавить в белый список фаервола:

{{if SCOPE='internal'}}

* **93.185.164.0/25**
* **212.164.128.0/20**

{{end-if}}

{{if SCOPE='external'}}

* **93.185.164.0/25**

{{end-if}}


## [Примеры настроек для популярных фаерволов](examples-of-settings-for-popular-firewalls)

> **INFO**
>
> #### Обратите внимание
>
> Данные настройки приведены исключительно в качестве примеров. Перед их применением убедитесь, что они соответствуют требованиям вашего проекта и не приведут к сбоям в его работе

### [Пример настроек iptables](example-of-iptables-settings)

{{if SCOPE='internal'}}

```
sudo iptables -A INPUT -s 93.185.164.0/25 -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -s 212.164.128.0/20 -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -s 93.185.164.0/25 -p tcp --dport 443 -j ACCEPT
sudo iptables -A INPUT -s 212.164.128.0/20 -p tcp --dport 443 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 80 -j DROP
sudo iptables -A INPUT -p tcp --dport 443 -j DROP
```

{{end-if}}

{{if SCOPE='external'}}

```
sudo iptables -A INPUT -s 93.185.164.0/25 -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -s 93.185.164.0/25 -p tcp --dport 443 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 80 -j DROP
sudo iptables -A INPUT -p tcp --dport 443 -j DROP
```

{{end-if}}

### [Пример настроек UFW](example-of-ufm-settings)

{{if SCOPE='internal'}}

```
sudo ufw allow from 93.185.164.0/25 to any port 80 proto tcp comment "Allow HTTP SS"
sudo ufw allow from 212.164.128.0/20 to any port 80 proto tcp comment "Allow HTTP SS"
sudo ufw allow from 93.185.164.0/25 to any port 443 proto tcp comment "Allow HTTPS SS"
sudo ufw allow from 212.164.128.0/20 to any port 443 proto tcp comment "Allow HTTPS SS"
sudo ufw deny to any port 80 proto tcp comment "Deny all other HTTP traffic"
sudo ufw deny to any port 443 proto tcp comment "Deny all other HTTPS traffic"
```

{{end-if}}

{{if SCOPE='external'}}

```
sudo ufw allow from 93.185.164.0/25 to any port 80 proto tcp comment "Allow HTTP SS"
sudo ufw allow from 93.185.164.0/25 to any port 443 proto tcp comment "Allow HTTPS SS"
sudo ufw deny to any port 80 proto tcp comment "Deny all other HTTP traffic"
sudo ufw deny to any port 443 proto tcp comment "Deny all other HTTPS traffic"
```

{{end-if}}

### [Пример настроек nftables](example-of-nftables-settings)

Пример настроек для командной строки (действуют до перезагрузки операционной системы):

{{if SCOPE='internal'}}

```
sudo nft add table ip web_filter
sudo nft add chain ip web_filter input '{ type filter hook input priority 0; policy drop; }'
sudo nft add rule ip web_filter input ip saddr 93.185.164.0/25 tcp dport {80, 443} accept
sudo nft add rule ip web_filter input ip saddr 212.164.128.0/20 tcp dport {80, 443} accept
sudo nft add rule ip web_filter input tcp dport {80, 443} drop
```

{{end-if}}

{{if SCOPE='external'}}

```
sudo nft add table ip web_filter
sudo nft add chain ip web_filter input '{ type filter hook input priority 0; policy drop; sudo }'
sudo nft add rule ip web_filter input ip saddr 93.185.164.0/25 tcp dport {80, 443} accept
sudo nft add rule ip web_filter input tcp dport {80, 443} drop
```

{{end-if}}

Для постоянного применения нужно добавить следующие строки в файл `/etc/nftables.conf`:

{{if SCOPE='internal'}}

```
table ip web_filter {
    chain input {
        type filter hook input priority 0; policy drop;
        ip saddr 93.185.164.0/25 tcp dport { 80, 443 } accept
        ip saddr 212.164.128.0/20 tcp dport { 80, 443 } accept
    }
}
```

{{end-if}}

{{if SCOPE='external'}}

```
table ip web_filter {
    chain input {
        type filter hook input priority 0; policy drop;
        ip saddr 93.185.164.0/25 tcp dport { 80, 443 } accept
    }
}
```

{{end-if}}

### [Пример настроек firewalld](example-of-firewalld-settings)

{{if SCOPE='internal'}}

```
firewall-cmd --permanent --new-zone=ss
firewall-cmd --permanent --zone=ss --add-port=80/tcp
firewall-cmd --permanent --zone=ss --add-port=443/tcp
firewall-cmd --permanent --zone=ss --add-source=93.185.164.0/25
firewall-cmd --permanent --zone=ss --add-source=212.164.128.0/20
firewall-cmd --reload
```

{{end-if}}

{{if SCOPE='external'}}

```
firewall-cmd --permanent --new-zone=ss
firewall-cmd --permanent --zone=ss --add-port=80/tcp
firewall-cmd --permanent --zone=ss --add-port=443/tcp
firewall-cmd --permanent --zone=ss --add-source=93.185.164.0/25
firewall-cmd --reload
```

{{end-if}}

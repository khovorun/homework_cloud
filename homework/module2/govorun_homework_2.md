# Домашнє завдання 2

**Студент:** Говорун Ксенія

Команди виконано в Ubuntu через WSL2 на Windows 11.

## Завдання 1

Перед перевіркою запущено локальний веб-сервер: `python3 -m http.server 8080`.

```bash
ss -tuln
```

```text
Netid State  Recv-Q Send-Q  Local Address:Port Peer Address:PortProcess
udp   UNCONN 0      0          127.0.0.54:53        0.0.0.0:*
udp   UNCONN 0      0       127.0.0.53%lo:53        0.0.0.0:*
udp   UNCONN 0      0      10.255.255.254:53        0.0.0.0:*
udp   UNCONN 0      0           127.0.0.1:323       0.0.0.0:*
udp   UNCONN 0      0               [::1]:323          [::]:*
tcp   LISTEN 0      4096    127.0.0.53%lo:53        0.0.0.0:*
tcp   LISTEN 0      1000   10.255.255.254:53        0.0.0.0:*
tcp   LISTEN 0      5             0.0.0.0:8080      0.0.0.0:*
tcp   LISTEN 0      4096       127.0.0.54:53        0.0.0.0:*
tcp   LISTEN 0      4096          0.0.0.0:22        0.0.0.0:*
tcp   LISTEN 0      4096             [::]:22           [::]:*
```

- TCP порт 22 → SSH, стан LISTEN
- TCP порт 8080 → веб-сервер Python, стан LISTEN
- TCP порт 53 → локальний DNS, стан LISTEN
- UDP порт 323 → синхронізація часу (chrony), стан UNCONN

У UDP немає стану LISTEN, бо він не встановлює з'єднання. Тому `ss` показує UNCONN.

## Завдання 2

Команду виконано від root, бо звичайному користувачу видно не всі процеси.

```bash
ss -tulpn
```

```text
Netid State  Recv-Q Send-Q  Local Address:Port Peer Address:PortProcess
udp   UNCONN 0      0          127.0.0.54:53        0.0.0.0:*    users:(("systemd-resolve",pid=142,fd=16))
udp   UNCONN 0      0       127.0.0.53%lo:53        0.0.0.0:*    users:(("systemd-resolve",pid=142,fd=14))
udp   UNCONN 0      0      10.255.255.254:53        0.0.0.0:*
udp   UNCONN 0      0           127.0.0.1:323       0.0.0.0:*
udp   UNCONN 0      0               [::1]:323          [::]:*
tcp   LISTEN 0      4096    127.0.0.53%lo:53        0.0.0.0:*    users:(("systemd-resolve",pid=142,fd=15))
tcp   LISTEN 0      5             0.0.0.0:8080      0.0.0.0:*    users:(("python3",pid=437,fd=3))
tcp   LISTEN 0      4096       127.0.0.54:53        0.0.0.0:*    users:(("systemd-resolve",pid=142,fd=17))
tcp   LISTEN 0      4096          0.0.0.0:22        0.0.0.0:*    users:(("systemd",pid=1,fd=66))
tcp   LISTEN 0      1000   10.255.255.254:53        0.0.0.0:*
tcp   LISTEN 0      4096             [::]:22           [::]:*    users:(("systemd",pid=1,fd=67))
```

- Процес: python3, PID: 437, порт: 8080 (веб-сервер)
- Процес: systemd-resolve, PID: 142, порт: 53 (локальний DNS)
- Процес: systemd, PID: 1, порт: 22 (тримає порт для SSH)

## Завдання 3

```bash
nc -vz google.com 80
```

```text
Connection to google.com (192.178.183.100) 80 port [tcp/http] succeeded!
```

- Тип з'єднання: TCP
- Порт: 80 (HTTP)
- Результат: з'єднання встановлено

## Завдання 4

```bash
nc -vz 8.8.8.8 53
```

```text
Connection to 8.8.8.8 53 port [tcp/domain] succeeded!
```

```bash
nc -u -vz 8.8.8.8 53
```

```text
Connection to 8.8.8.8 53 port [udp/domain] succeeded!
```

Додаткова перевірка на порту 9999:

```bash
nc -vz -w 5 8.8.8.8 9999
```

```text
nc: connect to 8.8.8.8 port 9999 (tcp) timed out: Operation now in progress
```

```bash
nc -u -vz 8.8.8.8 9999
```

```text
Connection to 8.8.8.8 9999 port [udp/*] succeeded!
```

**Різниця:** TCP спочатку встановлює з'єднання і чекає на відповідь сервера. На порту 53 сервер відповів, тому з'єднання є, а на порту 9999 відповіді не було, тому вийшов timeout. UDP з'єднання не встановлює, а просто відправляє пакет. Тому `nc` написав succeeded для обох портів, хоча це не доводить, що порт 9999 відкритий.

## Завдання 5

```bash
nslookup github.com
```

```text
Server:		10.255.255.254
Address:	10.255.255.254#53

Non-authoritative answer:
Name:	github.com
Address: 140.82.121.3
Name:	github.com
Address: 64:ff9b::8c52:7903
```

- Домен: github.com
- IP: 140.82.121.3 (IPv4), 64:ff9b::8c52:7903 (IPv6)
- DNS-сервер: 10.255.255.254 (адреса DNS у WSL)

# Домашнє завдання 1

**Студент:** Говорун Ксенія

Команди виконувала в Ubuntu через WSL2 на Windows 11.

## Завдання 1

```bash
ip a
```

```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet 10.255.255.254/32 brd 10.255.255.254 scope global lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:15:5d:82:2a:52 brd ff:ff:ff:ff:ff:ff
    inet 172.28.200.63/20 brd 172.28.207.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::215:5dff:fe82:2a52/64 scope link
       valid_lft forever preferred_lft forever
```

- **Інтерфейс:** `eth0` (він у стані UP). `lo` — це loopback, тобто зв'язок комп'ютера із самим собою.
- **Тип підключення:** Ethernet (`eth`). Але це віртуальна мережа WSL, а сам ноутбук підключений до інтернету через Wi-Fi.
- **MAC-адреса:** `00:15:5d:82:2a:52`, це 2 рівень OSI (канальний).
- **IP-адреса:** `172.28.200.63`, це 3 рівень OSI (мережевий).
- **Маска:** `/20` = `255.255.240.0`, теж 3 рівень OSI.
- **Gateway:** `172.28.192.1`. У `ip a` його немає, я взяла його з `ip r` (рядок `default via`).
- **Broadcast:** `172.28.207.255` (після `brd`).
- **Hosts:** на хости залишається 32 − 20 = 12 біт, 2¹² = 4096. Мінус адреса мережі і broadcast, тому виходить **4094** хости.

## Завдання 2

```bash
ip r
```

```text
default via 172.28.192.1 dev eth0 proto kernel
172.28.192.0/20 dev eth0 proto kernel scope link src 172.28.200.63
```

Перший рядок — маршрут за замовчуванням: все, що йде в інтернет, відправляється через шлюз `172.28.192.1`. Другий рядок — моя локальна підмережа, до неї пакети йдуть напряму.

**Протокол:** у мене `proto kernel`, а не `proto dhcp`. Так вийшло, тому що в WSL2 адресу видає сам Windows під час запуску Linux, а не DHCP-сервер. На звичайному Linux, підключеному до роутера, тут було б `proto dhcp`, тобто IP-адресу видав роутер через DHCP. Мій ноутбук у Windows отримав свою адресу `192.168.0.165` саме через DHCP від роутера.

## Завдання 3

```bash
curl ifconfig.io
```

```text
84.225.78.127
```

Локальна адреса `172.28.200.63` і публічна `84.225.78.127` різні.

Локальна адреса приватна, вона працює тільки всередині моєї мережі, і в інтернеті її не видно. В інтернет я виходжу через домашній роутер, у нього є публічна адреса від провайдера. Роутер робить NAT: замінює мою приватну адресу на свою публічну, тому сайт ifconfig.io бачить адресу роутера, а не мою. У мене через WSL адреса замінюється навіть двічі: спочатку Windows, потім роутер. Всі пристрої вдома виходять в інтернет з однією і тією самою публічною адресою.

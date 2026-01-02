# 4. Сеть

## Основная информация
\`\`\`bash
ip a                   # IP-адреса и интерфейсы (аналог ifconfig)
ip route               # Таблица маршрутизации
ss -tuln               # Слушающие порты (современная замена netstat)
ss -pan                # Все соединения с PID и программами
\`\`\`

## Диагностика
\`\`\`bash
ping -c 4 ya.ru        # Проверка доступности
traceroute ya.ru       # Путь до хоста
mtr ya.ru              # Комбинация ping + traceroute
nslookup ya.ru         # DNS-запрос (устаревший, но простой)
dig ya.ru              # Современный DNS-инструмент
\`\`\`

## Проверка портов
\`\`\`bash
nc -zv ya.ru 443       # Проверить доступность порта (netcat)
telnet ya.ru 443       # Альтернатива (если установлен)
\`\`\`

## Настройка (временная)
\`\`\`bash
ip addr add 192.168.1.100/24 dev eth0  # Добавить IP
ip link set eth0 up    # Поднять интерфейс
\`\`\`

## Фаервол (примеры)
\`\`\`bash
# Для ufw (Ubuntu):
ufw allow 22/tcp
ufw enable

# Для firewalld (RHEL):
firewall-cmd --add-port=22/tcp --permanent
firewall-cmd --reload
\`\`\`

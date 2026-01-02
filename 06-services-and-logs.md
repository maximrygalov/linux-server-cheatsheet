# 6. Службы и логи

## Управление службами (systemd)
\`\`\`bash
systemctl start nginx
systemctl stop nginx
systemctl restart nginx
systemctl reload nginx
systemctl status nginx
systemctl enable nginx    # Автозапуск при старте
systemctl disable nginx
systemctl is-active nginx
systemctl is-enabled nginx
\`\`\`

## Просмотр логов
\`\`\`bash
journalctl -u nginx               # Логи конкретной службы
journalctl -u nginx --since "1 hour ago"
journalctl -f                     # Следить в реальном времени
journalctl --boot                 # Логи текущей загрузки
\`\`\`

## Традиционные логи (если не journal)
\`\`\`bash
tail -f /var/log/syslog           # Ubuntu/Debian
tail -f /var/log/messages         # RHEL/CentOS
tail -f /var/log/nginx/access.log # Пример лога приложения
\`\`\`

## Поиск по логам
\`\`\`bash
grep "ERROR" /var/log/syslog
zgrep "error" /var/log/syslog*    # И в сжатых .gz
\`\`\`

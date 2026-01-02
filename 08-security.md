# 8. Безопасность

## SSH
\`\`\`bash
# Отключить вход по паролю (в /etc/ssh/sshd_config):
PasswordAuthentication no
PermitRootLogin no

# Перезапустить SSH:
systemctl reload sshd

# Копирование ключа:
ssh-copy-id user@server
\`\`\`

## Фаервол
\`\`\`bash
# Ubuntu (ufw):
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp
ufw enable

# RHEL (firewalld):
firewall-cmd --permanent --add-service=ssh
firewall-cmd --reload
\`\`\`

## Fail2ban (защита от брутфорса)
\`\`\`bash
apt install fail2ban        # Ubuntu
dnf install fail2ban        # RHEL
systemctl enable --now fail2ban
\`\`\`

## Проверка открытых портов
\`\`\`bash
ss -tulnp   # Показать только прослушивающие порты с PID
\`\`\`

## Обновления безопасности
\`\`\`bash
# Ubuntu:
apt list --upgradable
unattended-upgrades   # Автообновления безопасности (настроить)

# RHEL:
dnf --security update --dry-run
dnf --security update
\`\`\`

## Аудит (базово)
\`\`\`bash
lastlog          # Последние входы всех пользователей
last             # История сессий
who -a           # Детали текущих сессий
\`\`\`

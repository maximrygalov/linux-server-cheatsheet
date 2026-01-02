# 7. Установка пакетов

## Ubuntu / Debian (APT)
\`\`\`bash
apt update
apt upgrade
apt install package
apt remove package
apt autoremove
apt list --installed
apt search keyword
dpkg -l | grep package   # Альтернатива
\`\`\`

## RHEL / Rocky / AlmaLinux (DNF/YUM)
\`\`\`bash
dnf update
dnf install package
dnf remove package
dnf list installed
dnf search keyword
yum list installed | grep package   # Для старых систем
\`\`\`

## Установка из .deb / .rpm
\`\`\`bash
# Debian/Ubuntu:
sudo dpkg -i package.deb
sudo apt install -f   # Исправить зависимости

# RHEL/Rocky:
sudo rpm -ivh package.rpm
sudo dnf install ./package.rpm   # Лучше — автоматически подтянет зависимости
\`\`\`

## История установок
\`\`\`bash
# Ubuntu:
cat /var/log/apt/history.log

# RHEL:
dnf history
\`\`\`

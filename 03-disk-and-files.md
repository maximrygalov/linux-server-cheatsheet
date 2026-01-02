# 3. Файлы и диски

## Работа с файлами и каталогами
\`\`\`bash
ls -laR /path          # Подробный рекурсивный список
find /path -name "*.log" -mtime +7  # Найти логи старше 7 дней
du -sh /path/*         # Размер подкаталогов (человекочитаемо)
du -h --max-depth=1 /path  # Альтернатива
\`\`\`

## Монтирование и файловые системы
\`\`\`bash
mount                  # Список смонтированных ФС
df -T                  # Типы файловых систем
lsblk -f               # Диски, разделы и ФС
mount /dev/sdb1 /mnt/data  # Вручную смонтировать
umount /mnt/data       # Размонтировать
\`\`\`

## Проверка и ремонт дисков
\`\`\`bash
fsck /dev/sdb1         # Проверка ФС (только на размонтированном!)
badblocks -v /dev/sdb  # Поиск битых блоков (осторожно!)
smartctl -a /dev/sda   # SMART-статус диска (установить: smartmontools)
\`\`\`

## Управление swap
\`\`\`bash
swapon --show          # Текущий swap
free -h                # Видно и RAM, и swap
swapon /swapfile       # Включить swap-файл
swapoff /swapfile      # Выключить
\`\`\`

## Архивы
\`\`\`bash
tar -czf archive.tar.gz /path   # Создать gz-архив
tar -xzf archive.tar.gz         # Распаковать
gzip file                       # Сжать в file.gz
gunzip file.gz                  # Распаковать
\`\`\`

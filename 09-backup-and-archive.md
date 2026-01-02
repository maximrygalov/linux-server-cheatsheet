# 9. Резервное копирование

## Локальное копирование
\`\`\`bash
rsync -avz /source/ /dest/          # Синхронизация (сохраняет права, время)
rsync -avz --delete /source/ /dest/ # + удаление лишнего в dest
\`\`\`

## Удалённое копирование
\`\`\`bash
rsync -avz /local/ user@remote:/remote/
rsync -avz -e ssh /local/ user@remote:/remote/
\`\`\`

## Архивирование с датой
\`\`\`bash
tar -czf backup-$(date +%F).tar.gz /data
\`\`\`

## Планирование бэкапа (через cron)
\`\`\`bash
# Редактировать cron текущего пользователя:
crontab -e

# Пример: ежедневно в 2:00
0 2 * * * /usr/bin/rsync -a /home/ /backup/home/
\`\`\`

## Восстановление
\`\`\`bash
tar -xzf backup-2026-01-01.tar.gz -C /restore/
rsync -avz /backup/ /restore/
\`\`\`

## Проверка целостности
\`\`\`bash
md5sum important-file > checksums.md5
md5sum -c checksums.md5   # Проверить
\`\`\`

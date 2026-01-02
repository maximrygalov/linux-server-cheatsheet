# 5. Пользователи и права

## Управление пользователями
\`\`\`bash
useradd -m -s /bin/bash username    # Создать пользователя с домашней папкой
passwd username                     # Установить пароль
usermod -aG sudo username           # Добавить в группу sudo (Ubuntu)
usermod -aG wheel username          # Добавить в группу wheel (RHEL)
userdel -r username                 # Удалить пользователя и его домашнюю папку
\`\`\`

## Права доступа
\`\`\`bash
ls -l /path                        # Посмотреть права
chmod 600 file                     # Владелец: чтение+запись
chmod 755 script.sh                # Владелец: rwx, остальные: rx
chmod -R 644 /dir                  # Рекурсивно
chown user:group file              # Сменить владельца
chown -R user:group /dir           # Рекурсивно
\`\`\`

## Специальные права
\`\`\`bash
chmod u+s /usr/bin/passwd          # setuid — запуск от владельца
chmod g+s /shared/dir              # setgid — новые файлы наследуют группу
\`\`\`

## Проверка активных сессий
\`\`\`bash
who                    # Кто сейчас вошёл
w                      # То же + запущенные процессы
last                   # История входов
id username            # Группы пользователя
\`\`\`

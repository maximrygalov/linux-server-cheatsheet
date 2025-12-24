# 1. Информация о системе

## Операционная система
```bash
lsb_release -a
cat /etc/os-release
```
```
## CPU
```bash
lscpu | grep "Модель\|Ядер\|Потоков"
```
```
## Память(RAM)
```bash
free -h
```
```
## Диски
```bash
df -h
lsblk
```
```
## Время и часовой пояс
```bash
timedatectl
```
```


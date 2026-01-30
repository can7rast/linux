# Установка и обновление системы Linux. Основы администрирования

Лабораторная работа по установке Ubuntu 20.04 Server LTS без графического интерфейса и базовой настройке системы: пользователи, сеть, службы, утилиты мониторинга и планировщик заданий.

Полный отчёт с пошаговым описанием и скриншотами: [src/report.md](src/report.md).

---

## Содержание

1. [Part 1. Установка ОС](#part-1-установка-ос)
2. [Part 2. Создание пользователя](#part-2-создание-пользователя)
3. [Part 3. Настройка сети ОС](#part-3-настройка-сети-ос)
4. [Part 4. Обновление ОС](#part-4-обновление-ос)
5. [Part 5. Использование команды sudo](#part-5-использование-команды-sudo)
6. [Part 6. Установка и настройка службы времени](#part-6-установка-и-настройка-службы-времени)
7. [Part 7. Установка и использование текстовых редакторов](#part-7-установка-и-использование-текстовых-редакторов)
8. [Part 8. Установка и базовая настройка сервиса SSHD](#part-8-установка-и-базовая-настройка-сервиса-sshd)
9. [Part 9. Установка и использование утилиты top, htop](#part-9-установка-и-использование-утилиты-top-htop)
10. [Part 10. Использование утилиты fdisk](#part-10-использование-утилиты-fdisk)
11. [Part 11. Использование утилиты df](#part-11-использование-утилиты-df)
12. [Part 12. Использование утилиты du](#part-12-использование-утилиты-du)
13. [Part 13. Установка и использование утилиты ncdu](#part-13-установка-и-использование-утилиты-ncdu)
14. [Part 14. Работа с системными журналами](#part-14-работа-с-системными-журналами)
15. [Part 15. Использование планировщика заданий CRON](#part-15-использование-планировщика-заданий-cron)

---

## Part 1. Установка ОС

Установка **Ubuntu 20.04 Server LTS** без GUI (образ в VirtualBox).

| Действие | Команда / Результат |
|----------|----------------------|
| Проверка версии ОС | `cat /etc/issue` |

![Версия Ubuntu](src/screens/1.jpg)

---

## Part 2. Создание пользователя

Создание пользователя (отличного от установочного) и добавление в группу **adm**.

| Действие | Команда |
|----------|---------|
| Создание пользователя | `sudo adduser test_user` |
| Добавление в группу adm | `sudo usermod -G adm test_user` |
| Проверка | `cat /etc/passwd \| grep test_user` |

![Создание и настройка пользователя](src/screens/2.jpg) · [3](src/screens/3.jpg) · [4](src/screens/4.jpg)

---

## Part 3. Настройка сети ОС

- Имя машины: **user-1** (`hostnamectl set-hostname user-1`)
- Временная зона: **Europe/Moscow** (`timedatectl set-timezone Europe/Moscow`)
- Сетевые интерфейсы: `ip -br link show` (lo, enp0s3)
- IP от DHCP: `dhclient -v`
- Внешний/внутренний IP шлюза: `curl -s eth0.me`, `ip route \| grep default`
- Статичная сеть: правка `/etc/netplan/01-netcfg.yaml`, затем `netplan apply`
- Проверка: `hostname -I`, `ping -c 3 1.1.1.1`, `ping -c 3 ya.ru`

![Настройка сети](src/screens/5.jpg) … [13](src/screens/13.jpg)

---

## Part 4. Обновление ОС

Обновление пакетов до актуальных версий:

```bash
sudo apt update
sudo apt full-upgrade
sudo apt autoremove
```

![Обновление пакетов](src/screens/14.jpg)

---

## Part 5. Использование команды sudo

Пользователю **test_user** разрешено выполнять `sudo` через группу **sudo**:

- `sudo usermod -aG sudo test_user`
- Проверка: вход как `test_user` и выполнение `sudo hostnamectl set-hostname hostname_from_test_user`

![Проверка sudo](src/screens/15.jpg)

---

## Part 6. Установка и настройка службы времени

Включена автоматическая синхронизация времени:

```bash
sudo systemctl enable --now systemd-timesyncd
timedatectl show | grep NTPS
```

![Служба времени](src/screens/16.jpg) · [17](src/screens/17.jpg)

---

## Part 7. Установка и использование текстовых редакторов

Установлены **VIM**, **MCEDIT** (mc), **Joe**. Выполнено:

- Создание файлов `test_vim.txt`, `test_mcedit.txt`, `test_joe.txt` с никнеймом и сохранение.
- Редактирование с заменой на «21 School 21» и выход **без** сохранения.
- Поиск и замена слова в каждом редакторе (в т.ч. VIM: `/слово`, `%s/старое/новое/g`).

![Редакторы VIM, MCEDIT, Joe](src/screens/18.jpg) … [28](src/screens/28.jpg)

---

## Part 8. Установка и базовая настройка сервиса SSHD

- Установка: `sudo apt install openssh-server -y`
- Автозапуск: `sudo systemctl enable --now sshd`
- Порт **2022**: правка `Port 2022` в `/etc/ssh/sshd_config`, `ufw allow 2022/tcp`, перезапуск sshd
- Проверка процесса: `ps -ef | grep sshd`
- Прослушивание порта: `netstat -tan`

![SSHD](src/screens/29.jpg) … [34](src/screens/34.jpg)

---

## Part 9. Установка и использование утилиты top, htop

**top** — в отчёте зафиксированы: uptime, число пользователей, load average, число процессов, загрузка CPU и памяти, PID процессов с максимальной памятью и CPU.

**htop** — скрины: сортировка по PID, PERCENT_CPU, PERCENT_MEM, TIME; фильтр по `sshd`; поиск `syslog`; добавление вывода hostname, clock, uptime (F2).

![top и htop](src/screens/35.jpg) … [51](src/screens/51.jpg)

---

## Part 10. Использование утилиты fdisk

- Вывод дисков и разделов: `sudo fdisk -l`
- В отчёте: имя жёсткого диска, размер, количество секторов
- Размер swap: `free -h`

![fdisk и swap](src/screens/52.jpg) … [56](src/screens/56.jpg)

---

## Part 11. Использование утилиты df

- **df** / **df -h**: размер раздела `/`, занято/свободно, процент использования; единица измерения (КБ).
- **df -Th**: то же для `/` + тип файловой системы (например, ext4).

![df](src/screens/57.jpg) … [67](src/screens/67.jpg)

---

## Part 12. Использование утилиты du

Размер каталогов в байтах и в человекочитаемом виде:

- `sudo du -sh /home`, `sudo du -sh /var`, `sudo du -sh /var/log`
- `sudo du -sb` для байтов
- Размер каждого элемента: `sudo du -b /var/log/*`

![du](src/screens/68.jpg) … [73](src/screens/73.jpg)

---

## Part 13. Установка и использование утилиты ncdu

- Установка: `sudo apt install ncdu`
- Размеры каталогов: `sudo ncdu /home`, `sudo ncdu /var`, `sudo ncdu /var/log` — сопоставлены с результатами **du**.

![ncdu](src/screens/74.jpg) … [76](src/screens/76.jpg)

---

## Part 14. Работа с системными журналами

- Просмотр: `/var/log/dmesg`, `/var/log/syslog`, `/var/log/auth.log`
- В отчёте: время последней успешной авторизации, пользователь, метод входа
- Перезапуск SSHD: `sudo systemctl restart sshd` — запись о рестарте в логах (grep по ssh/syslog/auth.log)

![Журналы и рестарт SSHD](src/screens/77.jpg) … [81](src/screens/81.jpg)

---

## Part 15. Использование планировщика заданий CRON

- Задание: `uptime` каждые 2 минуты: `*/2 * * * * uptime >> /var/log/uptime.log` (через `crontab -e`)
- Проверка в логах: `grep uptime /var/log/syslog`
- Список заданий: `crontab -l`
- Удаление заданий: `crontab -r`

![CRON](src/screens/82.jpg) … [85](src/screens/85.jpg)

---

## Структура репозитория

```
linux/
├── README.md           # этот файл
└── src/
    ├── report.md       # полный отчёт с описанием и командами
    └── screens/        # скриншоты (1.jpg … 85.jpg)
```

Подробные шаги, пояснения и все скриншоты по каждому пункту — в [src/report.md](src/report.md).

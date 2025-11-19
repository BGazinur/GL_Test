## Part 1. Установка ОС

- Версия ОС проверена командой `cat /etc/issue`.
- ![Вывод команды cat /etc/issue, подтверждающий Ubuntu 20.04.6 LTS](/img/issue.PNG)

## Part 2. Создание пользователя

- Создан пользователь `s21_user` командой `sudo adduser s21_user`.
- Пользователь добавлен в группу `adm` командой `sudo usermod -aG adm s21_user`.
- ![Вывод команд создания пользователя и проверки через /etc/passwd](/img/add_user.PNG)

## Part 3. Настройка сети ОС

- Hostname изменён на `user-1` командой `sudo hostnamectl set-hostname user-1`.
- ![Вывод команды hostname после изменения](/img/hostname.PNG)
- Установлена временная зона `Asia/Yekaterinburg` командой `sudo timedatectl set-timezone "Asia/Yekaterinburg"`.
- ![Вывод timedatectl с установленной временной зоной](/img/timezone.PNG)
- Сетевые интерфейсы выведены командой `ip a`.
- ![Вывод ip a с интерфейсами enp0s3 и lo](/img/ipadress.PNG)
- Интерфейс `lo` — это loopback-интерфейс, используемый для локальных соединений с самим собой (IP 127.0.0.1).
- IP-адрес получен от DHCP-сервера (команда `hostname -I`).
- DHCP (Dynamic Host Configuration Protocol) — протокол автоматической настройки сетевых параметров (IP, шлюз, DNS).
- Внутренний IP шлюза определён командой `ip route show default`, внешний IP — через `curl ifconfig.me`.
- ![Вывод ip route и curl ifconfig.me](/img/gatewayDNS.PNG)
- Настроены статические сетевые параметры (DNS: 1.1.1.1, 8.8.8.8) в файле `/etc/netplan/00-installer-config.yaml`.
- ![Содержимое файла netplan с настройками DNS](/img/dnsyaml.PNG)
- Применены настройки (`sudo netplan apply`) и выполнена перезагрузка.
- Успешно выполнены пинги до `1.1.1.1` и `ya.ru` с 0% потерь.
- ![Результат ping до 1.1.1.1 и ya.ru](/img/ping.PNG)

## Part 4. Обновление ОС

- Система обновлена командами `sudo apt update && sudo apt upgrade -y`.
- Повторный запуск `sudo apt update` показал отсутствие обновлений.
- ![Вывод apt update с сообщением "All packages are up to date"](/img/update.PNG)

## Part 5. Использование команды sudo

- Команда `sudo` позволяет выполнять команды с правами суперпользователя (root).
- Пользователь `s21_user` добавлен в группу `sudo`: `sudo usermod -aG sudo s21_user`.
- От имени `s21_user` изменён hostname на `user-2` с использованием `sudo`.
- ![Вывод hostname после изменения от имени s21_user](/img/sudo.PNG)

## Part 6. Установка и настройка службы времени

- Включена автоматическая синхронизация времени: `sudo timedatectl set-ntp on`.
- Проверено текущее время и статус NTP: `timedatectl`, `timedatectl show | grep NTPSynchronized`.
- В выводе присутствует `NTPSynchronized=yes`.
- ![Вывод timedatectl и timedatectl show с NTPSynchronized=yes](/img/autotime.PNG)

## Part 7. Установка и использование текстовых редакторов

- Установлены редакторы: `sudo apt install vim nano mcedit -y`.
- В каждом редакторе создан файл с никнеймом и сохранён:
  - **VIM**: файл `test_VIM.txt`, выход с сохранением — команда `:wq`.
  - ![Содержимое test_VIM.txt перед закрытием в VIM](/img/vim.PNG)
  - **Nano**: файл `test_nano.txt`, сохранение — `Ctrl+O`, выход — `Ctrl+X`.
  - ![Содержимое test_nano.txt перед закрытием в Nano](/img/nano.PNG)
  - **MCEDIT**: файл `test_mcedit.txt`, сохранение — `F2`, выход — `F10`.
  - ![Содержимое test_mcedit.txt перед закрытием в MCEDIT](/img/mcedit.PNG)
- В каждом редакторе файл отредактирован (заменён ник на «21 School 21») и закрыт **без сохранения**:
  - VIM: `:q!`
  - Nano: `Ctrl+X`, затем `N`
  - MCEDIT: `F10`, выбрать «No»
- В каждом редакторе выполнена замена слова:
  - VIM: команда `:%s/School/21/g`
    - ![Результат замены в VIM](/img/Vreplace.PNG)
    - ![Команда замены в VIM](/img/VCommandr.PNG)
  - Nano: поиск — `Ctrl+\`, затем указание старого и нового слова
    - ![Окно поиска и замены в Nano](/img/nanofind.PNG)
  - MCEDIT: поиск — `F7`, замена — `F4`
    - ![Поиск слова в MCEDIT](/img/mceditfind.PNG)
    - ![Замена слова в MCEDIT](/img/mceditreplace.PNG)

## Part 8. Установка и базовая настройка сервиса SSHD

- Установлен и включён SSH-сервер: `sudo apt install openssh-server -y`, `sudo systemctl enable ssh`.
- Порт изменён на `2022` в файле `/etc/ssh/sshd_config`.
- ![Настройка порта 2022 в sshd_config](/img/sshport.PNG)
- Наличие процесса `sshd` подтверждено командой `ps aux | grep sshd`.
  - Ключи `ps aux`:
    - `a` — процессы всех пользователей,
    - `u` — формат с информацией о пользователе и ресурсах,
    - `x` — включая процессы без терминала (демоны).
- ![Вывод ps aux с процессом sshd](/img/psaux.PNG)
- ![Результат фильтрации через grep sshd](/img/grepssh.PNG)
- После перезагрузки проверено, что служба слушает порт 2022: `netstat -tan | grep 2022`.
  - Ключи `netstat -tan`:
    - `-t` — TCP-соединения,
    - `-a` — все сокеты,
    - `-n` — числовой формат.
  - Столбцы: Proto, Recv-Q, Send-Q, Local Address, Foreign Address, State.
  - `0.0.0.0` означает прослушивание на всех сетевых интерфейсах.
- ![Вывод netstat -tan с портом 2022 в состоянии LISTEN](/img/netstat.PNG)

## Part 9. Установка и использование утилит top, htop

- Установлен `htop`: `sudo apt install htop -y`.
- Из вывода `top` определены:
  - Uptime: 1:45
  - Авторизованные пользователи: 1 user
  - Средняя загрузка: 0.00, 0.00, 0.00
  - Всего процессов: 105 total
  - Загрузка CPU: 0.0% us, 0.0% sy, 100% id
  - Память: 1971.3 MiB total, 160.9 MiB used
  - PID процесса с наибольшим потреблением памяти: 688 (snapd)
  - PID процесса с наибольшим потреблением CPU: 1907 (top)
- ![Общий вывод top](/img/top.PNG)
- ![top, отсортированный по памяти (M)](/img/topmem.PNG)
- ![top, отсортированный по CPU (P)](/img/topcpu.PNG)
- В `htop`:
  - Выполнена сортировка по PID, PERCENT_CPU, PERCENT_MEM, TIME (клавиша F6).
  - ![htop с сортировкой по CPU](/img/ftopsort.PNG)
  - Применён фильтр для `sshd` (F4 → sshd).
  - ![htop с фильтром sshd](/img/ftopsshd.PNG)
  - Найден процесс `syslog` через поиск (F3 → syslog).
  - ![htop с выделенным процессом syslog](/img/ftopsyslog.PNG)
  - Включены дополнительные поля: hostname, clock, uptime (F2 → Display options).
  - ![htop с включённой панелью информации](/img/ftopadv.PNG)

## Part 10. Использование утилиты fdisk

- Выполнена команда `sudo fdisk -l`.
- Для диска определены:
  - Название: `/dev/sda`
  - Размер: 25 GiB
  - Количество секторов: 52428800
  - Размер swap: 2 GiB (раздел `/dev/sda2`)
- ![Вывод fdisk -l с информацией о диске и swap-разделе](/img/fdisk.PNG)

## Part 11. Использование утилиты df

- Выполнена команда `df`:
  - Размер корневого раздела (`/`): 11758760 КБ
  - Занято: 4945516 КБ
  - Свободно: 6194136 КБ
  - Использование: 45%
  - Единица измерения: килобайты (1K-blocks)
- Выполнена команда `df -Th`:
  - Размер: 12G
  - Занято: 4.8G
  - Свободно: 6G
  - Использование: 45%
  - Тип файловой системы: ext4
- ![Вывод df](/img/df.PNG)
- ![Вывод df -Th](/img/dfth.PNG)

## Part 12. Использование утилиты du

- Размер каталогов в байтах: `sudo du -sb /home /var /var/log`
- Размер каталогов в человекочитаемом виде: `sudo du -sh /home /var /var/log`
- ![Вывод du -sb и du -sh для /home, /var, /var/log](/img/du.PNG)
- Размер каждого элемента в `/var/log`: `sudo du -h /var/log/*`
- ![Вывод du -h для содержимого /var/log](/img/dusb.PNG)

## Part 13. Установка и использование утилиты ncdu

- Установлена утилита: `sudo apt install ncdu -y`
- Проанализированы каталоги:
  - `sudo ncdu /home`
  - `sudo ncdu /var`
  - `sudo ncdu /var/log`
- Размеры совпадают с данными из Part 12.
- ![Интерфейс ncdu для /home](/img/ncduhome.PNG)
- ![Интерфейс ncdu для /var/log](/img/ncduvarlog.PNG)

## Part 14. Работа с системными журналами

- Просмотрены логи: `/var/log/dmesg`, `/var/log/syslog`, `/var/log/auth.log`.
- Последняя успешная авторизация:
  - Время: `Nov 18 17:16:00`
  - Пользователь: `s21_user`
  - Метод входа: `password` (локальный консольный вход)
- Служба SSHd перезапущена: `sudo systemctl restart sshd`
- В логах найдена запись: `Started OpenBSD Secure Shell server`
- ![Строка успешной авторизации в auth.log](/img/auth.PNG)
- ![Сообщение о перезапуске sshd в syslog](/img/sshrestart.PNG)

## Part 15. Использование планировщика заданий CRON

- Добавлено задание: `*/2 * * * * /usr/bin/uptime`
- В журнале найдены минимум две записи о выполнении:
  - `Nov 18 21:36:01 user-2 CRON[2446]: (s21_user) CMD (/usr/bin/uptime)`
  - `Nov 18 21:38:01 user-2 CRON[2455]: (s21_user) CMD (/usr/bin/uptime)`
- Выведен список заданий: `crontab -l`
- Все задания удалены: `crontab -r`
- Подтверждено отсутствие заданий: `crontab -l` → "no crontab for s21_user"
- ![Список cron-задач до удаления](/img/crontab.PNG)
- ![Записи о выполнении в syslog](/img/crontabl.PNG)
- ![Список cron-задач после удаления](/img/crontabr.PNG)
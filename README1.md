## Part 1. Установка ОС
 - Версия Ubuntu, команда cat /etc/issue

    ![linux](/img/issue.PNG)

## Part 2. Создание пользователя
 - sudo adduser s21_user
 - sudo usermod -aG adm s21_user

    ![linux](/img/add_user.PNG)

## Part 3. Настройка сети ОС
 - hostname
 - sudo hostnamectl set-hostname user-1

    ![linux](/img/hostname.PNG)

 - timedatectl
 - sudo timedatectl set-timezone "Asia/Yekaterinburg"
 
    ![linux](/img/timezone.PNG)

 - ip a или (ifconfig)
    
    ![linux](/img/ipadress.PNG)

 lo в выводе команды ifconfig — это интерфейс обратной петли (loopback), который является виртуальным сетевым интерфейсом, используемым для связи компьютера с самим собой. Он всегда ассоциирован с IP-адресом \(127.0.0.1\) и именем хоста localhost, и используется для отладки и работы локальных приложений.

 - hostname -I или ip a show <имя сети>
 
 DHCP расшифровывается как Dynamic Host Configuration Protocol (Протокол динамической настройки узла). Это сетевой протокол, который автоматически назначает IP-адреса и другие параметры (маску подсети, шлюз по умолчанию, адреса DNS-серверов) устройствам, подключающимся к сети. Это упрощает администрирование и исключает ошибки при ручной настройке большого количества компьютеров.

 - `ip route` или `ip route show default` (Внутренний ip шлюз)
 - curl ifconfig.me (Внешний ip)

    ![linux](/img/gatewayDNS.PNG)

 - sudo nano /etc/netplan/00-installer-config.yaml

    ![linux](/img/dnsyaml.PNG)

 - sudo netplan apply
 - sudo reboot

    ![linux](/img/ping.PNG)


## Part 4.
 - sudo apt update 
 - sudo apt upgrade -y

    ![linux](/img/update.PNG)

## part 5.
sudo (SuperUser DO) — это команда в операционных системах, таких как Linux и других UNIX-подобных системах, которая позволяет выполнять команды с повышенными привилегиями, например, от имени суперпользователя (root).
 - sudo usermod -aG sudo s21_user
 - su - s21_user
 - sudo hostnamectl set-hostname user-2

    ![linux](/img/sudo.PNG)

## Part 6.
 - sudo timedatectl set-ntp on
 - timedatectl
 - timedatectl show | grep NTPSynchronized

    ![linux](/img/autotime.PNG)

## Part 7.

sudo apt install vim nano mcedit -y
vim test_VIM.txt

![linux](/img/vim.PNG)

Выход и сохранение при помощи спец клавиши ALT и команды :wq

nano test_nano.txt

![linux](/img/nano.PNG)

CTRL+o сохранение и CTRL+x выход

mcedit test_mcedit.txt

![linux](/img/mcedit.PNG)

F2 - сохранить, F10 - выйти

vim команда :q!
nano команда CTRL+x и клавиша n для выхода без сохранения
mcedit команда F10 и выбор выхода без сохранения

vim :%s/School/21/g

![linux](/img/Vreplace.PNG) 
![linux](/img/VCommandr.PNG)

nano CTRL+\ и пишем что заменить и на что

![linux](/img/nanofind.PNG)

mcedit F7 для поиска слова и F4 для замены

![linux](/img/mceditfind.PNG)
![linux](/img/mceditreplace.PNG)

## Part 8.

sudo apt install openssh-server -y
sudo systemctl enable ssh
sudo nano /etc/ssh/sshd_config 

![linux Настрока порта 2022](/img/sshport.PNG)

ps aux
Команда ps показывает текущие процессы. Ключи определяют, какие процессы и в каком виде отображать.

`a` Показать процессы всех пользователей (не только твои) 
`u` Вывести информацию в "user-oriented" формате: пользователь, CPU%, MEM%, время запуска, командная строка
`x` Показать процессы без управляющего терминала (например, демоны, такие как sshd , которые запущены системой, а не вручную в терминале )

![linux](/img/psaux.PNG)
![linux](/img/grepssh.PNG)


- ...
- Выполнена команда `netstat -tan`, вывод содержит строку:

tcp 0 0 0.0.0.0:2022 0.0.0.0:* LISTEN

- Скриншот: результат команды `netstat -tan`.
![netstat вывод](/img/netstat.PNG)
- Объяснение:
- Ключи команды:
  - `-t` — отображать только TCP-соединения,
  - `-a` — показывать все сокеты (включая слушающие),
  - `-n` — использовать числовой формат (без преобразования портов в имена).
- Столбцы вывода:
  - `Proto` — протокол,
  - `Recv-Q` / `Send-Q` — очереди данных,
  - `Local Address` — локальный IP и порт,
  - `Foreign Address` — удалённый адрес (для LISTEN — неактивен),
  - `State` — состояние соединения (LISTEN — ожидание подключений).
- `0.0.0.0` означает, что служба слушает подключения на всех сетевых интерфейсах машины.

## Part 9. Установка и использование утилит top, htop

- Установлен пакет htop: `sudo apt install htop -y`.
- Запущены утилиты `top` и `htop`.
- По выводу `top` определены следующие параметры:
  - Uptime: 1:45 
  - Авторизованные пользователи: 1 user
  - Средняя загрузка (load average): 0.00, 0.00, 0.00
  - Всего процессов: 105 total
  - Загрузка CPU: 0.0% us, 0.0% sy, 100% id
  - Память: 1971.3 MiB total, 160.9 MiB used
  ![top](/img/top.PNG)   
  - PID процесса с наибольшим потреблением памяти: 688 (snapd)
  ![top](/img/topmem.PNG)
  - PID процесса с наибольшим потреблением CPU: 1907 (top)
  ![top](/img/topcpu.PNG)
- Вывод команд htop
   - Сортировка `htop` клавиша F6
   ![htop](/img/ftopsort.PNG)
   - Фильтрация  по `sshd` клавиша F4 и нужное слово
   ![htop](/img/ftopsshd.PNG)
   - Поиск `syslog` клавиша F3
   ![htop](/img/ftopsyslog.PNG)
   - Дополнительная панель информации клавиша F2
   ![htop](/img/ftopadv.PNG)

## Part 10. Использование утилиты fdisk

- Выполнена команда: `sudo fdisk -l`.
- Получены следующие данные:
  - Название жёсткого диска: `/dev/sda`
  - Размер диска: `25 G`
  - Количество секторов: `52428800`
  - Размер swap: `2 G` (раздел `/dev/sda2`)
- Скриншот: вывод команды `sudo fdisk -l`, с выделенными строками диска и swap-раздела.
  ![fdisk вывод](/img/fdisk.PNG)

## Part 11. Использование утилиты df

- Выполнена команда: `df`
  - Для корневого раздела `/`:
    - Размер раздела: 11758760 КБ
    - Занято: 4945516 КБ
    - Свободно: 6194136 КБ
    - Процент использования: 45%
    - Единица измерения: килобайты (1K-blocks)
- Выполнена команда: `df -Th`
  - Для корневого раздела `/`:
    - Размер раздела: 12G
    - Занято: 4.8G
    - Свободно: 6G
    - Процент использования: 45%
    - Тип файловой системы: ext4
- Скриншот: вывод обеих команд (`df` и `df -Th`).
  ![df](/img/df.PNG)
  ![df вывод](/img/dfth.PNG)

  ## Part 12. Использование утилиты du

- Выполнена команда `du` для анализа дискового использования.
- Получены размеры каталогов:
  - В байтах:
    ```bash
    sudo du -sb /home /var /var/log
    ```
  - В человекочитаемом виде:
    ```bash
    sudo du -sh /home /var /var/log
    ```
   ![du](/img/du.PNG)
- Выведен размер каждого элемента в `/var/log`:
  ```bash
  sudo du -h /var/log/*
  ```
  ![dusb](/img/dusb.PNG)

  ## Part 13. Установка и использование утилиты ncdu

- Установлена утилита ncdu:
  ```bash
  sudo apt install ncdu -y
  ```
   - Выполнены команды для анализа дискового пространства
      ```bash
      sudo ncdu
      sudo ncdu /var
      ```
   ![ncdu](/img/ncduhome.PNG)
   ![ncdu](/img/ncduvarlog.PNG)

## Part 14. Работа с системными журналами

- Просмотрены системные журналы:
  - `/var/log/dmesg` — сообщения ядра при загрузке,
  - `/var/log/syslog` — общие системные события,
  - `/var/log/auth.log` — события аутентификации.
- Из лога `/var/log/auth.log` получены данные о последней успешной авторизации:
  - Время: `Nov 18 17:16:00`
  - Пользователь: `s21_user`
  - Метод входа: `password`
- Выполнена команда: `sudo systemctl restart sshd`
- В логах найдено подтверждение перезапуска:
   ```bash
   Nov 18 21:21:02 user-2 systemd[1]: Started OpenBSD Secure Shell server
   ```
   ![auth](/img/auth.PNG)
   ![ssh](/img/sshrestart.PNG)

## Part 15. Использование планировщика заданий CRON

- Добавлено задание в cron для выполнения `uptime` каждые 2 минуты:
  ```cron
  */2 * * * * /usr/bin/uptime 
  ```
- После ожидания 5 минут в системных журналах найдены минимум две записи о выполнении:
   Nov 18 21:36:01 user-2 CRON[2446]: (s21_user) CMD (/usr/bin/uptime)
   Nov 18 21:38:01 user-2 CRON[2455]: (s21_user) CMD (/usr/bin/uptime)
- Выведен список текущих заданий:
   ```bash
   crontab -l
   ```
- Все задания удалены командой:
   ```bash
   crontab -r
   ```
- Подтверждено отсутствие заданий:
   ```bash
   crontab -l  # вывод: "no crontab for student"
   ```
- Скриншоты:
![crontab](/img/crontab.PNG)
![crontabl](/img/crontabl.PNG)
![crontabr](/img/crontabr.PNG)

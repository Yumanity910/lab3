# Лабораторная #3
Выполнил: Резунов Александр Станиславович ИЭ-25

<div align="center">
  
  # 1. Управление пакетами:
  <p> o Настроил файл /etc/apt/sources.list для использования официальных и зеркальных репозиториев Debian. </p>
  <p> o Создал и запустил bash-скрипт, который устанавливает следующие пакеты: </p>
  <p><strong>vim, curl, net-tools, apache2</strong></p>
  <img width="600" height="300" alt="скрин 1" src="https://github.com/user-attachments/assets/310bb20b-9dfc-4aa3-a890-661f192a3ff3" />
  <p> o Код bash-скрипта: </p>
  <img width="400" height="150" alt="скрин кода скрипта" src="https://github.com/user-attachments/assets/7bb98a73-be58-408b-87c1-6f98a6c59363" />
  <p> o Запуск и результат работы: </p>
  <img width="600" height="203" alt="скрин работы скрипта" src="https://github.com/user-attachments/assets/f882cda4-99ba-4add-b0a6-be6db94330c1" />
  <img width="600" height="100" alt="демострация того что все пакеты установленны" src="https://github.com/user-attachments/assets/1e0b30fa-7a3b-40e3-b4e6-ffb031a7c21e" />

 # 2. Работа с системными сервисами:
  <p> o Настроил автозапуск Apache и SSH при старте системы. </p>
  <p> o Использовал команды <strong> systemctl </strong> для включения, отключения и проверки статуса сервисов. </p>
  <img width="640" height="381" alt="скрин включения " src="https://github.com/user-attachments/assets/a5e36a9a-808e-40be-90d5-8b8421d743d1" />
  
  <p> <img width="350" height="150" alt="включение выключение" src="https://github.com/user-attachments/assets/71185410-eb23-437d-bc45-6970366b2d65" /> <p>
  <p> o Настроил ежедневный перезапуск Apache с использованием cron. </p>
  <img width="399" height="231" alt="назначение автозапуска в 12 00" src="https://github.com/user-attachments/assets/0e3ff6b3-2f2c-49ef-b976-2b80a5e01c1c" />
  <!-- <div display="flex">
    <img width="45%" height="45%" alt="image" src="Лаба 2/lab2_4.png" />
    <img width="45%" height="45%" alt="image" src="Лаба 2/lab2_5.png" />
  </div> -->

  # 3. Конфигурация сети
  <p> o Проверяем состояние DHCP до работы <p>

  <img width="506" height="129" alt="проверка айпи" src="https://github.com/user-attachments/assets/c0bd1f54-a9e6-4e6c-80ab-12d8a7e70339" />

  <p> o Редактируем файл <p>

  <img width="414" height="190" alt="настройка статичского афпи" src="https://github.com/user-attachments/assets/b9340c7e-b439-48e6-a508-f8df8fd6b85f" />

  <p> Проверяем статический IP <p>

  <p> o Проверяем через ip:<p>

  <img width="500" height="150" alt="проверка через айпи" src="https://github.com/user-attachments/assets/93c695ef-aa67-4863-88e2-1c52b519a6ba" />

  <p> o Через ping:<p>
    
  <img width="500" height="200" alt="через пинг" src="https://github.com/user-attachments/assets/30f4cb28-c5d1-4118-bb0c-3915351b4474" />

  <p> o И через ifconfig:<p>

  <img width="400" height="120" alt="через ифконфиг" src="https://github.com/user-attachments/assets/1dc2bf31-24a1-4992-be7a-83ae201a827a" />

  # 4. Диагностика сетевых проблем

  <p> o Использование traceroute <p>
 
  <img width="610" height="119" alt="traceroute" src="https://github.com/user-attachments/assets/0748a40e-ef59-40c3-8315-024a7c0e34f0" />

  <p>Команда показывает маршрут до удалённого узла и время прохождения пакетов через промежуточные маршрутизаторы.
  В результате обнаружено 11 переходов до конечного узла.<p>
    
  <p> o Использование netstat<p>
  
  Выполняем три команды:
` sudo netstat -tuln`
` sudo netstat -tulnp`
` sudo netstat -rn`

  <img width="571" height="265" alt="netstat" src="https://github.com/user-attachments/assets/8c50fb2c-bd7c-4c8a-8ae2-17da6291bf64" />

  Они позволяют просматривать открытые порты, процессы и таблицу маршрутизации.
  
 <p> o Использование ss<p>
   
  Выполняем команды:
` sudo ss -t state established`
` sudo ss -s`

  <img width="566" height="113" alt="ss" src="https://github.com/user-attachments/assets/a9b47572-4ed7-4e11-a8e9-8cd2c3c65b30" />
  
  <p>Команды показывают установленные TCP-соединения и общую статистику сокетов.<p>

  # Итоги работы
  
  В ходе лабораторной работы были установлены необходимые пакеты, настроены службы Apache и SSH, изучен планировщик cron.
  Также была проверена сетевая конфигурация Debian со статическим IP-адресом 192.168.0.109.
  С помощью команд ` ping , traceroute, netstat и ss ` проведена проверка сетевого подключения и изучены основные способы диагностики сети.

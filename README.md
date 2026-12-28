# Windows Server Home Lab

Учебный проект по развёртыванию и настройке доменной инфраструктуры на базе Windows Server в виртуальной среде VirtualBox.

Цель проекта: отработка практических навыков по настройке сетей и системному администрированию.

## Сетевая инфраструктура
Топология сети: звезда. Компьютеры находятся в одной локальной подсети 192.168.1.0/24. 
Сервер получает интернет из внешней сети через NAT и раздает на другие компьютеры. 

Схема сети:

<img width="715" height="483" alt="изображение" src="https://github.com/user-attachments/assets/835f04aa-f155-46c8-bef6-fe60af3ccdb4" />

## Реализованные службы

Oracle VirtualBox. Установлены виртуальные машины: Windows Server 2025, Windows 7, Windows 10, Windows 11, Linux Ubuntu 26.04.

<img width="790" height="442" alt="изображение" src="https://github.com/user-attachments/assets/960672ea-5d68-49d2-bdc2-5e5a98a4386d" />


В качестве основного сервера используется машина с ОС Windows Server 2025

<img width="1189" height="957" alt="изображение" src="https://github.com/user-attachments/assets/15e7eb71-b4fd-48e6-b794-2be2f59a9af6" />


Настроен контроллер домена (Homelab) с ролями Active Directory (AD DS), DNS, DHCP, а также маршрутизацией и NAT для получения интернета из внешней сети.
Была создана группа пользователей и добавлена в домен (Homelab), для централизованного управления через AD.

<img width="779" height="521" alt="изображение" src="https://github.com/user-attachments/assets/e92b1158-97b2-458b-8da7-bff7c46d083a" />



На машине с Linux Ubuntu был настроен сервер мониторинга сети Zabbix, развернутый с помощью Docker Compose вместе с необходимыми компонентами: БД PostgreSQL и веб-сервер Nginx.
На всех машинах был установлен Zabbix agent для их подключения к сервису мониторинга.

Веб интерфейс панели мониторинга Zabbix
<img width="1042" height="517" alt="изображение" src="https://github.com/user-attachments/assets/f69c19f0-7da9-405b-b10c-9322150a08c4" />








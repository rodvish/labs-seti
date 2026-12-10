---
## Front matter
title: "Отчёт по лабораторной работе 2"
subtitle: "Простые сети в GNS3. Анализ трафика"
author: "Вишняков Родион Сергеевич"

## Generic otions
lang: ru-RU
toc-title: "Содержание"

## Bibliography

## Pdf output format
toc: true # Table of contents
toc-depth: 2
lof: true # List of figures
lot: true # List of tables
fontsize: 12pt
linestretch: 1.5
papersize: a4
documentclass: scrreprt
## I18n polyglossia
polyglossia-lang:
  name: russian
  options:
	- spelling=modern
	- babelshorthands=true
polyglossia-otherlangs:
  name: english
## I18n babel
babel-lang: russian
babel-otherlangs: english
## Fonts
mainfont: IBM Plex Serif
romanfont: IBM Plex Serif
sansfont: IBM Plex Sans
monofont: IBM Plex Mono
mathfont: STIX Two Math
mainfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
romanfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
sansfontoptions: Ligatures=Common,Ligatures=TeX,Scale=MatchLowercase,Scale=0.94
monofontoptions: Scale=MatchLowercase,Scale=0.94,FakeStretch=0.9
mathfontoptions:
## Biblatex
  - parentracker=true
  - backend=biber
  - hyperref=auto
  - language=auto
  - autolang=other*
  - citestyle=gost-numeric
## Pandoc-crossref LaTeX customization
figureTitle: "Рис."
tableTitle: "Таблица"
listingTitle: "Листинг"
lofTitle: "Список иллюстраций"
lotTitle: "Список таблиц"
lolTitle: "Листинги"
## Misc options
indent: true
header-includes:
  - \usepackage{indentfirst}
  - \usepackage{float} # keep figures where there are in the text
  - \floatplacement{figure}{H} # keep figures where there are in the text
---

# Цель работы

Построение простейших моделей сети на базе коммутатора и маршрутизаторов FRR и VyOS в GNS3, анализ трафика посредством Wireshark.

# Выполнение лабораторной работы

Схема `lab 2` в GNS3 с коммутатором `sw-rodvish-01` и тремя узлами VPCS (`PC1-rodvish`, `PC2-rodvish`, `PC3-rodvish`), а также консоли с настройкой IP-адресов (`192.168.1.1/24`, `192.168.1.2/24`, `192.168.1.3/24`) и сохранением конфигурации (`save`), где на `PC1` зафиксирован конфликт адреса `192.168.1.1`.

![1](image/1.jpg){ #fig:001 width=70% height=70% }

Консоли узлов VPCS с выводом `show ip`: на `PC1-rodvish` адрес не назначен (`0.0.0.0/0`), на `PC2-rodvish` задан `192.168.1.2/24`, на `PC3-rodvish` — `192.168.1.3/24`.

![2](image/2.jpg){ #fig:002 width=70% height=70% }

Консоль `PC1-rodvish`: очистка ARP-таблицы (`clear arp`), отправка 3 ICMP-запросов на `192.168.1.2` (`timeout`) и проверка ARP-кэша (`arp`), где отображается запись для `192.168.1.2` (`00:50:79:66:68:01`).

![3](image/3.jpg){ #fig:002 width=70% height=70% }

Захват трафика в Wireshark на канале `PC1-rodvish Ethernet0 — sw-rodvish-01 Ethernet0` с фильтром `arp || icmp`: видны ARP-запросы/ответы и ICMP Echo request для `192.168.1.2` с раскрытым заголовком Ethernet II (ARP Probe).

![4](image/4.jpg){ #fig:003 width=70% height=70% }

Тот же захват трафика в Wireshark (`arp || icmp`) на канале `PC1-rodvish Ethernet0 — sw-rodvish-01 Ethernet0` с раскрытым заголовком третьего пакета (ICMP Echo request к `192.168.1.2`, `no response found!`).

![5](image/5.jpg){ #fig:001 width=70% height=70% }

Окно Wireshark на интерфейсе `PC3-rodvish Ethernet0 — sw-rodvish-01 Ethernet2` с применённым фильтром `icmp` без захваченных пакетов (отображается 0 из 1 пакета).

![6](image/6.jpg){ #fig:002 width=70% height=70% }

# Вывод

Мы построили простейшие модели сети на базе коммутатора и маршрутизаторов FRR и VyOS в GNS3, анализ трафика посредством Wireshark.



---
## Front matter
title: "Отчёт по лабораторной работе 1"
subtitle: "Подготовка экспериментального стенда GNS3"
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

Установка и настройка GNS3 и сопутствующего программного обеспечения.

# Выполнение лабораторной работы

Проект `pr-gns-01` в GNS3: запущенная топология из узла `PC1-rodvish` (`e0`), коммутатора `msk-rodvish-sw-01` (`e0` — `e1`) и маршрутизатора VyOS `msk-rodvish-gw-01` (`eth0`) с высокой нагрузкой на ЦП GNS3 VM (`73.5%`).

![1](image/1.jpg){ #fig:001 width=70% height=70% }

Консоль `PC1-rodvish`: проверка `ping 8.8.8.8` (шлюз `192.168.1.1` недоступен), попытка получить адрес по `ip dhcp` (DHCP-сервер не найден) и вывод текущих сетевых параметров командой `show ip` (`192.168.1.10/24`, шлюз `192.168.1.1`).

![2](image/2.jpg){ #fig:002 width=70% height=70% }

Консоль `PC1-rodvish`: успешная проверка доступности шлюза `192.168.1.1` командой `ping 192.168.1.1` (5 пакетов получено без потерь, задержка ~0,7–1,2 мс).

![3](image/3.jpg){ #fig:002 width=70% height=70% }

Топология `pr-gns-01` в GNS3 в том же составе устройств после стабилизации нагрузки на `gns3vm` (`CPU 3.1%`, `RAM 43%`).

![4](image/4.jpg){ #fig:003 width=70% height=70% }

# Вывод

Мы установили и настроили GNS3 и сопутствующего программного обеспечения.



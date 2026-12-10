---
## Front matter
title: "Отчёт по лабораторной работе 3"
subtitle: "Адресация IPv4 и IPv6"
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

Изучение принципов организации адресного пространства

# Выполнение лабораторной работы

Для IPv4-сети 172.16.20.0/24 определены базовая маска, широковещательный адрес и диапазон доступных узлов; с применением масок переменной длины (VLSM) исходное пространство разделено на три подсети, вмещающие 126, 62 и 62 узла соответственно.

![1](image/1.jpg){ #fig:001 width=70% height=70% }

Для IPv4-сетей 10.10.1.64/26 и 10.10.1.0/26 вычислены общие характеристики и выделены целевые подсети для точного размещения 30 и 14 узлов

![2](image/2.jpg){ #fig:002 width=70% height=70% }

Для IPv6-сетей 2001:db8:c0de::/48 и 2a02:6b8::/64 определены префиксы, маски и краевые значения диапазонов адресов. Каждая из сетей разделена на две подсети двумя методами: за счет изменения шестнадцатеричного значения идентификатора подсети и путем расширения префикса с заимствованием бит из идентификатора интерфейса

![3](image/3.jpg){ #fig:002 width=70% height=70% }

# Вывод

Мы изучили принципы организации адресного пространства



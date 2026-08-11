# ⚙️ CATIA V5 — рамки и основные надписи по ГОСТ Р 2.104-2023

Набор CATScript-скриптов для автоматического создания рамок, основных надписей и элементов оформления текстовых конструкторских документов в **CATIA V5**.

Реализованы:

- 📐 **форма 2 по ГОСТ Р 2.104-2023**;
- 📄 **форма 2а по ГОСТ Р 2.104-2023**;
- 📋 **лист регистрации изменений по форме 3 ГОСТ Р 2.503-2023**;
- 📝 таблица изменений основной надписи;
- ⚙️ персональные настройки основной надписи;
- 🔄 автоматическая адаптация рамки при изменении формата листа;
- 🔢 автоматическое определение номера листа и общего количества листов;
- 💾 сохранение параметров документа при удалении и повторном создании рамки;
- 🌐 русская и английская локализация команд CATIA.

---

## 🔗 Полезные ссылки

- 🎥 [Видео-демонстрация работы рамок](https://youtu.be/IT8JHiXDZ3M)
- ⚙️ [Доработка `GOST_R_2_104_2023_Form2_ESKD_Settings.CATScript`](http://youtube.com/post/UgkxHmf3p2WUnwuISQ5M6U446kLtw7mpn9zf?si=ij7rqbESFZsnRZKH)
- 📐 [Бесплатная «Адаптация CATIA V5 к ЕСКД»](http://youtube.com/post/UgkxpsN-LXYrvfyszZzkY06S689n-6upn11q?si=fMOqBxDJF7Y75FcA)
- 🌐 [Версия для CATIA 3DEXPERIENCE](https://github.com/ivashinpavel07/CATIA-3DEXPERIENCE-GOST-TitleBlocks)

---

## 📑 Содержание

- [О проекте](#-о-проекте)
- [Демонстрация](#-демонстрация)
- [Состав проекта](#-состав-проекта)
- [Форма 2](#-форма-2)
- [Форма 2а](#-форма-2а)
- [Изменение формата листа](#-изменение-формата-листа)
- [Таблица изменений](#-таблица-изменений)
- [Номер листа и общее количество листов](#-номер-листа-и-общее-количество-листов)
- [Лист регистрации изменений](#-лист-регистрации-изменений)
- [Параметры документа](#-параметры-документа)
- [Персональные настройки ЕСКД](#️-персональные-настройки-ескд)
- [Связь с «Адаптацией CATIA V5 к ЕСКД»](#-связь-с-адаптацией-catia-v5-к-ескд)
- [Установка](#-установка)
- [Локализация](#-локализация)
- [Шрифты и высота текста](#-шрифты-и-высота-текста)
- [Использованные стандарты](#-использованные-стандарты)
- [Как создавался проект](#-как-создавался-проект)
- [Возможное развитие](#-возможное-развитие)
- [Статус проекта](#-статус-проекта)
- [Ограничения](#️-ограничения)
- [Обратная связь](#-обратная-связь)
- [Версия для CATIA 3DEXPERIENCE](#-версия-для-catia-3dexperience)
- [English version](#-english-version)
- [CATIA 3DEXPERIENCE version](#-catia-3dexperience-version)

---

# 📌 О проекте

При работе с CATIA V5 мне неоднократно попадались различные пользовательские рамки и основные надписи для оформления конструкторской документации.

Многие из найденных вариантов создавались достаточно давно и имели ограниченный функционал:

- отсутствовала полноценная поддержка современных форм основной надписи;
- дополнительные графы не всегда корректно перестраивались при изменении формата листа;
- данные основной надписи не были связаны с параметрами документа;
- отсутствовал автоматический подсчёт листов;
- таблица изменений имела ограниченные возможности;
- отсутствовал лист регистрации изменений;
- после удаления рамки часть введённых данных могла теряться.

Поэтому я решил создать собственную реализацию рамок для **CATIA V5** с более развитой логикой автоматизации.

Основные скрипты проекта:

```text
GOST_R_2_104_2023_Form2.CATScript
GOST_R_2_104_2023_Form2a_Text.CATScript
```

Дополнительно используется скрипт персональных настроек:

```text
GOST_R_2_104_2023_Form2_ESKD_Settings.CATScript
```

---

# 🎥 Демонстрация

Работу рамок можно посмотреть в короткой видео-демонстрации:

▶️ **CATIA V5 — демонстрация работы рамок по ГОСТ**

https://youtu.be/IT8JHiXDZ3M

В видео показано:

- создание основной надписи первого листа;
- создание параметров документа;
- изменение обозначения документа;
- изменение наименования документа;
- работа с версией документа;
- заполнение литер;
- возможность вручную добавить индекс к литере и сделать его подстрочным;
- заполнение фамилий разработчика, проверяющего и других подписантов;
- сохранение фамилий в параметрах документа;
- изменение формата листа;
- автоматическое перемещение дополнительных граф;
- последовательное заполнение таблицы изменений;
- расширение таблицы изменений вверх и затем влево;
- добавление новых листов документа;
- автоматическое изменение общего количества листов;
- работа формы 2а на последующих листах;
- изменение размера последующих листов;
- заполнение таблицы изменений на последующих листах;
- создание листа регистрации изменений;
- сохранение параметров документа после удаления рамки.

---

# 📦 Состав проекта

Рекомендуемая структура репозитория:

```text
CATIA-V5-GOST-TitleBlocks/
│
├── FrameTitleBlock/
│   │
│   ├── GOST_R_2_104_2023_Form2.bmp
│   ├── GOST_R_2_104_2023_Form2.CATScript
│   │
│   ├── GOST_R_2_104_2023_Form2_ESKD_Settings.CATScript
│   │
│   ├── GOST_R_2_104_2023_Form2a_Text.bmp
│   └── GOST_R_2_104_2023_Form2a_Text.CATScript
│
├── msgcatalog/
│   │
│   ├── FrameAndTitleBlock.CATNls
│   │
│   └── Russian/
│       └── FrameAndTitleBlock.CATNls
│
├── docs/
│   └── screenshots/
│       └── GOST_R_2_104_2023_Form2_ESKD_Settings.png
│
└── README.md
```

## Назначение файлов

| Файл | Назначение |
|---|---|
| `GOST_R_2_104_2023_Form2.CATScript` | Основная надпись формы 2 |
| `GOST_R_2_104_2023_Form2.bmp` | Изображение для меню выбора рамок CATIA |
| `GOST_R_2_104_2023_Form2a_Text.CATScript` | Основная надпись формы 2а для последующих листов |
| `GOST_R_2_104_2023_Form2a_Text.bmp` | Изображение для меню выбора рамок CATIA |
| `GOST_R_2_104_2023_Form2_ESKD_Settings.CATScript` | Персональные настройки ЕСКД |
| `docs/screenshots/GOST_R_2_104_2023_Form2_ESKD_Settings.png` | Скриншот интерфейса настроек для документации |
| `msgcatalog/FrameAndTitleBlock.CATNls` | Английская локализация |
| `msgcatalog/Russian/FrameAndTitleBlock.CATNls` | Русская локализация |

---

# 📐 Форма 2

Скрипт:

```text
GOST_R_2_104_2023_Form2.CATScript
```

предназначен для создания основной надписи первого листа текстового конструкторского документа.

Основная надпись выполнена на основе **формы 2 ГОСТ Р 2.104-2023**.

## Основные возможности

Скрипт позволяет:

- создавать рамку и основную надпись;
- удалять рамку;
- перестраивать её после изменения формата листа;
- обновлять данные основной надписи;
- работать с дополнительными графами;
- заполнять таблицу изменений;
- автоматически учитывать количество листов документа;
- сохранять данные основной надписи в параметрах документа.

---

## 📝 Данные основной надписи

При создании рамки используются параметры документа, содержащие данные основной надписи.

В них могут храниться:

- название организации;
- обозначение документа;
- наименование документа;
- тип документа;
- версия документа;
- литеры;
- разработал;
- проверил;
- характер работ подписывающего КД;
- фамилия подписывающего КД;
- нормоконтролёр;
- утвердил;
- другие данные основной надписи.

Такой подход позволяет отделить **данные документа** от геометрии самой рамки.

---

## 🔤 Литеры документа

Литеры документа могут вводиться через параметры основной надписи.

При необходимости пользователь может вручную добавить индекс к литере непосредственно в CATIA и назначить ему формат подстрочного текста.

Это позволяет сохранить возможность ручного форматирования отдельных символов средствами Drafting.

---

## ✍️ Подписанты

Скрипт позволяет последовательно заполнять данные подписантов:

- `Разработал`;
- `Проверил`;
- дополнительный подписант КД;
- `Н. контр.`;
- `Утвердил`.

Фамилии сохраняются не только в видимых текстовых полях основной надписи, но и в параметрах документа.

---

# 📄 Форма 2а

Скрипт:

```text
GOST_R_2_104_2023_Form2a_Text.CATScript
```

используется для оформления последующих листов текстового конструкторского документа.

Основная надпись соответствует **форме 2а ГОСТ Р 2.104-2023**.

Поддерживаются:

- создание рамки последующего листа;
- удаление рамки;
- изменение размера листа;
- обновление основной надписи;
- автоматическое определение номера листа;
- автоматическое определение общего количества листов;
- работа с таблицей изменений;
- создание листа регистрации изменений.

---

# 🔄 Изменение формата листа

Рамки не являются статической геометрией.

После изменения размера листа можно выполнить изменение размера или обновление основной надписи.

Скрипт перестраивает необходимые элементы и изменяет положение дополнительных граф в зависимости от формата и ориентации листа.

Например:

```text
A3 Landscape → A4 Landscape
```

При изменении формата дополнительные графы автоматически перемещаются в новое положение.

---

# 📝 Таблица изменений

В скриптах реализована работа с таблицей изменений основной надписи.

Пользователь может последовательно добавлять записи об изменениях.

По мере заполнения таблица:

1. увеличивается вверх над основной надписью;
2. после заполнения доступного пространства продолжает формироваться слева.

Таким образом, таблица может последовательно наращиваться без необходимости вручную строить дополнительные графы.

Функциональность предусмотрена как для формы 2, так и для формы 2а.

---

# 🔢 Номер листа и общее количество листов

После добавления новых листов документа скрипт определяет их количество.

На первом листе автоматически изменяется значение общего количества листов.

Для последующих листов форма 2а использует:

- текущий номер листа;
- общее количество листов документа.

Таким образом, после добавления листов пользователю не требуется вручную исправлять значение общего количества листов в основной надписи.

---

# 📋 Лист регистрации изменений

Для текстовых конструкторских документов реализовано автоматическое создание **листа регистрации изменений по форме 3 ГОСТ Р 2.503-2023**.

Поддерживаются два варианта размещения.

## A4 Portrait

Для листа:

```text
A4 — вертикальная ориентация
```

создаётся одна таблица листа регистрации изменений.

## A3 Landscape

Для листа:

```text
A3 — горизонтальная ориентация
```

создаются две таблицы, расположенные рядом.

---

## Структура таблицы

В таблице предусмотрены графы для:

- номера изменения;
- изменённых листов;
- заменённых листов;
- новых листов;
- аннулированных листов;
- общего количества листов;
- номера документа;
- входящего номера сопроводительного документа и даты;
- подписи;
- даты.

Таблица создаётся как настоящий объект:

```text
DrawingTable
```

CATIA, а не как набор отдельных линий и текстовых объектов.

Это оставляет возможность дальнейшей автоматизации заполнения таблицы.

---

# 💾 Параметры документа

Одна из важных особенностей реализации — сохранение данных независимо от существования самой рамки.

При удалении рамки основной надписи:

```text
параметры документа НЕ удаляются
```

Поэтому ранее введённые пользователем значения продолжают храниться в документе.

После повторного создания рамки соответствующие значения автоматически возвращаются в текстовые поля.

Например:

```text
Название организации
Обозначение документа
Наименование документа
Тип документа
Версия документа
Литеры
Разработал
Проверил
Характер работ подписывающего КД
Фамилия подп. КД
Нормоконтролер
Утвердил
```

не требуется вводить повторно.

---

# ⚙️ Персональные настройки ЕСКД

Для предварительного заполнения повторяющихся данных основной надписи используется отдельный скрипт:

```text
GOST_R_2_104_2023_Form2_ESKD_Settings.CATScript
```

Он позволяет использовать данные, которые обычно повторяются в документах одного пользователя.

Например:

- название организации;
- разработал;
- проверил;
- характер работ подписывающего КД;
- фамилия подписывающего КД;
- нормоконтролёр;
- утвердил.

---

## 🖼️ Интерфейс персональных настроек

![GOST R 2.104-2023 Form 2 ESKD Settings](docs/screenshots/GOST_R_2_104_2023_Form2_ESKD_Settings.png)

---

## 🔄 Подробнее об обновлении ESKD Settings

Описание доработки скрипта:

▶️ **`GOST_R_2_104_2023_Form2_ESKD_Settings.CATScript`**

http://youtube.com/post/UgkxHmf3p2WUnwuISQ5M6U446kLtw7mpn9zf?si=ij7rqbESFZsnRZKH

---

# 🧩 Связь с «Адаптацией CATIA V5 к ЕСКД»

При разработке персональных настроек основной надписи использовались возможности бесплатного дополнения **«Адаптация CATIA V5 к ЕСКД» версии 3.0.647**.

Это дополнение много лет использовалось для расширения стандартных возможностей CATIA V5 при оформлении конструкторской документации в соответствии с ЕСКД.

В частности, дополнение позволяет:

- адаптировать стандартные символы сварных швов к ЕСКД;
- создавать обозначения паяных и клеевых соединений;
- создавать многоуровневые указатели позиций;
- адаптировать линии разрезов и сечений;
- автоматически формировать обозначения и заголовки разрезов;
- создавать номера позиций по данным компонентов сборки;
- формировать спецификации сборок по ЕСКД;
- переносить обозначение, наименование, количество и другие параметры компонентов в спецификацию;
- создавать и редактировать основную надпись;
- автоматически заполнять отдельные графы основной надписи;
- адаптировать значения фасок и закруглений.

Часть пользовательских данных дополнения сохраняется в настройках CATIA.

Эта возможность была использована при разработке:

```text
GOST_R_2_104_2023_Form2_ESKD_Settings.CATScript
```

Благодаря этому данные пользователя, которые уже были заданы для работы с ЕСКД, можно использовать для заполнения основной надписи.

Подробнее о дополнении:

▶️ **Бесплатная «Адаптация CATIA V5 к ЕСКД»**

http://youtube.com/post/UgkxpsN-LXYrvfyszZzkY06S689n-6upn11q?si=fMOqBxDJF7Y75FcA

> **Примечание:** «Адаптация CATIA V5 к ЕСКД» является отдельным сторонним проектом и не входит в состав данного репозитория.

---

# 📥 Установка

## 1. CATScript и BMP

Скопируйте следующие файлы:

```text
GOST_R_2_104_2023_Form2.bmp
GOST_R_2_104_2023_Form2.CATScript
GOST_R_2_104_2023_Form2_ESKD_Settings.CATScript
GOST_R_2_104_2023_Form2a_Text.bmp
GOST_R_2_104_2023_Form2a_Text.CATScript
```

в каталог:

```text
<CATIA_INSTALL>\win_b64\VBScript\FrameTitleBlock
```

Например:

```text
C:\Program Files\Dassault Systemes\B...\win_b64\VBScript\FrameTitleBlock
```

где:

```text
B...
```

— каталог установленной версии CATIA V5.

---

## 2. Английский файл перевода

Файл:

```text
FrameAndTitleBlock.CATNls
```

из каталога:

```text
msgcatalog/
```

скопируйте в:

```text
<CATIA_INSTALL>\win_b64\resources\msgcatalog
```

---

## 3. Русский файл перевода

Файл:

```text
msgcatalog\Russian\FrameAndTitleBlock.CATNls
```

скопируйте в:

```text
<CATIA_INSTALL>\win_b64\resources\msgcatalog\Russian
```

---

## 4. Скриншот настроек

Файл:

```text
docs/screenshots/GOST_R_2_104_2023_Form2_ESKD_Settings.png
```

используется только в документации GitHub.

Для работы CATIA этот файл устанавливать не требуется.

---

## ⚠️ Перед установкой

Если CATIA установлена в:

```text
C:\Program Files\
```

для копирования файлов могут потребоваться права администратора Windows.

Перед заменой существующего:

```text
FrameAndTitleBlock.CATNls
```

рекомендуется сделать его резервную копию.

---

# 🌐 Локализация

Проект содержит названия команд для:

- 🇷🇺 русской локализации CATIA;
- 🇬🇧 английской локализации CATIA.

Используется стандартный механизм CATIA:

```text
FrameAndTitleBlock.CATNls
```

Английский каталог:

```text
<CATIA_INSTALL>\win_b64\resources\msgcatalog
```

Русский каталог:

```text
<CATIA_INSTALL>\win_b64\resources\msgcatalog\Russian
```

---

# 🔤 Шрифты и высота текста

Важно учитывать различие между настройками Drafting Standard и параметрами самого скрипта.

## Шрифт

Шрифт основной надписи определяется настройками активного **Drafting Standard** CATIA V5.

## Высота текста

Высота текста задаётся непосредственно в CATScript.

Скрипты также определяют:

- координаты текстов;
- размеры граф;
- размеры строк;
- положение дополнительных элементов;
- геометрию основной надписи;
- геометрию таблиц изменений;
- геометрию листа регистрации изменений.

---

# 📚 Использованные стандарты

При разработке использовались требования следующих стандартов.

## ГОСТ Р 2.104-2023

**Единая система конструкторской документации. Основные надписи**

В проекте используются:

- форма 2;
- форма 2а.

---

## ГОСТ Р 2.503-2023

**Единая система конструкторской документации. Правила внесения изменений**

В проекте используется:

- форма 3 — лист регистрации изменений.

---

## ⚠️ О PDF-файлах стандартов

PDF-файлы стандартов намеренно не включены в данный репозиторий.

При отсутствии подтверждённого права на дальнейшее распространение нормативных документов безопаснее указывать их обозначения и использовать официальные или легальные источники получения стандартов.

---

# 🤖 Как создавался проект

В качестве технического референса при разработке использовался стандартный пример скрипта CATIA V5:

```text
Drawing_Titleblock_Sample1.CATScript
```

который находится примерно по пути:

```text
C:\Program Files\Dassault Systemes\B...\win_b64\VBScript\FrameTitleBlock\
```

Также учитывался многолетний опыт использования бесплатного дополнения:

```text
«Адаптация CATIA V5 к ЕСКД»
```

версии `3.0.647`.

В частности, была использована идея хранения повторяющихся пользовательских данных в настройках CATIA.

Подробнее:

http://youtube.com/post/UgkxpsN-LXYrvfyszZzkY06S689n-6upn11q?si=fMOqBxDJF7Y75FcA

Для разработки самих рамок использовался подход **vibe coding** совместно с моделью **GPT-5.6 Sol от OpenAI**.

В процессе разработки использовались:

- скриншоты форм из ГОСТ;
- размеры граф;
- размеры строк;
- описание требуемой логики работы;
- существующие CATScript-примеры;
- стандартный скрипт рамки CATIA;
- существующие механизмы персональных ЕСКД-настроек;
- последовательное тестирование непосредственно в CATIA V5.

Использование визуальных материалов из стандартов позволило достаточно точно описывать требуемую геометрию и быстрее вносить изменения в код.

Создание двух основных скриптов заняло приблизительно **один рабочий день**.

При полностью ручном создании аналогичной геометрии, логики перестроения, параметров документа, таблиц изменений и последующей отладке эта работа могла бы занять около **пяти рабочих дней**.

---

# 🚀 Возможное развитие

Текущую реализацию можно использовать как основу для дальнейшей автоматизации текстовых конструкторских документов.

## 📦 Спецификации

Автоматическое формирование спецификаций на основе структуры 3D-сборки.

Например, из данных компонентов можно получать:

- обозначение;
- наименование;
- количество;
- материал;
- позицию;
- другие атрибуты.

---

## 📋 Ведомости

Формирование различных ведомостей непосредственно из данных 3D-модели или структуры изделия.

---

## 🔄 Автоматизация изменений

Таблица изменений основной надписи в дальнейшем может автоматически заполняться на основании редакций документа.

---

## 📝 Лист регистрации изменений

Поскольку лист регистрации реализован как `DrawingTable`, возможно дальнейшее автоматическое заполнение его строк.

---

## 📄 Извещение об изменении

Одним из возможных направлений развития является автоматическое формирование бланка извещения об изменении на основании:

- редакций документов;
- изменённых листов;
- обозначений документов;
- сведений о выпуске изменений.

---

## 🔗 Интеграция с PLM

Вместо локальных параметров CATIA можно использовать атрибуты объектов PLM.

Это особенно актуально при дальнейшей адаптации решения для:

```text
3DEXPERIENCE
```

---

# 🧪 Статус проекта

Проект тестировался в CATIA V5 на реальных Drawing-документах.

При этом возможны различия между:

- релизами CATIA V5;
- установленными Hot Fix;
- корпоративными настройками Drafting Standard;
- языковыми версиями CATIA;
- пользовательскими CATSettings;
- корпоративными шаблонами и окружениями.

Перед внедрением в рабочую среду рекомендуется проверить работу скриптов на копии документа.

---

# ⚠️ Ограничения

Данный проект:

- не является официальным продуктом Dassault Systèmes;
- не является официальным продуктом Росстандарта;
- не является официальной реализацией ГОСТ;
- предоставляется как независимая пользовательская автоматизация для CATIA V5.

Пользователь самостоятельно отвечает за проверку соответствия оформленной документации:

- применяемым стандартам;
- требованиям организации;
- внутренней нормативной документации;
- требованиям конкретного проекта.

CATIA и 3DEXPERIENCE являются товарными знаками Dassault Systèmes или компаний группы Dassault Systèmes.

---

# 💬 Обратная связь

Сообщения об ошибках, предложения по улучшению и идеи по развитию проекта можно размещать через **GitHub Issues**.

Особенно интересны предложения по:

- автоматическому формированию спецификаций;
- работе с 3D-моделями;
- автоматизации таблиц изменений;
- работе с редакциями документов;
- формированию извещений об изменении;
- дальнейшей адаптации для 3DEXPERIENCE.

---

## 🌐 Версия для CATIA 3DEXPERIENCE

Для **CATIA 3DEXPERIENCE** разработана отдельная версия проекта, адаптированная под архитектуру 3DEXPERIENCE, работу с `DrawingRoot` / `Layout2DRoot`, атрибутами `VPMRepReference` и настройками IGAGOST.

🔗 [CATIA 3DEXPERIENCE — GOST Title Blocks](https://github.com/ivashinpavel07/CATIA-3DEXPERIENCE-GOST-TitleBlocks)

### Основные отличия версии 3DEXPERIENCE

- работа через `ActiveEditor`;
- поддержка `DrawingRoot` и `Layout2DRoot`;
- обозначение документа связано с `V_Name`;
- наименование/описание связано с `V_description`;
- версия документа связана с `revision`;
- получение повторяющихся данных основной надписи из настроек IGAGOST;
- отдельные `.CATNls` для локализации команд и диалоговых сообщений;
- создание рамки без визуального переключения пользователя в Background View.

Версия для CATIA V5 и версия для 3DEXPERIENCE развиваются как отдельные проекты.

# 🌍 English version

# ⚙️ CATIA V5 — GOST R 2.104-2023 Title Blocks

A set of CATScript scripts for automatically creating drawing frames, title blocks and revision-related elements for textual engineering documents in **CATIA V5**.

Implemented features include:

- 📐 **Form 2 according to GOST R 2.104-2023**;
- 📄 **Form 2a according to GOST R 2.104-2023**;
- 📋 **Revision Registration Sheet — Form 3 according to GOST R 2.503-2023**;
- 📝 title-block revision table;
- ⚙️ personal ESKD title-block settings;
- 🔄 automatic adaptation when the sheet format changes;
- 🔢 automatic sheet-number and total-sheet-count handling;
- 💾 preservation of document parameters after deleting the title block;
- 🌐 Russian and English localization.

---

## 🔗 Useful links

- 🎥 [Title block script demonstration](https://youtu.be/IT8JHiXDZ3M)
- ⚙️ [Update of `GOST_R_2_104_2023_Form2_ESKD_Settings.CATScript`](http://youtube.com/post/UgkxHmf3p2WUnwuISQ5M6U446kLtw7mpn9zf?si=ij7rqbESFZsnRZKH)
- 📐 [Free CATIA V5 ESKD adaptation](http://youtube.com/post/UgkxpsN-LXYrvfyszZzkY06S689n-6upn11q?si=fMOqBxDJF7Y75FcA)
- 🌐 [CATIA 3DEXPERIENCE version](https://github.com/ivashinpavel07/CATIA-3DEXPERIENCE-GOST-TitleBlocks)

---

# 🎥 Demonstration

A short demonstration of the scripts is available on YouTube:

▶️ **CATIA V5 — GOST title block scripts demonstration**

https://youtu.be/IT8JHiXDZ3M

The video demonstrates:

- creating the first-sheet title block;
- creating document parameters;
- changing the document designation;
- changing the document title;
- document-version handling;
- letter-code fields;
- manually adding a subscript index to a letter code;
- filling in developer, checker and other signatory names;
- storing signatory names in document parameters;
- changing the sheet format;
- automatic repositioning of additional title-block fields;
- filling in the revision table;
- extending the revision table upward and then to the left;
- adding additional sheets;
- automatic total-sheet-count updating;
- Form 2a on subsequent sheets;
- resizing subsequent sheets;
- revision tables on subsequent sheets;
- creating a Revision Registration Sheet;
- preserving document parameters after deleting the title block.

---

# 📦 Project contents

```text
CATIA-V5-GOST-TitleBlocks/
│
├── FrameTitleBlock/
│   │
│   ├── GOST_R_2_104_2023_Form2.bmp
│   ├── GOST_R_2_104_2023_Form2.CATScript
│   │
│   ├── GOST_R_2_104_2023_Form2_ESKD_Settings.CATScript
│   │
│   ├── GOST_R_2_104_2023_Form2a_Text.bmp
│   └── GOST_R_2_104_2023_Form2a_Text.CATScript
│
├── msgcatalog/
│   │
│   ├── FrameAndTitleBlock.CATNls
│   │
│   └── Russian/
│       └── FrameAndTitleBlock.CATNls
│
├── docs/
│   └── screenshots/
│       └── GOST_R_2_104_2023_Form2_ESKD_Settings.png
│
└── README.md
```

---

# 📐 Form 2

The script:

```text
GOST_R_2_104_2023_Form2.CATScript
```

creates a title block for the first sheet of a textual engineering document.

The title block is based on **Form 2 of GOST R 2.104-2023**.

Main capabilities:

- create the frame and title block;
- delete the frame;
- resize the title block after changing the sheet format;
- update title-block data;
- handle additional title-block fields;
- fill in the revision table;
- automatically track the total number of sheets;
- store title-block information in document parameters.

---

# 📄 Form 2a

The script:

```text
GOST_R_2_104_2023_Form2a_Text.CATScript
```

is intended for subsequent sheets of textual engineering documents.

It is based on **Form 2a of GOST R 2.104-2023**.

Supported functionality includes:

- frame creation;
- frame deletion;
- sheet-format changes;
- title-block updating;
- automatic sheet numbering;
- automatic total-sheet-count handling;
- revision-table support;
- Revision Registration Sheet creation.

---

# 🔄 Sheet format changes

The title blocks are not static geometry.

After changing the sheet format, the script can rebuild the required elements and reposition additional fields.

For example:

```text
A3 Landscape → A4 Landscape
```

Additional title-block fields are automatically moved to the appropriate positions.

---

# 📝 Revision table

The scripts support sequential filling of the title-block revision table.

As revision entries are added, the table:

1. grows upward above the title block;
2. continues to the left when the available vertical space is filled.

This functionality is available for both Form 2 and Form 2a.

---

# 🔢 Sheet number and total sheet count

When new sheets are added, the scripts can determine the total number of sheets in the document.

The first sheet automatically displays the updated total sheet count.

Form 2a uses:

- the current sheet number;
- the total number of sheets.

---

# 📋 Revision Registration Sheet

Automatic creation of the **Revision Registration Sheet according to Form 3 of GOST R 2.503-2023** is implemented.

Supported layouts:

```text
A4 Portrait  → one table
A3 Landscape → two tables
```

The revision registration table is created as a native CATIA:

```text
DrawingTable
```

object.

It contains fields for:

- revision number;
- changed sheets;
- replaced sheets;
- new sheets;
- cancelled sheets;
- total number of sheets;
- document number;
- incoming accompanying document number and date;
- signature;
- date.

Using a native `DrawingTable` also provides a basis for future automatic data filling.

---

# 💾 Document parameters

Deleting the graphical title block does **not** delete the associated document parameters.

Previously entered information therefore remains stored in the document.

When the title block is created again, the saved values are automatically restored to the corresponding text fields.

---

# ⚙️ Personal ESKD settings

The script:

```text
GOST_R_2_104_2023_Form2_ESKD_Settings.CATScript
```

can be used to configure frequently repeated title-block information.

For example:

- organization;
- developer;
- checker;
- technical-document signatory role;
- technical-document signatory name;
- standards controller;
- approver.

## Settings interface

![GOST R 2.104-2023 Form 2 ESKD Settings](docs/screenshots/GOST_R_2_104_2023_Form2_ESKD_Settings.png)

More information about the updated script:

http://youtube.com/post/UgkxHmf3p2WUnwuISQ5M6U446kLtw7mpn9zf?si=ij7rqbESFZsnRZKH

---

# 🧩 CATIA V5 ESKD adaptation

The development of the personal title-block settings also uses concepts from the free **CATIA V5 ESKD Adaptation version 3.0.647**.

This add-on has been used for many years to extend the standard CATIA V5 drafting functionality for ESKD documentation.

Its capabilities include:

- ESKD welding-symbol adaptation;
- soldered and glued joint symbols;
- multilevel item-number callouts;
- section and cutting-line adaptation;
- automatic section designations;
- item numbers based on assembly components;
- ESKD specification generation;
- transfer of component attributes into specifications;
- title-block creation and editing;
- automatic title-block field completion.

Some user information is stored in CATIA settings and can be reused by:

```text
GOST_R_2_104_2023_Form2_ESKD_Settings.CATScript
```

More information:

http://youtube.com/post/UgkxpsN-LXYrvfyszZzkY06S689n-6upn11q?si=fMOqBxDJF7Y75FcA

> **Note:** the CATIA V5 ESKD Adaptation is a separate third-party project and is not included in this repository.

---

# 📥 Installation

Copy:

```text
GOST_R_2_104_2023_Form2.bmp
GOST_R_2_104_2023_Form2.CATScript
GOST_R_2_104_2023_Form2_ESKD_Settings.CATScript
GOST_R_2_104_2023_Form2a_Text.bmp
GOST_R_2_104_2023_Form2a_Text.CATScript
```

to:

```text
<CATIA_INSTALL>\win_b64\VBScript\FrameTitleBlock
```

For example:

```text
C:\Program Files\Dassault Systemes\B...\win_b64\VBScript\FrameTitleBlock
```

Copy the English:

```text
FrameAndTitleBlock.CATNls
```

to:

```text
<CATIA_INSTALL>\win_b64\resources\msgcatalog
```

Copy the Russian:

```text
FrameAndTitleBlock.CATNls
```

to:

```text
<CATIA_INSTALL>\win_b64\resources\msgcatalog\Russian
```

The file:

```text
docs/screenshots/GOST_R_2_104_2023_Form2_ESKD_Settings.png
```

is used only for GitHub documentation and is not required by CATIA.

Back up the original:

```text
FrameAndTitleBlock.CATNls
```

before replacing it.

---

# 🔤 Fonts and text height

The font used by the title block is controlled by the active CATIA **Drafting Standard**.

Text height, title-block geometry, cell dimensions and element positions are controlled by the CATScript scripts.

---

# 📚 Standards

The project was developed with reference to:

## GOST R 2.104-2023

Unified System for Design Documentation — Title blocks.

Used forms:

- Form 2;
- Form 2a.

## GOST R 2.503-2023

Unified System for Design Documentation — Rules for making modifications.

Used form:

- Form 3 — Revision Registration Sheet.

PDF copies of the standards are intentionally not included in this repository unless redistribution rights are confirmed.

---

# 🤖 Development

The standard CATIA V5 example:

```text
Drawing_Titleblock_Sample1.CATScript
```

was used as a technical reference during development.

Experience with the free:

```text
CATIA V5 ESKD Adaptation 3.0.647
```

was also taken into account, especially its approach to storing reusable user information in CATIA settings.

The scripts were developed using a **vibe-coding workflow** together with **GPT-5.6 Sol by OpenAI**.

The development process used:

- screenshots from GOST standards;
- required field dimensions;
- row dimensions;
- expected geometry;
- CATScript examples;
- the standard CATIA title-block script;
- existing ESKD settings mechanisms;
- iterative testing directly in CATIA V5.

The two main scripts were created in approximately **one working day**.

Developing and debugging comparable functionality manually would likely have required around **five working days**.

---

# 🚀 Possible future development

Possible directions include:

- automatic BOM/specification generation from a 3D assembly;
- automatic engineering lists and schedules;
- automatic revision-table completion;
- automatic Revision Registration Sheet completion;
- engineering change notice generation;
- integration with document revisions;
- PLM attribute integration;
- adaptation of the same logic for 3DEXPERIENCE.

---

# 🧪 Project status

The project has been tested in CATIA V5 using real Drawing documents.

Behavior may differ depending on:

- CATIA V5 release;
- installed Hot Fix;
- corporate Drafting Standard;
- CATIA language;
- CATSettings;
- corporate CATIA environments and templates.

Testing the scripts on a copy of a document before production use is recommended.

---

# ⚠️ Disclaimer

This is an independent community project.

It is:

- not an official Dassault Systèmes product;
- not an official Rosstandart product;
- not an official implementation of GOST standards.

Users are responsible for verifying that generated engineering documentation complies with:

- applicable standards;
- internal company requirements;
- project requirements.

CATIA and 3DEXPERIENCE are trademarks of Dassault Systèmes or its subsidiaries.

---

# 💬 Feedback and contributions

Bug reports, suggestions and development ideas are welcome through **GitHub Issues**.

Topics of particular interest include:

- specifications generated from 3D models;
- revision automation;
- engineering change notices;
- automatic revision tables;

## 🌐 CATIA 3DEXPERIENCE version

A separate version of the project is available for **CATIA 3DEXPERIENCE**.

It has been adapted to the 3DEXPERIENCE architecture, including `DrawingRoot` / `Layout2DRoot`, `VPMRepReference` attributes and IGAGOST settings.

🔗 [CATIA 3DEXPERIENCE — GOST Title Blocks](https://github.com/ivashinpavel07/CATIA-3DEXPERIENCE-GOST-TitleBlocks)

### Main differences in the 3DEXPERIENCE version

- uses `ActiveEditor`;
- supports `DrawingRoot` and `Layout2DRoot`;
- document number is linked to `V_Name`;
- document title/description is linked to `V_description`;
- document revision is linked to `revision`;
- reusable title-block data can be obtained from IGAGOST settings;
- separate `.CATNls` files are used to localize commands and dialog messages;
- title blocks are created without visibly switching the user to Background View.

The CATIA V5 and CATIA 3DEXPERIENCE versions are maintained as separate projects.
- automatic Revision Registration Sheets;
- 3DEXPERIENCE support.

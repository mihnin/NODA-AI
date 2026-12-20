[English](README.md) · **Русский** · [Архитектура](architecture/README.ru.md) · [Интерактивный макет](https://github.com/mihnin/NODA-AI/releases/download/guides-v1/NODA-prototype.zip) · [Видеогид](https://github.com/mihnin/NODA-AI/releases/download/guides-v1/NODA-Guide-RU.mp4)

# NODA AI

**От записи встречи до протокола**

Команда договорилась о сроке. Перед рассылкой вы замечаете, что в стенограмме неверно распознана дата. В NODA её можно исправить до подготовки поручений, экспорта протокола и создания аудиообзора.

[![NODA · Короткая демонстрация](design/preview.png)](https://raw.githubusercontent.com/mihnin/NODA-AI/main/media/NODA-Short-RU.mp4)

**Архив проекта.** Здесь доступны интерактивный макет, разбор архитектуры и видео. Рабочий код приложения и сервера остаётся закрытым. Облачный сервис отключён.

## Зачем приложению две очереди

Flutter хранит незавершённые записи на устройстве. FastAPI разделяет расшифровку и составление протокола. Через Cloud Tasks озвучка может завершиться, когда пользователь уже покинул экран. PostgreSQL хранит состояние работы, а медиафайлы находятся в объектном хранилище.

![NODA · Архитектура](architecture/system-ru.svg)

**[Архитектура](architecture/README.ru.md)** · [Все восемь экранов](design/board.svg) · [Палитра и типографика](design/tokens.json)

## Как посмотреть интерфейс без сервера

[Интерактивный макет](https://github.com/mihnin/NODA-AI/releases/download/guides-v1/NODA-prototype.zip) · Распакуйте ZIP и откройте `NODA/index.html` в браузере. Переключайте экраны стрелками или включите **Show hotspots**. Восемь экранов заполнены примерами. Вход не требуется.

**Recording → Transcript → Meeting memo → Audio and video**

## Видео и субтитры

| Озвучка | Короткое демо | Полный гид | Субтитры |
|---|---|---|---|
| English | [1:07 · MP4](https://raw.githubusercontent.com/mihnin/NODA-AI/main/media/NODA-Short-EN.mp4) | [4:39 · MP4](https://github.com/mihnin/NODA-AI/releases/download/guides-v1/NODA-Guide-EN.mp4) | [Демо](media/NODA-Short-EN.srt) · [Гид](media/NODA-Guide-EN.srt) |
| Русский | [1:12 · MP4](https://raw.githubusercontent.com/mihnin/NODA-AI/main/media/NODA-Short-RU.mp4) | [5:06 · MP4](https://github.com/mihnin/NODA-AI/releases/download/guides-v1/NODA-Guide-RU.mp4) | [Демо](media/NODA-Short-RU.srt) · [Гид](media/NODA-Guide-RU.srt) |

**Главы русского видеогида**

`0:00`  Подготовка встречи  
`0:28`  Документы к встрече  
`1:08`  Запись и загрузка  
`1:25`  Проверка расшифровки  
`2:21`  Правка и экспорт  
`2:52`  Озвучка и подкаст  
`3:33`  Профиль и справка

В роликах показана прежняя версия для Android с английским интерфейсом. Экраны входа, цены и предложения магазина сохранены для истории.

## Авторы

**Дизайн** · MIKHEEVA NATALIIA  
**Разработка приложения** · Mikhnin Aleksei

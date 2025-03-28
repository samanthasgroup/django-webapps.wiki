# 📋 Техническое задание: Samantha Project

---

## 🛠 Django Backend

### 🐞 Исправление багов

| Статус | Задача | Описание | Комментарий |
|--------|--------|----------|-------------|
|        | [#319](https://github.com/samanthasgroup/django-webapps/issues/319) | Ошибка в тестах | |
| ✅     | [#473](https://github.com/samanthasgroup/django-webapps/issues/473) | Обновить DRF | DRF обновлён до актуальной версии. Исправлена логика проверки на уже существующие записи в PersonalInfoViewSet [#607](https://github.com/samanthasgroup/django-webapps/pull/607) |
|        | [#494](https://github.com/samanthasgroup/django-webapps/issues/494) | Отдельное LogEvent для отказа вступить в группу | |

### 🧩 Функциональные задачи

| Статус | Задача | Описание | Комментарий |
|--------|--------|----------|-------------|
|        | [#362](https://github.com/samanthasgroup/django-webapps/issues/362) | Перенос данных из Google Таблиц | |
| 🟩     | [#447](https://github.com/samanthasgroup/django-webapps/issues/447) | Таймеры и статус "Без ответа" | |
| 🟩     | [#504](https://github.com/samanthasgroup/django-webapps/issues/504) | Назначение координатора ментором | |
|        | [#513](https://github.com/samanthasgroup/django-webapps/issues/513) | LogEvent: студент согласился присоединиться к группе | |
|        | [#514](https://github.com/samanthasgroup/django-webapps/issues/514) | Перенести действия координатора с общего списка | |
| ✅     | — | Актуализировать версии пакетов | В большинстве своем все актулизировано при переходе на uv. Ждем теперь обновений от депндабота |
| ✅     | — | Заменить менеджер пакетов на `uv` | Заменён poetry на uv: обновлены команды и окружения для Django и бота, обновлены readme файлы |
| 🟩     | (Miro) | Алерт, если пользователь в статусе слишком долго | |
| 🟩     | (Miro) | Маркировка группы как доступной для донабора | |

---

## 🧑‍💼 Админка Django

| Статус | Задача | Описание | Комментарий |
|--------|--------|----------|-------------|
|        | [#506](https://github.com/samanthasgroup/django-webapps/issues/506) | Улучшение UI и логов координаторов | |
| 🟩     | (Miro) | Рабочие дни координатора (возможность указывать отпуск) | |
| 🟩     | (Miro) | Разделение координаторов по категориям (админка) | |

---

## 🤖 Telegram Bot

| Статус | Задача | Описание | Комментарий |
|--------|--------|----------|-------------|
|        | [#47](https://github.com/samanthasgroup/samanthas-telegram-bot/issues/47) | Добавить тесты для API-клиентов | |
| 🟩     | [#56](https://github.com/samanthasgroup/samanthas-telegram-bot/issues/56) | Просмотр возрастных групп студентов преподавателем | |
|        | [#147](https://github.com/samanthasgroup/samanthas-telegram-bot/issues/147) | Добавить вопрос о часовом поясе для преподавателей | |
|        | [#235](https://github.com/samanthasgroup/samanthas-telegram-bot/issues/235) | Ошибка определения режима общения | |
| 🟩     | [#256](https://github.com/samanthasgroup/samanthas-telegram-bot/issues/256) | Добавить пояснение в приветственное сообщение | |

---

## 📝 Формы и интеграции

| Статус | Задача | Описание | Комментарий |
|--------|--------|----------|-------------|
| 🟩     | (Miro) | Добавить поле "иностранный язык" в анкету волонтёра | |
|        | (Miro) | Экспорт результатов тестов для учителя в Excel | |
|        | (Miro) | Уточнение причины отказа от предложения (DECLINED_OFFER) | |

---

## 👩 Менеджерские задачи

| Статус | Описание |
|--------|----------|
|        | Составление тз и расчет сроков |
|        | Созвоны и синки по текущему |
|        | Проверка приоритетов и актуализация задач в бэклоге |
|        | Обновление документации, презентация новых фич |

---

## 🟩 Приоритетные задачи 

| Раздел | Задача |
|--------|--------|
| Backend | [Таймеры и статус "Без ответа"](https://github.com/samanthasgroup/django-webapps/issues/447) |
| Backend | [Назначение координатора ментором](https://github.com/samanthasgroup/django-webapps/issues/504) |
| Backend | [Алерт по статусам](#-django-backend) |
| Backend | [Маркировка группы для донабора](#-django-backend) |
| Админка | [Рабочие дни координатора](#-админка-django) |
| Админка | [Категории координаторов](#-админка-django) |
| Bot | [Возрастные группы студентов](https://github.com/samanthasgroup/samanthas-telegram-bot/issues/56) |
| Bot | [Приветственное сообщение](https://github.com/samanthasgroup/samanthas-telegram-bot/issues/256) |
| Формы | [Поле "иностранный язык" в анкете](#-формы-и-интеграции) |

---

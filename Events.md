## Events Coordinator

| Событие                                                            | Коммент  |Триггер |
|--------------------------------------------------------------------|----------|----------|
| Applied for the role                                               |      Заполнил заявку    |  Ответил на вопросы в боте. В этот момент статус pending.  Событие по времени.    |
| Joined the common group                                            |  Вступил в координаторскую в ТГ        |     Статус выставляется после прохождения интервью. Действие: куратор нажимает кнопку "Отправил:а памятки и пригласила в группу". После этого статус working below threshold. Ситуационный статус onboarding (событие по времени).  |
| Joined the onboarding group                                        |  Вступил в группу онбординга в ТГ (**упразднить событие**)        | УДАЛИТЬ         |
| Took a new group (not transferred from another coordinator)        |  Собрал новую группу, сам не взял от другого координатора        |   Поменять took на assembled.  Триггерится тем, что группу создали в базе.    |
| The group started classes                                          |    Группа начала занятия     |    Надо нажать на кнопку у группы "Начались занятия" и тогда создастся это событие.     |
| Added student to a group that was already studying                 |    Добавил в уже работающую группу ученика      |     В группу добавляет ученика из базы. После этого у ученика меняется статус и для координатора создается это событие.     |
| Requested that the group be transferred to a different coordinator |     Запросил, чтобы группу передали другому координатору (в случае ухода или перегрузки)     |      УДАЛИТЬ    |
| Transfer canceled (declined or the coordinator changed their mind) |     Передача группы оборвалась     |     УДАЛИТЬ     |
| Transfer of group completed                                        |      Передача группы завершена     |     Действие куратора: на карточке группы меняет координатора.   |
| Received group from another coordinator                            |   Получил группу от другого координатора       |    Действие куратора: на карточке группы меняет координатора.      |
| Gone on leave                                                      |     В отпуске     |    Координатор ставит себе: выяснить, возможно ли реализовать?     |
| Returned from leave                                                      |     Вернулся из отпуска     |    Координатор ставит себе: выяснить, возможно ли реализовать?    |
| Left the project prematurely                                       |     Покинул проект преждевременно     |     Куратор или админ ставит статус на карточке координатора.       |
| Finished working and announced that they are leaving the project   |     Уходит из проекта, все группы закончили/переданы     |     Куратор или админ ставит статус на карточке координатора.      |
| Finished working and announced that they are staying in the project|    Все группы закончили/переданы, остается в проекте в другой роли      |     Куратор или админ ставит статус на карточке координатора.      |
| Expelled from the project                                          |     Исключен из проекта: кем-то из админов по идее (не должно быть возможности снова попасть в проект)    |    Куратор или админ ставит статус на карточке координатора.       |
| Access to corporate resources revoked                              |     Отозвали доступ к Notion, базе, Google account     |     Куратор или админ ставит статус на карточке координатора. (Алёна)     |
| Group finished prematurely                                         |     Группа закончила преждевременно (раньше 4 месяцев)     |   В карточке группы координатор выставляет статус Finished prematurely.      |
| Group studies are finished                                         |      Группа закончила занятия (занимались 4 месяца или дольше)    | В карточке группы координатор выставляет статус Finished (completed the course)           |

Вопросы:
1. Надо по всем событиям проставить триггеры в системе, так как далеко не везде я понимаю, какое действие в системе провоцирует событие.

### Популярные действия у координаторов

Предполагаю, что из тех событий, что триггерятся действиями: **Requested that the group be transferred to a different coordinator**, **Gone on leave**, **Returned from leave**. 
А много событий триггерятся не действиями вообще.

## События и статусы учителей

| Статус                                                            | Коммент  |Триггер |
|--------------------------------------------------------------------|----------|----------|
| Not working, waiting for the group                                            |     Попал в базу, ждет, когда его/ее возьмет координатор    |      Заполнил анкету в боте.    |
| Working                                        |  Ведет группу       |      В карточке     |
| On leave       |     В отпуске. Бывает, что в отпуске — это на две недели. А бывает — завершил занятия с группой и решил несколько месяцев отдохнуть. По идее это на дифференциировать.    |          | 
| Announced that they cannot participate in the project                                       |  Учитель заполнил группу, с ним/ней связался координатор, а учитель ответил, что не сможет участвовать       |          |
| Finished teaching and left the the project        |     Учитель закончил преподавать, но остается в проекте в другой роли     |          | 
| Finished teaching but remains in the project        |     Остается в проекте в любой другой роли (методист или что-то админское)     |          | 
| Banned from the project        |     Исключен из проекта (не должно быть возможности снова попасть в проект) (схоже с Expelled у координаторов — может, есть смысл одинаково назвать или нет?)     |          | 
| All access revoked, accounts closed       |     Отозвали доступ к Notion, Google account, Canva (если была)    |          | 

| Событие                    | Коммент | Триггер |
|----------------------------|---------|---------|
| REGISTERED                 |         |         |
| AWAITING_OFFER            |         |         |
| GROUP_OFFERED             |         |         |
| ACCEPTED_OFFER            |         |         |
| VALIDATED                 |         |         |
| DECLINED_OFFER            |         |         |
| TENTATIVE_GROUP_DISCARDED |         |         |
| GROUP_CONFIRMED           |         |         |
| STUDY_START               |         |         |
| HOSTED_SPEAKING_CLUB      |         |         |
| REQUESTED_TRANSFER        |         |         |
| TRANSFERRED               |         |         |
| TRANSFER_CANCELED         |         |         |
| LEFT_PREMATURELY          |         |         |
| FINISHED_AND_LEAVING      |         |         |
| FINISHED_AND_STAYING      |         |         |
| EXPELLED                  |         |         |
| ACCESS_REVOKED            |         |         |
| GROUP_ABORTED             |         |         |
| GROUP_FINISHED            |         |         |
| GONE_ON_LEAVE             |         |         |
| RETURNED_FROM_LEAVE       |         |         |



Вопросы:
1. Мы можем сделать роли преподавателям? Например, методист, учитель замены, преподаватель спикингов и т. д. Или такие роли/тэги можно на лету делать? Они ни на что не влияют, просто для информации.
2. В отпуске — возможно добавить новый статус "в длительном отпуске" (On pause). В условиях дефицита учителей, это может быть полезно, чтобы связываться с такими, кто не совсем закончил участие, а просто взял паузу.
3. Тот же вопрос с триггерами.

## События и статусы учеников

| Статус                                                           | Коммент  |Триггер |
|--------------------------------------------------------------------|----------|----------|
|  Requires oral interview |    Нужна встреча с учителем (когда совсем неясно, что с уровнем языка)    |         |
| Not studying, waiting for a group  |   Попал в базу, ждет, когда распределят в группу     |          |
| Studying in a group      |     Учится    |          | 
| On leave  |    В отпуске (не поняла?)     |          |
| Left the project prematurely |    Ушел до окончания работы группы     |          |
| Completed the course and left the project |     Группа ученика закончила занятия    |          |
| Banned from the project |     Исключен из проекта (не должно быть возможности снова попасть в проект)    |          |

| Событие                    | Коммент | Триггер |
|----------------------------|---------|---------|
| REGISTERED                 |         |         |
| AWAITING_OFFER            |         |         |
| GROUP_OFFERED             |         |         |
| ACCEPTED_OFFER            |         |         |
| DECLINED_OFFER            |         |         |
| TENTATIVE_GROUP_DISCARDED |         |         |
| GROUP_CONFIRMED           |         |         |
| STUDY_START               |         |         |
| MISSED_CLASS_NOTIFIED     |         |         |
| MISSED_CLASS_SILENTLY     |         |         |
| REQUESTED_TRANSFER        |         |         |
| TRANSFERRED               |         |         |
| TRANSFER_CANCELED         |         |         |
| LEFT_PREMATURELY          |         |         |
| EXPELLED                  |         |         |
| FINISHED_AND_LEAVING      |         |         |
| GROUP_ABORTED             |         |         |
| GROUP_FINISHED            |         |         |
| GONE_ON_LEAVE             |         |         |
| RETURNED_FROM_LEAVE       |         |         |



Вопросы:
1. Не поняла про On leave для ученика — не лишний?

## События групп

| Событие                                                            | Коммент  |Триггер |
|--------------------------------------------------------------------|----------|----------|
|  Pending |   Не знаю, что имеется в виду(   |         |
| Group confirmed, awaiting start of classes  |   Группа собрана: есть учитель и ученики. Осталось начать занятия. Статус не должен стоять дольше 2—3 недель. Обычно до 2 недель.   |    Слить с pending.      |
| Working, everything is OK     |    Группа работает    |          | 
| Finished prematurely  |    Закончила работать раньше 4 месяцев     |          |
| Finished (completed the course) |    Тут completed the course далеко не для всех групп. Просто считаем, что 4 месяца и больше прозанималась, значит этот статус.     |          |

| Событие                          | Коммент | Триггер |
|----------------------------------|---------|---------|
| FORMED                           |         |         |
| CONFIRMED                        |         |         |
| STARTED                          |         |         |
| ABORTED                          |         |         |
| FINISHED                         |         |         |
| COORDINATOR_REQUESTED_TRANSFER   |         |         |
| STUDENT_REQUESTED_TRANSFER       |         |         |
| TEACHER_REQUESTED_SUBSTITUTION  |         |         |


Вопросы
1. Совсем не поняла, что такое Pending, может, что-то связанное с работой алгоритма предполагалось?
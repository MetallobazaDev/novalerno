# NOVALERNO

[English](#english) · [Русский](#русский)

## English

**Education platform in development · Python, SQLite, HTML, CSS and JavaScript**

I teach English and programming. When a student submits an exercise, I still need to decide whether they understood the topic. NOVALERNO keeps the submission, teacher review and progress decision separate.

### One programming assignment

1. A teacher picks the pace of the course and checks the current topic.
2. The student works through the material and submits an independent attempt.
3. The teacher reviews the solution. A retry sends the learner back to the task. A pass records completion.
4. The next lesson can start with the unresolved exercise or move on to the next topic.

### Four views of the same lesson

| Role | Main task |
| --- | --- |
| Student | Open the material and check what needs another attempt. |
| Teacher | Review work and decide when to advance. |
| Parent | Follow the learner’s progress. |
| Administrator | Coordinate schedules and teaching assignments. |

### Module map

- **Programming** — `code_pacing.py` tracks course plans, attempts and completion. `advanced_ide.py` contains the programming workspace.
- **Exam preparation** — `nmt.py` organizes theory, questions, mock exams, attempts and results for the Ukrainian entrance test.
- **Learning support** — `topic_diagnostics.py` and `adaptive_practical.py` cover topic checks and targeted practice.
- **Homework** — `homework_files.py` handles attachments. A separate worker processes files.
- **Platform** — Python renders HTML on the server. SQLite stores records. Browser scripts handle interactive controls.

**Publication scope.** This case study describes ongoing development. Source code, student records, course materials and live integrations are excluded.

## Русский

**Образовательная платформа в разработке · Python, SQLite, HTML, CSS и JavaScript**

Я преподаю английский и программирование. Когда ученик сдаёт упражнение, мне ещё предстоит понять, усвоил ли он тему. В NOVALERNO отправка решения, проверка преподавателем и зачёт темы разделены.

### Путь задания по программированию

1. Преподаватель выбирает темп курса и смотрит, на какой теме остановился ученик.
2. Ученик разбирает материал и отправляет самостоятельное решение.
3. Преподаватель проверяет работу. Если нужна доработка, ученик возвращается к задаче. После зачёта система отмечает тему пройденной.
4. На следующем занятии можно разобрать оставшуюся ошибку или перейти к новой теме.

### Одно занятие глазами четырёх участников

| Роль | Основная задача |
| --- | --- |
| Ученик | Открыть материал и увидеть, что нужно доработать. |
| Преподаватель | Проверить решение и решить, когда двигаться дальше. |
| Родитель | Следить за прогрессом ребёнка. |
| Администратор | Согласовать расписание и распределить занятия между преподавателями. |

### Карта модулей

- **Программирование.** `code_pacing.py` ведёт учебный план, попытки и зачёты. В `advanced_ide.py` реализована рабочая среда для написания кода.
- **Подготовка к НМТ.** `nmt.py` объединяет теорию, вопросы, пробные экзамены, историю попыток и результаты.
- **Дополнительная практика.** `topic_diagnostics.py` и `adaptive_practical.py` отвечают за проверку знаний по теме и подбор упражнений.
- **Домашние задания.** `homework_files.py` принимает вложения, а отдельный обработчик занимается файлами.
- **Платформа.** Сервер на Python формирует HTML, SQLite хранит записи, JavaScript отвечает за интерактивные элементы.

**Что опубликовано.** Это описание проекта в разработке. Исходный код, данные учеников, учебные материалы и рабочие интеграции остаются закрытыми.

---

[Portfolio · Все проекты](https://github.com/MetallobazaDev)

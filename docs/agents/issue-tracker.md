# GitHub Issues

Задачи и спецификации хранятся в `XTRU-IT/massage_Krasilnik`.
Запускай `gh` из корня репозитория. Перед первой публикацией за сессию
проверь цель через `gh repo view --json nameWithOwner`.
Если репозиторий другой, уточни его у пользователя.

## Работа с задачами

- Создать задачу или опубликовать спецификацию — `gh issue create --title "..." --body-file -`.
- Прочитать задачу — `gh issue view <n> --json number,title,body,labels,comments`.
- Найти открытые задачи — `gh issue list --state open`. Для фильтра добавь `--label`.
- Связать подзадачу — `gh issue edit <parent> --add-sub-issue <child>`.
- Указать зависимость — `gh issue edit <child> --add-blocked-by <blocker>`.
- Начинай работу, когда все блокирующие задачи закрыты.
- Обновить метки — `gh issue edit <n> --add-label "..." --remove-label "..."`.
- Перед закрытием оставь пояснение через `gh issue comment <n> --body "..."`,
  затем выполни `gh issue close <n>`.

## Pull requests

**PRs as a request surface: no.**

Внешние PR не входят в очередь разбора задач.

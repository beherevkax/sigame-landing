# Issue tracker: GitHub

Задачи и спеки этого репозитория живут в GitHub Issues (репозиторий `beherevkax/sigame-landing`). Все операции — через `gh` CLI.

## Конвенции

- **Создать задачу**: `gh issue create --title "..." --body "..."`. Для многострочного тела — heredoc.
- **Прочитать задачу**: `gh issue view <number> --json number,title,body,labels,comments`.
- **Список задач**: `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` с фильтрами `--label` и `--state` по ситуации.
- **Сделать задачу подзадачей родителя**: `gh issue create --parent <parent> ...` или после создания `gh issue edit <parent> --add-sub-issue <child>` (gh 2.94+). Старые версии gh: `gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>` (database id, см. **Блокировки** ниже). Если sub-issues недоступны — напиши `Part of #<parent>` в начале тела дочерней задачи.
- **Комментарий**: `gh issue comment <number> --body "..."`
- **Метки**: `gh issue edit <number> --add-label "..."` / `gh issue edit <number> --remove-label "..."`
- **Закрыть**: `gh issue close <number> --comment "..."`

Репозиторий `gh` определяет сам по `git remote` внутри клона.

## Pull requests как поверхность запросов

**PRs as a request surface: no.** _(Поставь `yes`, если репозиторий считает внешние PR фичереквестами; этот флаг читает `/triage`.)_

При `yes` PR проходят те же метки и состояния, что и задачи, через аналоги `gh pr`:

- **Прочитать PR**: `gh pr view <number> --comments`, диф — `gh pr diff <number>`.
- **Внешние PR для триажа**: `gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`.
- **Комментарий / метки / закрытие**: `gh pr comment`, `gh pr edit --add-label`/`--remove-label`, `gh pr close`.

У GitHub единая нумерация у задач и PR: голое `#42` может быть и тем и другим — уточняй через `gh pr view 42`, затем `gh issue view 42`.

## Когда скилл говорит «publish to the issue tracker»

Создай GitHub issue.

## Когда скилл говорит «fetch the relevant ticket»

Прочитай задачу, как описано в **Прочитать задачу** выше.

## Операции wayfinder

Использует `/wayfinder`. **Карта** — один issue, **дочерние** issues — тикеты.

- **Карта**: одиночный issue с меткой `wayfinder:map`, в теле — Notes / Decisions-so-far / Fog. `gh issue create --label wayfinder:map`.
- **Дочерний тикет**: issue, привязанный к карте как sub-issue (см. **Сделать задачу подзадачей родителя**). Где sub-issues недоступны — добавь тикет в task list в теле карты и поставь `Part of #<map>` в начале его тела. Метки: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Взятым тикетом назначается ведущий его разработчик.
- **Блокировки**: нативные зависимости GitHub Issues. Ребро: `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`, где `<blocker-db-id>` — числовой **database id** блокера (`gh api repos/<owner>/<repo>/issues/<n> --jq .id`; это не `#number` и не `node_id`). Живой гейт — `issue_dependencies_summary.blocked_by` (только открытые блокеры). Где зависимости недоступны — строка `Blocked by: #<n>, #<n>` в начале тела тикета. Тикет разблокирован, когда каждый блокер закрыт.
- **Frontier query**: возьми открытых детей карты (`gh issue list --state open`, ограничившись sub-issues/task list карты), убери тикеты с открытым блокером (`issue_dependencies_summary.blocked_by > 0` или открытая задача в строке `Blocked by`) и с assignee; выигрывает первый по порядку карты.
- **Claim (взять)**: `gh issue edit <n> --add-assignee @me` — первая запись в сессии.
- **Resolve (закрыть)**: `gh issue comment <n> --body "<answer>"`, затем `gh issue close <n>`, затем добавь в Decisions-so-far карты указатель на контекст (gist + ссылка).

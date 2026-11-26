# NooRules Video

Сценарии, генерация медиа, Higgsfield и Remotion.

## Установка в Codex

```sh
codex plugin marketplace add git@github.com:EgorPaleev/noo-video.git
codex plugin add noorules-video@noorules-video
```

Откройте проект и один раз вызовите `$noo-video-setup`. Затем начните новый чат в этом проекте. Для обычной задачи сначала согласуйте план, посмотрите способ исполнения и напишите «запускай». Точечный запрос с понятным результатом можно выполнить сразу. Для явного входа используйте `$noo-video-task`.

## Установка в Claude Code

```sh
claude plugin marketplace add git@github.com:EgorPaleev/noo-video.git
claude plugin install noorules-video@noorules-video --scope project
```

В новой сессии вызовите `/noorules-video:noo-video-task`.

Навыки и материалы лежат в `plugins/noorules-video/` и готовы к установке из этого репозитория.

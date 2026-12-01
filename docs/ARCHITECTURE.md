# Архитектура ChatGPT Remote Hands

## Поток данных — push events

1. ChatGPT или write-capable канал записывает push-bridge/command.json со статусом ready в приватный operational repository.
2. Push по push-bridge/command.json запускает GitHub Actions.
3. Workflow checkout-ит точный commit SHA, получает короткоживущий OIDC JWT с audience termux-push-bridge и отправляет через tunnl.gg event metadata вместе с точным command.json из этого checkout.
4. Termux listener проверяет RS256/JWKS, issuer, audience, repository, ref, event_name=push, временные claims и jti; затем валидирует вложенную команду. Старые workflow поддерживаются через fallback чтения command.json по SHA.
5. Persistent replay/sequence state защищает от повторного исполнения и конкурентных команд.
6. До запуска shell Termux публикует `awaiting_approval` и ждёт отдельный push с теми же ID, sequence, командой и timeout, но `approval=approved`; `rejected` фиксирует отмену.
7. Worker выполняет bash -lc в HOME Termux с timeout.
8. Termux публикует только result.json. Он является авторитетной записью результата; command.json не переписывается для acknowledgement, чтобы не создавать лишний GitHub push/Actions run.
9. ChatGPT читает result.json, сверяет ID/sequence/status и решает, нужна ли следующая команда.

Новая команда поступает только по push event. HTTP 202 означает принятие события, а не завершение shell execution. Туннельный health ping поддерживает доступность соединения.

## Компоненты

- Python listener: loopback-only HTTP server на 127.0.0.1:18767.
- OIDC verifier: PyJWT/JWKS, RS256, issuer, audience, repository/ref/event claims, timestamps, jti.
- Mailbox client: GitHub Contents API; локальный token из gh auth token используется только в памяти.
- Protocol parser: строгая схема shell envelope, ID/sequence/status/timeout/command length.
- ReplayState: атомарный persistent state, replay protection, idempotent result cache.
- Executor: subprocess.run(["bash","-lc", command]) с timeout, stdout, stderr и exit code.
- Lifecycle CLI: start/stop/status/logs для listener.
- Tunnel manager: отдельный SSH reverse tunnel supervisor, stable URL, pinned host key, bounded exponential reconnect backoff, health keepalive и принудительное завершение зависшего SSH child при провале health check.
- Operational template: push-triggered workflow, command/result mailbox, tunnel-url.txt.
- Installer: native Termux ARM64 bootstrap, private repo, GitHub CLI authorization, dedicated SSH key, tunnel registration.

## Формат mailbox

command.json содержит version, id, sequence, status=ready, operation=shell, approval, timeout_seconds и command (до 20 000 символов).

result.json содержит matching id/sequence, terminal status, timestamps, exit_code, stdout, stderr и error.

Tunnel URL хранится в push-bridge/tunnel-url.txt. Workflow запускается только при изменении push-bridge/command.json, поэтому обновление tunnel URL не создаёт цикл запуска.

## Права и границы

Shell выполняется с правами Termux app user. Это полноценное исполнение команд внутри Android sandbox, но не root и не удалённый рабочий стол. Write access к push-bridge/command.json фактически даёт command authority над Termux user account. Operational repo обязан быть private.

Actions permissions:
- contents: read — checkout private repository;
- id-token: write — OIDC token.

Termux использует локальную GitHub CLI authorization с Contents read/write для чтения команды и публикации результата. Токен не передаётся в webhook и не записывается в Bridge config.

## Хранилище

Публичный репозиторий: только generic source, templates, docs, tests.
Локальный Android: config, replay state, logs, PID, dedicated SSH private key, GitHub CLI credential (управляется gh).
Private operational repo: workflow, command/result mailbox, tunnel URL.
GitHub Actions: короткоживущий OIDC JWT только во время run.

## Статус и дальнейшие проверки

Unit tests и CI проверяют protocol, shell executor, state, OIDC claims и webhook acceptance. Это не заменяет clean install и end-to-end проверку на отдельном Termux устройстве с реальным tunnl.gg, GitHub API и write/read integration channel.

До релиза нужны:
- clean Termux ARM64 install;
- реальный GitHub auth и private repo bootstrap;
- реальная команда от push event до result mailbox;
- проверка отказов OIDC, replay, timeout, non-zero exit, concurrent command;
- reconnect tunnel и восстановление после перезапуска Android;
- безопасный resume installer и background lifecycle.

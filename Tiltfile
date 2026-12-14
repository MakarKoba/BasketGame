# Tell Tilt to use the local compose file
docker_compose('docker-compose.local.yaml', project_name='basketgame-local')

# --- BOT SERVICE CONFIGURATION ---
# docker_build(
#     'bot:local',
#     context='./services/bot',
#     dockerfile='./services/bot/Dockerfile',
#     target='development',
#     live_update=[
#         sync('./services/bot/src', '/app/src'),
#         sync('./services/bot/locales', '/app/locales'),
#         sync('./services/bot/alembic', '/app/alembic'),
#         sync('./services/bot/alembic.ini', '/app/alembic.ini'),
#         # Re-sync dependencies if uv files change
#         run(
#             'uv sync --frozen',
#             trigger=[
#                 './services/bot/pyproject.toml',
#                 './services/bot/uv.lock',
#             ],
#         ),
#         restart_container()
#
#     ],
# )

# --- USERSAPI SERVICE CONFIGURATION ---
# docker_build(
#     'userapi:local',
#     context='./services/userapi',
#     dockerfile='./services/userapi/Dockerfile',
#     target='development',
#     live_update=[
#         sync('./services/userapi/src', '/app/src'),
#         sync('./services/userapi/alembic', '/app/alembic'),
#         sync('./services/userapi/alembic.ini', '/app/alembic.ini'),
#         # Re-sync dependencies if uv files change inside usersapi
#         run(
#             'uv sync --frozen',
#             trigger=[
#                 './services/userapi/pyproject.toml',
#                 './services/userapi/uv.lock',
#             ],
#         ),
#         # Automatically run alembic migrations inside API container
#         run(
#             'uv run alembic upgrade head',
#             trigger=['./services/userapi/alembic/versions'],
#         ),
#         restart_container()
#     ],
# )

# --- COMPETITION SERVICE CONFIGURATION ---
docker_build(
    'competition:local',
    context='./services',
    dockerfile='./services/competition/Dockerfile',
    only=['competition', 'models'],
    live_update=[
        sync('./services/competition/src', '/app/src'),
        sync('./services/competition/alembic', '/app/alembic'),
        sync('./services/competition/alembic.ini', '/app/alembic.ini'),
        sync('./services/models/src', '/models/src'),
        run(
            'uv sync --frozen --no-dev',
            trigger=[
                './services/competition/pyproject.toml',
                './services/competition/uv.lock',
                './services/models/pyproject.toml',
            ],
        ),
        restart_container()
    ],
)

# --- ADMIN SERVICE CONFIGURATION ---
docker_build(
    'admin:local',
    context='./services',
    dockerfile='./services/admin/Dockerfile',
    only=['admin', 'models'],
    live_update=[
        sync('./services/admin/src', '/app/src'),
        sync('./services/admin/alembic', '/app/alembic'),
        sync('./services/admin/alembic.ini', '/app/alembic.ini'),
        sync('./services/models/src', '/models/src'),
        run(
            'uv sync --frozen',
            trigger=[
                './services/admin/pyproject.toml',
                './services/admin/uv.lock',
                './services/models/pyproject.toml',
            ],
        ),
        restart_container()
    ],
)

# --- WEB (FRONTEND) SERVICE CONFIGURATION ---
docker_build(
    'web:local',
    context='./services/web',
    dockerfile='./services/web/Dockerfile.dev',
    live_update=[
        # Синхронизируем исходный код фронтенда для hot-reload
        sync('./services/web/src', '/app/src'),

        # Если вы установите новые npm-пакеты, Tilt автоматически пересоберет контейнер
        run(
            'npm ci',
            trigger=[
                './services/web/package.json',
                './services/web/package-lock.json',
            ],
        ),
        # Перезапускаем контейнер при изменении глобальных конфигураций Vite / TS
        run(
            'echo "Config updated"',
            trigger=[
                './services/web/vite.config.ts',
                './services/web/tsconfig.json',
            ],
        ),
        restart_container()
    ],
)

# Установка Codex в Node.js

## Предварительные требования
- **Node.js** версии 22 или новее. CLI написан на Rust, но обёртка использует ESM и тестируется с Node.js 22+.
- **pnpm** 10.8.1 или новее (совместим с `packageManager` монорепозитория).
- **Git** с доступом к GitHub для клонирования и получения исходников.

## Варианты установки

### 1. Использование опубликованного npm-пакета
Если вы устанавливаете официальный релиз `@openai/codex`:

```bash
pnpm add -g @openai/codex            # глобальная установка
# либо локально в проект
pnpm add -D @openai/codex
```

После этого:

- Глобальный CLI доступен как `codex` из любого каталога.
- Внутри проекта используйте `pnpm exec codex ...` или добавьте npm-скрипт:
  ```json
  {
    "scripts": {
      "codex": "codex"
    }
  }
  ```
  и вызывайте `pnpm run codex -- <аргументы>`.

### 2. Установка напрямую из GitHub без локального клона
Если пакет ещё не опубликован, можно подтянуть CLI из GitHub-тэга или вашей форки:

```bash
pnpm add -D git+https://github.com/<ваш-github-аккаунт>/codex.git#codex-cli
```

Команда `pnpm exec codex --help` удостоверится, что бинари подтянулись корректно.

### 3. Локальная установка из клона репозитория
Этот путь удобен для разработки и тестирования собственных изменений.

1. Клонируйте репозиторий и обновите подмодули (если есть):
   ```bash
   git clone https://github.com/<ваш-github-аккаунт>/codex.git
   cd codex
   ```
2. Подготовьте pnpm (один раз на рабочей машине):
   ```bash
   corepack enable
   corepack prepare pnpm@10.8.1 --activate
   ```
3. Гидрируйте зависимости CLI и скачайте нативные бинарии:
   ```bash
   cd codex-cli
   pnpm install
   python scripts/install_native_deps.py .
   ```
   Скрипт скачает артефакты GitHub Actions и заполнит каталог `vendor/` нативными бинарями (CLI и `ripgrep`).
4. Свяжите CLI с глобальным pnpm, чтобы команда `codex` была доступна во всех сессиях терминала:
   ```bash
   pnpm link --global
   ```
   Теперь глобальный каталог pnpm добавит исполняемый файл `codex`.
5. (Опционально) Работайте из клона, не устанавливая глобально:
   ```bash
   pnpm --dir codex-cli exec node bin/codex.js --help
   ```
   либо добавьте в корневой `package.json` скрипт `"codex": "pnpm --dir codex-cli exec node bin/codex.js"`.

## Запуск и проверка CLI
После любого из способов установки выполните проверку:

```bash
codex --version       # для глобальной установки/линка
# или
pnpm exec codex --version
```

Перед запуском команд установите ключ API:

```bash
export OPENAI_API_KEY="sk-..."
```

Примеры запуска:

```bash
codex                    # интерактивный режим
codex "объясни этот репозиторий"   # однократный запрос
codex --approval-mode full-auto "создай todo-приложение"
```

CLI будет использовать директорию текущего проекта, поэтому убедитесь, что запускаете его из корня репозитория, в котором Codex должен работать.

## Использование в Node.js-проектах
1. Добавьте CLI и/или SDK в зависимости проекта:
   ```bash
   pnpm add -D git+https://github.com/<ваш-github-аккаунт>/codex.git#codex-cli
   pnpm add git+https://github.com/<ваш-github-аккаунт>/codex.git#sdk
   ```
2. Создайте npm-скрипт для удобного вызова CLI:
   ```json
   {
     "scripts": {
       "codex": "codex"
     }
   }
   ```
3. Запускайте CLI в CI или локально через `pnpm run codex -- <аргументы>` или напрямую `pnpm exec codex ...`.

## Обновление
Для обновления до новой версии повторите установку с указанием нужного тэга/версии:

```bash
pnpm add -D git+https://github.com/<ваш-github-аккаунт>/codex.git#v0.6.0
```

При локальной установке достаточно повторно запустить `python scripts/install_native_deps.py .` — скрипт скачает последние бинарные артефакты.

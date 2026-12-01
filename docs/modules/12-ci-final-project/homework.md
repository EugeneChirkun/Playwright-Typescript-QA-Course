# Домашнее задание: Модуль 12

## Цель домашнего задания

Работа выполняется в [репозитории домашних заданий](https://github.com/EugeneChirkun/Pw-Ts-Qa-Hw), а не в репозитории документации курса.

Завершить курс: подготовить финальный проект на Playwright и TypeScript и подключить его к GitHub Actions.

Вам нужно до начала работы обновить ветку модуля 12 из личной ветки `student/{student-name-slug}/master`, создать или обновить workflow, обеспечить запуск typecheck и тестов, подготовить итоговые UI- и API-примеры, заполнить `homework/module-12-ci-final-project/result.md` и открыть итоговый PR в личную ветку `student/{student-name-slug}/master`.

Практическая работа выполняется в репозитории домашних заданий, а не в репозитории документации курса.

## Задание 1. Подготовить ветку модуля 12

```bash
git fetch origin

git switch student/{student-name-slug}/master
git pull origin student/{student-name-slug}/master

git switch student/{student-name-slug}/module-12-ci-final-project
git merge origin/student/{student-name-slug}/master
git push
```

## Задание 2. Проверить scripts в package.json

Откройте `package.json`. В нем должны быть scripts, похожие на следующие:

```json
{
  "scripts": {
    "test": "playwright test",
    "test:headed": "playwright test --headed",
    "test:ui": "playwright test --ui",
    "report": "playwright show-report",
    "typecheck": "tsc --noEmit"
  }
}
```

Не ломайте существующие scripts. Если команды проекта уже имеют другие имена, согласуйте workflow с ними.

## Задание 3. Создать workflow GitHub Actions

Создайте файл:

```text
.github/workflows/playwright.yml
```

Добавьте workflow:

```yaml
name: Playwright Tests

on:
  push:
    branches:
      - master
      - 'student/*/master'
  pull_request:
    branches:
      - 'student/*/master'

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Setup Node.js
        uses: actions/setup-node@v7
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run TypeScript typecheck
        run: npm run typecheck

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      - name: Run Playwright tests
        run: npm run test

      - name: Upload Playwright report
        if: ${{ !cancelled() }}
        uses: actions/upload-artifact@v7
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 7
```

Если `git push` отклонён с сообщением о том, что не хватает права `workflow`, обновите права GitHub CLI командой `gh auth refresh -s workflow` или обратитесь к преподавателю.

## Задание 4. Подготовить финальную структуру проекта

Создайте или обновите:

```text
tests/module-12/final-ui.spec.ts
tests/module-12/final-api.spec.ts
homework/module-12-ci-final-project/result.md
```

Переиспользуйте Page Objects из модуля 09, fixtures из модуля 10 (`src/fixtures/`), тестовые данные и API-клиент из модуля 11. Не дублируйте код без необходимости.

## Задание 5. Подготовить итоговый UI-тест

В `tests/module-12/final-ui.spec.ts` создайте читаемый UI-тест для Sauce Demo, который:

- получает `loginPage` и `inventoryPage` из fixtures модуля 10;
- входит как `standardUser` из `src/test-data/users.ts`;
- добавляет в корзину два товара;
- проверяет, что на значке корзины `2`.

## Задание 6. Подготовить итоговый API-тест

В `tests/module-12/final-api.spec.ts` создайте API-тест, который:

- использует fixture `request` из Playwright;
- вызывает `getPostById()` или `createPost()` из `src/api/posts.api.ts`;
- проверяет статус через `await expect(response).toBeOK()` или внутри API-клиента;
- проверяет поля типизированного ответа.

Допустимый учебный API:

```text
https://jsonplaceholder.typicode.com
```

## Задание 7. Выполнить локальные проверки

```bash
npm ci
npm run typecheck
npm run test
```

Все тесты должны проходить, включая тесты модулей 07–11. Если Sauce Demo или JSONPlaceholder временно недоступны, повторите запуск позже: недоступность внешнего сайта не повод отключать тест.

## Задание 8. Отправить изменения и проверить CI

```bash
git status
git add .
git commit -m "Complete module 12 CI and final project"
git push
```

Откройте PR со следующими ветками:

```text
base: student/{student-name-slug}/master
compare: student/{student-name-slug}/module-12-ci-final-project
```

Не открывайте PR в общий `master` репозитория: домашние задания принимаются только в вашу личную ветку `student/{student-name-slug}/master`.

Проверьте результат GitHub Actions в PR. Если запуск упал, найдите ошибочный step, скачайте artifact `playwright-report`, исправьте причину и снова отправьте изменения. PR принимается только с успешной проверкой.

## Задание 9. Заполнить result.md

В `homework/module-12-ci-final-project/result.md` укажите:

- имя текущей ветки;
- созданные и обновленные файлы;
- выполненные команды;
- результаты `npm ci`, `npm run typecheck` и локального `npm run test`;
- запустился ли GitHub Actions и успешно ли он завершился;
- ссылку на artifact с HTML report или пояснение, если он недоступен;
- короткое объяснение CI, workflow GitHub Actions и artifact;
- краткое описание итоговых UI- и API-тестов;
- возникшие сложности;
- вопросы для итогового ревью.

## Критерии приёмки

Финальный проект принимается, если выполнены все пункты:

- [ ] Ветка модуля 12 обновлена из личной ветки `student/{student-name-slug}/master` до начала работы.
- [ ] Workflow `.github/workflows/playwright.yml` создан, и проверка GitHub Actions в PR завершилась успешно.
- [ ] Artifact `playwright-report` доступен в запуске GitHub Actions.
- [ ] `npm run typecheck` и `npm run test` проходят локально.
- [ ] Итоговый UI-тест использует Page Objects и fixtures для Sauce Demo.
- [ ] Итоговый API-тест использует API-клиент и типизированный ответ.
- [ ] Тесты модулей 07–11 продолжают проходить.
- [ ] `homework/module-12-ci-final-project/result.md` заполнен.
- [ ] PR открыт в личную ветку `student/{student-name-slug}/master`.
- [ ] В Git нет `node_modules`, сгенерированных отчетов и файлов из `playwright/.auth/`.
- [ ] В коде нет реальных учетных данных.
- [ ] В общих материалах нет настоящих имен студентов.

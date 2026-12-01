# Домашнее задание: Модуль 10

## Цель домашнего задания

Работа выполняется в [репозитории домашних заданий](https://github.com/EugeneChirkun/Pw-Ts-Qa-Hw), а не в репозитории документации курса.

Цель — закрепить работу с fixtures, организацией тестовых данных и подготовкой авторизации в Playwright на учебном магазине Sauce Demo.

Вам нужно обновить ветку модуля из личной ветки `student/{student-name-slug}/master`, создать test data и custom fixture, подключить Page Object через fixture, подготовить auth setup, заполнить `homework/module-10-fixtures-test-data-auth/result.md`, выполнить проверки и открыть PR в личную ветку `student/{student-name-slug}/master`.

Работа выполняется в репозитории домашних заданий `Pw-Ts-Qa-Hw`, а не в репозитории материалов курса.

## Задание 1. Подготовить ветку модуля 10

```bash
git fetch origin

git switch student/{student-name-slug}/master
git pull origin student/{student-name-slug}/master

git switch student/{student-name-slug}/module-10-fixtures-test-data-auth
git merge origin/student/{student-name-slug}/master
git push
```

Убедитесь, что merge завершился без неразрешенных конфликтов.

## Задание 2. Создать файлы

Создайте или обновите следующую структуру в репозитории домашних заданий:

```text
src/test-data/users.ts
src/fixtures/pages.fixture.ts
tests/module-10/auth.setup.ts
tests/module-10/fixtures-auth.spec.ts
tests/module-10/inventory.auth.spec.ts
homework/module-10-fixtures-test-data-auth/result.md
```

Если каких-либо каталогов нет, создайте их.

## Задание 3. Подготовить тестовые данные

В `src/test-data/users.ts` создайте и экспортируйте:

- `type UserKind = 'standard' | 'locked' | 'problem'`;
- `interface TestUser` с полями `username`, `password` и `kind`;
- `standardUser` (`standard_user`);
- `lockedOutUser` (`locked_out_user`);
- `problemUser` (`problem_user`);
- массив `users`.

Пароль у всех — `secret_sauce`. Это публичные учебные данные Sauce Demo; настоящие пароли в код не добавляйте.

## Задание 4. Создать custom fixture для Page Objects

В `src/fixtures/pages.fixture.ts` создайте через `test.extend` custom fixtures `loginPage` и `inventoryPage` для Page Objects из модуля 09.

Экспортируйте custom `test` и `expect`.

## Задание 5. Написать тест с fixture

В `tests/module-10/fixtures-auth.spec.ts` создайте два теста, которые импортируют custom `test` и пользователей из `src/test-data/users.ts`:

- `lockedOutUser` видит сообщение `Sorry, this user has been locked out.`;
- `standardUser` входит, добавляет `Sauce Labs Backpack` в корзину через `inventoryPage`, и на значке корзины появляется `1`.

Не создавайте Page Objects вручную: их предоставляют fixtures.

## Задание 6. Подготовить auth setup

В `tests/module-10/auth.setup.ts` создайте setup-тест, который:

- импортирует `LoginPage` и `standardUser`;
- открывает страницу входа и входит как `standardUser`;
- дожидается адреса `inventory.html`;
- сохраняет состояние в файл:

```text
playwright/.auth/standard-user.json
```

## Задание 7. Обновить `.gitignore`

Убедитесь, что `.gitignore` содержит:

```text
playwright/.auth/
```

Не добавляйте созданные auth-файлы в Git.

## Задание 8. Подключить сохраненное состояние

В `playwright.config.ts` замените только массив `projects` так, как показано в уроке: проекты `setup`, `chromium` и `chromium-auth`. Остальные настройки не меняйте.

В `tests/module-10/inventory.auth.spec.ts` напишите тест, который открывает `https://www.saucedemo.com/inventory.html` без формы входа и проверяет заголовок `Products`.

## Задание 9. Запустить проверки

```bash
npm run typecheck
npm run test
```

Все тесты должны проходить, включая тесты из модулей 07–09. В выводе убедитесь, что проект `setup` выполнился перед `chromium-auth`.

## Задание 10. Заполнить `result.md`

В `homework/module-10-fixtures-test-data-auth/result.md` укажите:

- имя текущей ветки;
- созданные и обновленные файлы;
- выполненные команды;
- результат `npm run typecheck`;
- запускались ли тесты и каков результат;
- краткое объяснение fixture и custom fixture;
- краткое объяснение `test.extend`;
- краткое объяснение организации тестовых данных;
- краткое объяснение `storageState`;
- почему auth-файлы нельзя добавлять в Git;
- возникшие вопросы или проблемы.

## Задание 11. Создать commit, отправить изменения и открыть PR

```bash
git status
git add .
git commit -m "Complete module 10 fixtures test data auth homework"
git push
```

Откройте PR со следующими ветками:

```text
base: student/{student-name-slug}/master
compare: student/{student-name-slug}/module-10-fixtures-test-data-auth
```

Не открывайте PR в общий `master` репозитория: домашние задания принимаются только в вашу личную ветку `student/{student-name-slug}/master`.

## Ожидаемый результат

- Ветка модуля 10 обновлена из личной ветки `student/{student-name-slug}/master` до начала работы.
- Создан файл с тестовыми данными.
- Созданы custom fixtures `loginPage` и `inventoryPage` в `src/fixtures/`.
- Два теста используют custom fixtures.
- Auth setup сохраняет состояние, а тест `inventory.auth.spec.ts` открывает каталог без входа.
- `.gitignore` защищает `playwright/.auth/`.
- Заполнен `result.md`.
- `npm run typecheck` проходит успешно.
- `npm run test` проходит.
- Изменения сохранены в commit и отправлены на GitHub.
- Открыт PR в личную ветку `student/{student-name-slug}/master`.
- В Git не добавлены `node_modules`, созданные отчеты, auth-файлы и реальные учетные данные.
- В коде и документации не используются реальные имена студентов.

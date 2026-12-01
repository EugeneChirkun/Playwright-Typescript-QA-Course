# Домашнее задание: Модуль 08

## Цель домашнего задания

Работа выполняется в [репозитории домашних заданий](https://github.com/EugeneChirkun/Pw-Ts-Qa-Hw), а не в репозитории документации курса.

Цель — отработать стабильные локаторы Playwright, assertions и auto-waiting в отдельном репозитории домашних заданий.

Вам нужно:

- до начала работы обновить ветку модуля 08 из личной ветки `student/{student-name-slug}/master`;
- создать тесты в `tests/module-08-locators-assertions/`;
- заполнить `homework/module-08-locators-assertions/result.md`;
- запустить тесты из терминала;
- при необходимости открыть HTML report;
- открыть PR в личную ветку `student/{student-name-slug}/master`.

## Задание 1. Подготовить ветку модуля 08

```bash
git fetch origin

git switch student/{student-name-slug}/master
git pull origin student/{student-name-slug}/master

git switch student/{student-name-slug}/module-08-locators-assertions
git merge origin/student/{student-name-slug}/master
git push
```

## Задание 2. Подготовить проект локально

Установите зависимости:

```bash
npm ci
```

Если браузер отсутствует, установите его:

```bash
npx playwright install chromium
```

## Задание 3. Создать файлы для тестов

Создайте каталог:

```text
tests/module-08-locators-assertions/
```

Добавьте файлы:

```text
tests/module-08-locators-assertions/01-role-locators.spec.ts
tests/module-08-locators-assertions/02-text-and-form-locators.spec.ts
tests/module-08-locators-assertions/03-todo-assertions.spec.ts
tests/module-08-locators-assertions/04-auto-waiting.spec.ts
homework/module-08-locators-assertions/result.md
```

## Задание 4. Локаторы по роли

В `01-role-locators.spec.ts` создайте тесты для главной страницы playwright.dev, открывая её через `page.goto('/')`.

Используйте:

- `getByRole('link', ...)`;
- `getByRole('heading', ...)`;
- хотя бы одну проверку `toBeVisible`;
- одну проверку перехода через `toHaveURL`.

Например, откройте главную страницу, нажмите `Get started` и проверьте заголовок `Installation` через `getByRole('heading', ...)`. В `result.md` объясните, почему `getByText('Installation')` на этой странице приводит к ошибке strict mode violation.

## Задание 5. Локаторы по тексту и полям формы

В `02-text-and-form-locators.spec.ts` используйте простую демонстрационную страницу:

```text
https://demo.playwright.dev/todomvc/
```

Примените `getByPlaceholder`, `getByText`, `getByTestId`, `fill`, `press` и `toBeVisible`. Добавьте одну задачу в список и проверьте, что она видна, а `getByTestId('todo-title')` содержит её текст.

Затем найдите хотя бы один locator с помощью `npx playwright codegen https://demo.playwright.dev/todomvc/` или кнопки **Pick locator** в UI mode и сравните его со своим.

## Задание 6. Практика assertions

В `03-todo-assertions.spec.ts` создайте тест, который:

- открывает демонстрационную страницу TodoMVC;
- добавляет две задачи;
- проверяет видимость обеих задач;
- проверяет количество задач через `expect(page.getByTestId('todo-item')).toHaveCount(2)`;
- отмечает одну задачу выполненной через `getByLabel('Toggle Todo').check()`;
- проверяет, что флажок отмечен (`toBeChecked`), а счётчик показывает `1 item left`.

Используйте осмысленные assertions. Не заменяйте их выводом через `console.log`.

## Задание 7. Практика auto-waiting

В `04-auto-waiting.spec.ts` создайте тест, который выполняет действие и проверяет результат через assertion, но не использует `waitForTimeout`.

Добавьте комментарий о том, почему ожидание нужного результата лучше фиксированного интервала. Плохой вариант оставьте только как закомментированный пример:

```ts
// await page.waitForTimeout(5000);
```

В `result.md` объясните, почему фиксированные ожидания обычно вредны.

## Задание 8. Запустить тесты

```bash
npm run test
npm run typecheck
```

Запустите тесты в headed mode:

```bash
npm run test:headed
```

При необходимости откройте отчет:

```bash
npm run report
```

## Задание 9. Заполнить `result.md`

В `homework/module-08-locators-assertions/result.md` укажите:

- название текущей ветки;
- созданные файлы;
- выполненные команды;
- результат `npm run test`;
- примеры использованных локаторов;
- краткое объяснение `getByRole`;
- краткое объяснение `getByText`;
- краткое объяснение `getByPlaceholder`, `getByLabel` и `getByTestId`;
- что такое strict mode violation и как вы её избежали;
- чем web-first assertion отличается от проверки через `isVisible()`;
- определение assertion;
- объяснение auto-waiting;
- причину, по которой `waitForTimeout` обычно следует избегать;
- самую сложную проблему с locator;
- оставшиеся вопросы или проблемы.

## Задание 10. Commit, push и PR

Перед commit еще раз убедитесь, что тесты проходят:

```bash
npm run test
```

Затем сохраните и отправьте изменения:

```bash
git status
git add .
git commit -m "Complete module 08 locators assertions homework"
git push
```

Создайте PR со следующими ветками:

```text
base: student/{student-name-slug}/master
compare: student/{student-name-slug}/module-08-locators-assertions
```

Не открывайте PR в общий `master` репозитория: домашние задания принимаются только в вашу личную ветку `student/{student-name-slug}/master`.

## Ожидаемый результат

- [ ] Ветка модуля 08 обновлена из личной ветки `student/{student-name-slug}/master` до начала работы.
- [ ] Тесты созданы в `tests/module-08-locators-assertions/`.
- [ ] Файл `result.md` заполнен.
- [ ] `npm run test` завершается успешно.
- [ ] `npm run typecheck` завершается без ошибок.
- [ ] Сгенерированные отчеты не добавлены в Git.
- [ ] В итоговых тестах нет фиксированных ожиданий.
- [ ] Изменения сохранены в commit и отправлены в удаленный репозиторий.
- [ ] PR открыт в личную ветку `student/{student-name-slug}/master`.
- [ ] `node_modules` не добавлен в Git.
- [ ] В коде и документации нет настоящих имен учащихся.

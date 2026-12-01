# Домашнее задание: Модуль 07

## Цель домашнего задания

Работа выполняется в [репозитории домашних заданий](https://github.com/EugeneChirkun/Pw-Ts-Qa-Hw), а не в репозитории документации курса.

Цель — написать первые простые UI-тесты Playwright и запустить их локально в отдельном репозитории домашних заданий. Ссылка на него приведена на странице [ресурсов](resources.md).

Вам нужно:

- перед началом обновить ветку модуля 07 из личной ветки `student/{student-name-slug}/master`;
- создать файлы с тестами в `tests/module-07-playwright-basics/`;
- заполнить `homework/module-07-playwright-basics/result.md`;
- запустить тесты из терминала;
- открыть HTML report;
- открыть PR в личную ветку `student/{student-name-slug}/master`.

## Задание 1. Подготовить ветку модуля 07

```bash
git fetch origin

git switch student/{student-name-slug}/master
git pull origin student/{student-name-slug}/master

git switch student/{student-name-slug}/module-07-playwright-basics
git merge origin/student/{student-name-slug}/master
git push
```

Сначала обновите личную ветку `student/{student-name-slug}/master`, затем добавьте эти изменения в ветку модуля. Разрешите конфликты до начала основной работы.

## Задание 2. Подготовить проект локально

Установите зависимости:

```bash
npm ci
```

Если браузер Playwright ещё не установлен локально, установите его:

```bash
npx playwright install chromium
```

## Задание 3. Создать файлы для тестов

Создайте каталог:

```text
tests/module-07-playwright-basics/
```

Подготовьте файлы:

```text
tests/module-07-playwright-basics/01-homepage.spec.ts
tests/module-07-playwright-basics/02-navigation.spec.ts
tests/module-07-playwright-basics/03-actions.spec.ts
tests/module-07-playwright-basics/04-intentional-failure.spec.ts
homework/module-07-playwright-basics/result.md
```

## Задание 4. Проверить главную страницу

В `01-homepage.spec.ts` создайте тест, который:

- открывает главную страницу через `page.goto('/')`;
- проверяет заголовок страницы;
- проверяет видимость главного заголовка.

Используйте `page.goto`, `expect(page).toHaveTitle` и `expect(locator).toBeVisible`. Главный заголовок найдите через `page.getByRole('heading', { level: 1 })`: его текст на сайте время от времени меняется, поэтому не проверяйте полный текст.

## Задание 5. Проверить переход

В `02-navigation.spec.ts` создайте тест, который:

- открывает главную страницу через `page.goto('/')`;
- нажимает `Get started`;
- проверяет, что изменился URL или заголовок страницы.

Используйте простой locator. Подробная стратегия выбора locators будет рассмотрена в модуле 08.

## Задание 6. Проверить простые действия

В `03-actions.spec.ts` создайте тест для демонстрационной страницы:

```text
https://demo.playwright.dev/todomvc/
```

Оформите тесты внутри `test.describe('TodoMVC', ...)` и откройте страницу в `test.beforeEach`. Напишите два теста:

- первый заполняет поле новой задачи, нажимает `Enter` и проверяет видимость созданной задачи;
- второй добавляет две задачи и проверяет видимость обеих.

## Задание 7. Изучить намеренное падение

В `04-intentional-failure.spec.ts` создайте один тест, который намеренно падает. Например, проверьте неправильный заголовок страницы.

Запустите только этот файл с записью trace:

```bash
npx playwright test tests/module-07-playwright-basics/04-intentional-failure.spec.ts --trace on
```

Изучите сообщение об ошибке в терминале. Отчёт откроется сам; когда закончите, нажмите `Ctrl+C` в терминале. В отчёте откройте раздел **Trace** и найдите шаг, на котором тест упал.

После этого исправьте тест перед итоговым PR или оставьте падающий пример закомментированным. В итоговом PR все активные тесты должны проходить.

## Задание 8. Запустить часть тестов

Запустите только `01-homepage.spec.ts`, а затем только тесты, в названии которых есть слово из вашего теста перехода:

```bash
npx playwright test tests/module-07-playwright-basics/01-homepage.spec.ts
npx playwright test -g "Get started"
```

Убедитесь, что в выводе запустились только нужные тесты.

## Задание 9. Запустить все тесты

Запустите тесты и проверку типов из терминала:

```bash
npm run test
npm run typecheck
```

Запустите тесты в headed mode:

```bash
npm run test:headed
```

Откройте UI mode:

```bash
npm run test:ui
```

Откройте HTML report:

```bash
npm run report
```

## Задание 10. Заполнить `result.md`

В `homework/module-07-playwright-basics/result.md` укажите:

- название текущей ветки;
- созданные файлы;
- использованные команды;
- прошёл ли `npm run test`;
- пробовали ли вы headed mode;
- пробовали ли вы UI mode;
- открывали ли вы HTML report и Trace Viewer, что показал trace упавшего теста;
- какими командами запускали один файл и тесты по названию;
- краткое объяснение назначения `test`;
- краткое объяснение назначения `page`;
- краткое объяснение назначения `expect`;
- краткое объяснение необходимости `await`;
- ошибку, которую вы увидели при намеренном падении;
- оставшиеся вопросы или проблемы.

## Задание 11. Создать commit, отправить изменения и открыть PR

Перед commit убедитесь, что все активные тесты проходят:

```bash
npm run test
```

Затем выполните:

```bash
git status
git add .
git commit -m "Complete module 07 Playwright basics homework"
git push
```

Откройте PR со следующими ветками:

```text
base: student/{student-name-slug}/master
compare: student/{student-name-slug}/module-07-playwright-basics
```

Не открывайте PR в общий `master` репозитория: домашние задания принимаются только в вашу личную ветку `student/{student-name-slug}/master`.

## Ожидаемый результат

- [ ] Ветка модуля 07 обновлена из личной ветки `student/{student-name-slug}/master` перед началом работы.
- [ ] Файлы с тестами созданы в `tests/module-07-playwright-basics/`.
- [ ] Файл `result.md` заполнен.
- [ ] `npm run test` завершается успешно.
- [ ] `npm run typecheck` завершается без ошибок.
- [ ] В коде нет `test.only`.
- [ ] `node_modules`, `playwright-report` и `test-results` не добавлены в Git.
- [ ] Изменения сохранены в commit и отправлены в удалённый репозиторий.
- [ ] PR открыт в личную ветку `student/{student-name-slug}/master`.
- [ ] В коде и документации нет настоящих имён учащихся.

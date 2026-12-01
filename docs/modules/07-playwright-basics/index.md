# Модуль 07: Playwright — основы

## Главное в модуле

- структура теста Playwright;
- базовые действия через `page`;
- запуск тестов и анализ простого падения.

## Минимальный результат

После модуля студент должен уметь:

- открыть страницу и выполнить действие;
- добавить базовую проверку через `expect`;
- запустить тесты и открыть HTML report.


## Цель модуля

Цель модуля — начать писать и запускать настоящие тесты Playwright. Это первый практический модуль, в котором знания TypeScript, функций, импортов и `async`/`await` объединяются в сценарии работы с браузером.

После модуля вы сможете:

- понимать базовую структуру теста Playwright;
- использовать `test` и `expect`;
- понимать назначение объекта `page`;
- открывать страницу через `page.goto`;
- выполнять простые действия: `click`, `fill` и `press`;
- добавлять базовые проверки;
- запускать тесты из терминала, в headed mode и UI mode;
- открывать HTML report;
- на базовом уровне разбирать сообщение об упавшем тесте.

## Что уже нужно знать

Перед началом полезно повторить материалы предыдущих модулей:

- основы TypeScript;
- `async`/`await` и Promise;
- простые функции;
- импорты;
- базовую структуру проекта;
- работу с ветками Git и pull request (PR).

## Почему Playwright важен для Automation QA

Playwright позволяет автоматизировать действия в браузере. Тест взаимодействует со страницей почти как пользователь: переходит по адресу, нажимает ссылки, заполняет поля и проверяет результат. Встроенное автоматическое ожидание помогает не выполнять действие раньше, чем элемент будет готов. Playwright также поддерживает снимки экрана, trace и отчёты, которые помогают анализировать падения. TypeScript и Playwright — распространённый набор технологий для современной автоматизации UI.

## Темы модуля

- структура файла с тестом Playwright;
- `test`, `expect` и `page`;
- переход на страницу через `page.goto`;
- простые действия и проверки;
- headed mode и headless mode;
- UI mode и debug mode;
- HTML report;
- первое знакомство с Trace Viewer;
- типичные ошибки начинающих.

## 1. Что такое Playwright test

Тест Playwright — это файл TypeScript, в котором описаны действия в браузере и ожидаемый результат.

```ts
import { expect, test } from '@playwright/test';

test('Playwright homepage has correct title', async ({ page }) => {
  await page.goto('https://playwright.dev/');

  await expect(page).toHaveTitle(/Playwright/);
});
```

В этом примере:

- `test` создаёт тест;
- название теста описывает ожидаемое поведение;
- `async` нужен, потому что действия в браузере асинхронны;
- `{ page }` предоставляет доступ к странице браузера;
- `await` дожидается завершения действия или проверки.

## 2. `test` и название теста

Название должно быть понятным и сообщать, что именно проверяется.

```ts
test('user can open Playwright homepage', async ({ page }) => {
  await page.goto('https://playwright.dev/');
});
```

Неудачные названия:

- `test('test1', ...)`;
- `test('check', ...)`;
- `test('page works', ...)`.

По таким названиям сложно понять причину падения в отчёте. Они также мешают ревьюеру быстро оценить назначение теста в PR.

## 3. `page`

Объект `page` представляет одну вкладку браузера. Через него тест может:

- открыть URL;
- нажать на элемент;
- заполнить поле;
- получить состояние страницы;
- проверить заголовок или URL.

```ts
await page.goto('https://playwright.dev/');
```

## 4. Открытие страницы через `page.goto`

Метод `page.goto` открывает страницу и возвращает Promise, поэтому перед вызовом используется `await`.

```ts
await page.goto('https://playwright.dev/');
```

Если в `playwright.config.ts` уже настроен `baseURL`, можно передать относительный путь:

```ts
await page.goto('/');
```

Абсолютный URL открывает точный адрес. Относительный URL работает только при настроенном `baseURL` и дополняет его переданным путём.

В проекте домашних заданий `baseURL` уже равен `https://playwright.dev`, поэтому для страниц playwright.dev используйте `page.goto('/')`. Для другого сайта, например демонстрационного TodoMVC, указывайте полный адрес.

## 5. Простые действия

На этом этапе достаточно трёх действий:

- `click` — нажать на элемент;
- `fill` — заполнить поле;
- `press` — нажать клавишу.

```ts
await page.getByRole('link', { name: 'Get started' }).click();
```

Для поля ввода нужна другая страница — демонстрационный список задач TodoMVC:

```ts
await page.goto('https://demo.playwright.dev/todomvc/');
await page.getByPlaceholder('What needs to be done?').fill('Buy milk');
await page.getByPlaceholder('What needs to be done?').press('Enter');
```

Здесь используются простые locators, чтобы найти элементы. Подробная стратегия выбора locators будет рассмотрена в модуле 08. Сейчас важнее понять последовательность: найти элемент, выполнить действие, проверить результат.

## 6. Простые проверки

Assertion проверяет, соответствует ли фактический результат ожидаемому.

```ts
await expect(page).toHaveTitle(/Playwright/);
```

```ts
await expect(page).toHaveURL(/.*intro/);
```

```ts
await expect(page.getByText('Buy milk')).toBeVisible();
```

`expect` выполняет проверку. Многие проверки Playwright автоматически ожидают нужного состояния в пределах установленного времени. Не заменяйте проверки одним `console.log`: вывод значения не сообщает test runner, прошёл тест или нет.

## 7. Первый полный тест

```ts
import { expect, test } from '@playwright/test';

test('user can navigate to Get started page', async ({ page }) => {
  await page.goto('/');

  await page.getByRole('link', { name: 'Get started' }).click();

  await expect(page).toHaveURL(/.*intro/);
  await expect(page.getByRole('heading', { name: 'Installation' })).toBeVisible();
});
```

Сценарий состоит из трёх частей: открыть страницу, выполнить действие пользователя и проверить ожидаемый результат.

### Группировка тестов: `test.describe` и `beforeEach`

Связанные тесты объединяют в группу через `test.describe`. Общий первый шаг, например открытие страницы, выносят в `test.beforeEach`: он выполняется перед каждым тестом группы.

```ts
import { expect, test } from '@playwright/test';

test.describe('TodoMVC', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('https://demo.playwright.dev/todomvc/');
  });

  test('user can add a todo', async ({ page }) => {
    await page.getByPlaceholder('What needs to be done?').fill('Buy milk');
    await page.getByPlaceholder('What needs to be done?').press('Enter');

    await expect(page.getByText('Buy milk')).toBeVisible();
  });
});
```

Каждый тест всё равно получает свою чистую вкладку: `beforeEach` повторяет подготовку, а не передаёт состояние из одного теста в другой.

## 8. Команды test runner

В репозитории домашних заданий уже подготовлены npm scripts:

```bash
npm run test
```

```bash
npm run test:headed
```

```bash
npm run test:ui
```

```bash
npm run test:debug
```

```bash
npm run report
```

Те же основные операции можно запускать напрямую:

```bash
npx playwright test
npx playwright test --headed
npx playwright test --ui
npx playwright show-report
```

Используйте npm scripts: так вся команда запускает тесты одинаково. Прямые команды `npx playwright ...` также допустимы.

### Запуск части тестов

Во время работы над одним тестом не нужно каждый раз запускать весь набор:

```bash
npx playwright test tests/module-07-playwright-basics/01-homepage.spec.ts
npx playwright test -g "Get started"
```

Первая команда запускает один файл, вторая — тесты, в названии которых есть `Get started`. Те же параметры можно передать в npm script после `--`: `npm run test -- -g "Get started"`.

Внутри файла можно временно оставить один тест через `test.only`. Не отправляйте `test.only` в PR: в CI такой запуск считается ошибкой.

## 9. Headless mode и headed mode

- В headless mode тесты выполняются без видимого окна браузера.
- В headed mode браузер открывается на экране.
- Headed mode удобен во время обучения и первичного поиска ошибки.
- В CI обычно используется headless mode.

Наблюдение за браузером помогает понять сценарий, но не заменяет анализ результата в терминале.

## 10. UI mode

UI mode позволяет интерактивно запускать тесты и изучать их шаги.

```bash
npm run test:ui
```

или:

```bash
npx playwright test --ui
```

Этот режим удобен для обучения и повторного запуска одного теста. При этом он не заменяет обычный запуск из терминала, который обязательно нужно выполнить перед PR.

## 11. Debug mode

Debug mode помогает медленно пройти сценарий по шагам и посмотреть состояние страницы.

```bash
npm run test:debug
```

или:

```bash
npx playwright test --debug
```

Пока достаточно знать назначение режима и уметь его открыть. Подробные приёмы отладки будут рассмотрены позже.

## 12. HTML report

После запуска Playwright может показать HTML report.

```bash
npm run report
```

или:

```bash
npx playwright show-report
```

Отчёт показывает прошедшие и упавшие тесты и помогает понять, что произошло.

Если тест упал, Playwright по умолчанию сам открывает отчёт в браузере, а терминал пишет `Serving HTML report at ... Press Ctrl+C to quit` и ждёт. Изучите отчёт и нажмите `Ctrl+C` в терминале, чтобы продолжить работу. Каталоги с созданными отчётами не нужно добавлять в Git: их содержимое генерируется заново при запуске.

## 13. Trace Viewer: первое знакомство

Trace сохраняет информацию о ходе теста. Trace Viewer может показать действия, снимки экрана и временную шкалу, поэтому он полезен при поиске причины падения.

В проекте домашних заданий trace записывается только при повторном запуске упавшего теста (`trace: 'on-first-retry'`), а повторные запуски включены только в CI. Чтобы получить trace локально, включите его явно:

```bash
npx playwright test tests/module-07-playwright-basics/04-intentional-failure.spec.ts --trace on
npm run report
```

В отчёте откройте тест и раздел **Trace**. Похожую временную шкалу показывает и UI mode. На этом этапе достаточно познакомиться с интерфейсом; подробнее Trace Viewer используется в модуле 08.

## 14. Типичные ошибки начинающих

- забывать `await` перед асинхронным действием или проверкой;
- давать тестам неинформативные названия;
- писать тест без assertions;
- использовать `console.log` вместо проверки;
- полагаться на нестабильный текст или locator;
- добавлять `playwright-report` или `test-results` в Git;
- менять слишком много файлов в одном PR;
- запускать тесты только в UI mode и не проверять их из терминала;
- оставлять `test.only` в коде перед PR.

## Что обязательно понять в этом модуле

- структуру теста Playwright;
- назначение `test`, `expect` и `page`;
- использование `page.goto` и `baseURL`;
- группировку тестов через `test.describe` и `beforeEach`;
- запуск одного файла или теста по названию;
- простые действия и проверки;
- разницу между headed mode и headless mode;
- основы работы с отчётом;
- причину использования `await`.

## Что пока достаточно узнать обзорно

- UI mode;
- debug mode;
- Trace Viewer;
- стратегию выбора locators.

Locators и проверки будут подробно рассмотрены в модуле 08. Пока не нужно строить сложную стратегию поиска элементов.

## Практика на занятии

Практика выполняется в отдельном репозитории домашних заданий. Ссылка на него приведена на странице [ресурсов](resources.md).

1. Откройте репозиторий домашних заданий в VS Code.
2. Проверьте текущую ветку.
3. Переключитесь на личную ветку `student/{student-name-slug}/master` и получите обновления.
4. Переключитесь на ветку модуля 07.
5. Перед началом работы добавьте в неё изменения из личной ветки `student/{student-name-slug}/master`.
6. При необходимости установите зависимости.
7. При необходимости установите браузеры Playwright.
8. Создайте первый файл с тестом Playwright.
9. Запустите тесты из терминала.
10. Запустите тесты в headed mode.
11. Запустите тесты в UI mode.
12. Откройте HTML report.
13. Создайте одно намеренное падение, изучите сообщение и исправьте тест.

```bash
git fetch origin

git switch student/{student-name-slug}/master
git pull origin student/{student-name-slug}/master

git switch student/{student-name-slug}/module-07-playwright-basics
git merge origin/student/{student-name-slug}/master
git push
```

После обновления ветки подготовьте и проверьте проект:

```bash
npm ci
npx playwright install chromium
npm run test
npm run test:headed
npm run test:ui
npm run report
```

Команда `npx playwright install chromium` нужна только в том случае, если браузер ещё не установлен локально. В проекте настроен только Chromium, поэтому остальные браузеры скачивать не нужно.

## Вопросы для проверки понимания

1. Что такое Playwright и какие действия он позволяет автоматизировать?
2. Что представляет собой тест Playwright?
3. Что делает `test`?
4. Почему название теста должно быть понятным?
5. Что представляет объект `page`?
6. Что делает `page.goto`?
7. Почему в тестах Playwright используется `await`?
8. Что делает `expect`?
9. Что такое assertion?
10. Почему тест без проверок даёт мало пользы?
11. Что такое headless mode?
12. Что такое headed mode?
13. В каких случаях полезен UI mode?
14. Когда стоит использовать debug mode?
15. Какую информацию показывает HTML report?
16. Для чего нужен Trace Viewer?
17. Почему созданные отчёты не следует добавлять в Git?
18. Какие ошибки чаще всего допускают начинающие при написании тестов Playwright?

## Краткий итог

В этом модуле вы написали первые тесты Playwright, научились запускать их в разных режимах, разобрались с `test`, `expect` и `page`, а также открыли HTML report. Теперь вы готовы подробнее изучить locators и проверки в модуле 08.

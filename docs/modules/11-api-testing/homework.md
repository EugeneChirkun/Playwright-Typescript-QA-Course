# Домашнее задание: Модуль 11

## Цель домашнего задания

Работа выполняется в [репозитории домашних заданий](https://github.com/EugeneChirkun/Pw-Ts-Qa-Hw), а не в репозитории документации курса.

Цель — закрепить API testing с Playwright на практике в отдельном репозитории домашних заданий.

Вам предстоит:

- перед началом обновить ветку модуля 11 из личной ветки `student/{student-name-slug}/master`;
- создать файлы API-тестов;
- создать простые вспомогательные функции API;
- описать типизированные request и response data;
- заполнить `homework/module-11-api-testing/result.md`;
- запустить `npm run typecheck` и API-тесты;
- открыть PR в личную ветку `student/{student-name-slug}/master`.

## Задание 1. Подготовить ветку модуля 11

В репозитории домашних заданий выполните:

```bash
git fetch origin

git switch student/{student-name-slug}/master
git pull origin student/{student-name-slug}/master

git switch student/{student-name-slug}/module-11-api-testing
git merge origin/student/{student-name-slug}/master
git push
```

## Задание 2. Создать файлы

Создайте или обновите следующую структуру. Если каких-либо каталогов нет, создайте их.

```text
src/api/posts.api.ts
src/test-data/posts.ts
tests/module-11/api-basics.spec.ts
tests/module-11/posts-api.spec.ts
homework/module-11-api-testing/result.md
```

Для учебных запросов используйте `https://jsonplaceholder.typicode.com`.

## Задание 3. Подготовить тестовые данные API

Типы `CreatePostRequest` и `PostResponse` объявите и экспортируйте в `src/api/posts.api.ts`, рядом с функциями, которые их используют. Используйте поля `title`, `body` и `userId`; в `PostResponse` также предусмотрите `id`.

В `src/test-data/posts.ts` создайте и экспортируйте объект `newPostData` с типом `CreatePostRequest`, импортированным из `src/api/posts.api.ts`.

## Задание 4. Написать базовые API-тесты

В `tests/module-11/api-basics.spec.ts` задайте `test.use({ baseURL: 'https://jsonplaceholder.typicode.com' })` и с помощью fixture `request` создайте тесты, которые:

- получают публикацию по идентификатору через `GET`;
- проверяют успешный статус через `await expect(response).toBeOK()` и точный status code;
- проверяют поля response body;
- проверяют header `content-type`;
- отправляют `POST` для новой публикации;
- проверяют response созданной публикации.

## Задание 5. Создать вспомогательные функции API

В `src/api/posts.api.ts` создайте функции:

- `getPostById(request: APIRequestContext, postId: number): Promise<PostResponse>`;
- `createPost(request: APIRequestContext, data: CreatePostRequest): Promise<PostResponse>`;
- по желанию — `deletePost(request: APIRequestContext, postId: number): Promise<void>`.

Импортируйте `APIRequestContext` из Playwright. Адрес API храните в одной константе файла. Повторяющийся код запроса разместите внутри функций, но оставьте важные для сценария проверки в тесте.

## Задание 6. Написать тесты со вспомогательными функциями

В `tests/module-11/posts-api.spec.ts` создайте читаемые тесты, которые:

- получают публикацию через `getPostById()`;
- создают публикацию через `createPost()`;
- по желанию удаляют публикацию через `deletePost()`.

## Задание 7. Запустить typecheck и тесты

```bash
npm run typecheck
npm run test
```

Все тесты должны проходить. JSONPlaceholder только имитирует создание и удаление: не проверяйте, что созданная публикация потом находится через `GET`.

## Задание 8. Заполнить result.md

В `homework/module-11-api-testing/result.md` укажите:

- название текущей ветки;
- созданные или обновленные файлы;
- выполненные команды;
- результат `npm run typecheck`;
- результат запуска API-тестов;
- краткое объяснение API;
- краткое объяснение request и response;
- краткое объяснение status code;
- краткое объяснение response body;
- краткое объяснение fixture `request` в Playwright;
- краткое объяснение типизированного API response;
- возникшие вопросы или проблемы.

## Задание 9. Создать commit, отправить изменения и открыть PR

```bash
git status
git add .
git commit -m "Complete module 11 API testing homework"
git push
```

Для PR выберите:

```text
base: student/{student-name-slug}/master
compare: student/{student-name-slug}/module-11-api-testing
```

Не открывайте PR в общий `master` репозитория: домашние задания принимаются только в вашу личную ветку `student/{student-name-slug}/master`.

## Ожидаемый результат

- [ ] Ветка модуля 11 обновлена из личной ветки `student/{student-name-slug}/master` до начала работы.
- [ ] API-тесты созданы.
- [ ] Вспомогательные функции API созданы.
- [ ] Типизированные request и response data созданы.
- [ ] `result.md` заполнен.
- [ ] `npm run typecheck` проходит.
- [ ] API-тесты запущены, результат зафиксирован.
- [ ] Изменения добавлены в commit и отправлены в удаленный репозиторий.
- [ ] PR открыт в личную ветку `student/{student-name-slug}/master`.
- [ ] `node_modules` и сгенерированные отчеты не добавлены в Git.
- [ ] Реальные учетные данные и tokens не добавлены в Git.
- [ ] В коде и документации нет реальных имен студентов.

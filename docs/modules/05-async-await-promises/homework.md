# Домашнее задание: Модуль 05

## Цель домашнего задания

Работа выполняется в [репозитории домашних заданий](https://github.com/EugeneChirkun/Pw-Ts-Qa-Hw), а не в репозитории документации курса.

Цель — закрепить async/await и Promise на небольших примерах TypeScript. Работа выполняется в отдельном репозитории домашних заданий, а не в репозитории документации курса.

Перед началом нужно обновить ветку модуля 05 из личной ветки `student/{student-name-slug}/master`. Затем необходимо создать TypeScript-файлы в `homework/module-05-async-await-promises/exercises/`, заполнить `homework/module-05-async-await-promises/result.md`, запустить `index.ts` через `npm run exercise`, проверить типы через `npm run typecheck` и открыть PR в личную ветку `student/{student-name-slug}/master`.

## Задание 1. Подготовить ветку модуля 05

Получите последние изменения и влейте личную ветку `student/{student-name-slug}/master` в ветку модуля до начала работы:

```bash
git fetch origin

git switch student/{student-name-slug}/master
git pull origin student/{student-name-slug}/master

git switch student/{student-name-slug}/module-05-async-await-promises
git merge origin/student/{student-name-slug}/master
git push
```

## Задание 2. Создать файлы для упражнений

Файлы с кодом создавайте в папке:

```text
homework/module-05-async-await-promises/exercises/
```

Подготовьте файлы:

```text
homework/module-05-async-await-promises/exercises/01-promises.ts
homework/module-05-async-await-promises/exercises/02-async-await.ts
homework/module-05-async-await-promises/exercises/03-missing-await.ts
homework/module-05-async-await-promises/exercises/04-try-catch.ts
homework/module-05-async-await-promises/exercises/05-promise-all.ts
homework/module-05-async-await-promises/exercises/index.ts
homework/module-05-async-await-promises/result.md
```

Функции, которые понадобятся в `index.ts`, объявляйте с `export`, например `export async function printLoginData()`.

## Задание 3. Основы Promise

В `01-promises.ts` создайте:

- `waitForMessage(): Promise<string>`;
- `getStatusCode(): Promise<number>`;
- `isFeatureEnabled(): Promise<boolean>`.

Каждая функция должна возвращать Promise. Для имитации задержки можно использовать `setTimeout`:

```ts
function waitForMessage(): Promise<string> {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve('Message is ready');
    }, 500);
  });
}
```

## Задание 4. async/await

В `02-async-await.ts` создайте:

- `getUserEmail(): Promise<string>`;
- `getUserPassword(): Promise<string>`;
- `printLoginData(): Promise<void>`.

Внутри `printLoginData` получите оба значения с помощью `await` и выведите их в консоль.

## Задание 5. Пропущенный `await`

В `03-missing-await.ts` добавьте один неверный пример с пропущенным `await` и один исправленный пример с `await`.

Запустите файл через `npm run exercise` и посмотрите, что выводится в неверном примере вместо значения. Затем запустите `npm run typecheck` и проверьте, находит ли он эту ошибку.

Добавьте второй неверный пример, который typecheck находит, например вызов `toUpperCase()` у Promise вместо строки. Оставьте его закомментированным и допишите в комментарии текст ошибки TypeScript.

В `result.md` опишите, что вывел неверный пример и почему typecheck находит не каждый пропущенный `await`. Также объясните своими словами, почему пропущенный `await` опасен для автоматизированных тестов.

## Задание 6. try/catch

В `04-try-catch.ts` создайте:

- `getTestRun(id: number): Promise<string>` — возвращает строку `Run #<id>: passed`, если `id` больше 0, и выбрасывает ошибку `Test run not found` для остальных значений;
- `printTestRun(id: number): Promise<void>` — вызывает `getTestRun` внутри `try/catch` и выводит результат или понятное сообщение об ошибке.

Вызовите `printTestRun` дважды: с существующим и с несуществующим идентификатором. При запуске в выводе должны появиться оба исхода: успешный и ошибочный.

## Задание 7. Promise.all

В `05-promise-all.ts` создайте:

- `getUserEmail(): Promise<string>`;
- `getUserRole(): Promise<string>`;
- `loadUserData(): Promise<void>`.

Внутри `loadUserData` используйте `Promise.all`. В комментарии поясните, что получение электронной почты и роли не зависит друг от друга, поэтому здесь допустим `Promise.all`.

## Задание 8. Подготовить index.ts

В `index.ts` импортируйте функции из файлов с упражнениями и вызовите их внутри асинхронной функции `main`:

```ts
import { printLoginData } from './02-async-await';
import { printTestRun } from './04-try-catch';
import { loadUserData } from './05-promise-all';

async function main(): Promise<void> {
  await printLoginData();
  await printTestRun(1);
  await printTestRun(0);
  await loadUserData();
}

void main();
```

Не пишите `await` на верхнем уровне файла, вне `main`: такой код не пройдёт typecheck (ошибка TS1309) и не запустится.

## Задание 9. Запустить код и проверку типов

Запустите `index.ts`:

```bash
npm run exercise homework/module-05-async-await-promises/exercises/index.ts
```

Проверьте, что вывод идёт в ожидаемом порядке и что ошибочный вызов `printTestRun` вывел понятное сообщение, а не остановил программу.

Затем проверьте типы:

```bash
npm run typecheck
```

Исправьте все ошибки TypeScript до создания PR.

## Задание 10. Заполнить result.md

В `homework/module-05-async-await-promises/result.md` укажите:

- текущую ветку;
- созданные файлы;
- выполненные команды;
- вывод `index.ts`, запущенного через `npm run exercise`;
- прошёл ли `npm run typecheck`;
- краткое объяснение Promise;
- краткое объяснение `async`-функции;
- краткое объяснение `await`;
- объяснение проблемы пропущенного `await`;
- краткое объяснение `try/catch`;
- краткое объяснение `Promise.all`;
- возникшие вопросы или проблемы.

## Задание 11. Создать commit, отправить изменения и открыть PR

```bash
git status
git add .
git commit -m "Complete module 05 async await promises homework"
git push
```

При создании PR выберите:

```text
base: student/{student-name-slug}/master
compare: student/{student-name-slug}/module-05-async-await-promises
```

Не открывайте PR в общий `master` репозитория: домашние задания принимаются только в вашу личную ветку `student/{student-name-slug}/master`.

## Ожидаемый результат

- [ ] Ветка модуля 05 обновлена из личной ветки `student/{student-name-slug}/master` до начала работы.
- [ ] TypeScript-файлы созданы в `homework/module-05-async-await-promises/exercises/`.
- [ ] `index.ts` запускается через `npm run exercise` и выводит успешный и ошибочный исходы `printTestRun`.
- [ ] Файл `result.md` заполнен.
- [ ] `npm run typecheck` проходит без ошибок.
- [ ] Изменения сохранены в commit и отправлены в удалённый репозиторий.
- [ ] PR открыт в личную ветку `student/{student-name-slug}/master`.
- [ ] `node_modules` не добавлен в commit.
- [ ] Созданные отчёты не добавлены в commit.
- [ ] В коде и документации не используются реальные имена учащихся.

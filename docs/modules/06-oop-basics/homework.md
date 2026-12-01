# Домашнее задание: Модуль 06

## Цель домашнего задания

Работа выполняется в [репозитории домашних заданий](https://github.com/EugeneChirkun/Pw-Ts-Qa-Hw), а не в репозитории документации курса.

Цель — закрепить основы ООП в TypeScript на примерах из QA. Перед началом обновите ветку модуля 06 из личной ветки `student/{student-name-slug}/master`, создайте TypeScript-файлы в `homework/module-06-oop-basics/exercises/`, заполните `homework/module-06-oop-basics/result.md`, запустите `index.ts` через `npm run exercise`, проверьте типы через `npm run typecheck` и откройте PR в личную ветку `student/{student-name-slug}/master`.

Работа выполняется в отдельном репозитории домашних заданий `Pw-Ts-Qa-Hw`, а не в репозитории материалов курса.

## Задание 1. Подготовить ветку модуля 06

```bash
git fetch origin

git switch student/{student-name-slug}/master
git pull origin student/{student-name-slug}/master

git switch student/{student-name-slug}/module-06-oop-basics
git merge origin/student/{student-name-slug}/master
git push
```

## Задание 2. Создать файлы для упражнений

Файлы с кодом создавайте в папке:

```text
homework/module-06-oop-basics/exercises/
```

Создайте файлы:

```text
homework/module-06-oop-basics/exercises/01-classes-objects.ts
homework/module-06-oop-basics/exercises/02-constructors-methods.ts
homework/module-06-oop-basics/exercises/03-encapsulation.ts
homework/module-06-oop-basics/exercises/04-composition.ts
homework/module-06-oop-basics/exercises/05-inheritance-overview.ts
homework/module-06-oop-basics/exercises/06-async-service.ts
homework/module-06-oop-basics/exercises/index.ts
homework/module-06-oop-basics/result.md
```

## Задание 3. Классы и объекты

В `01-classes-objects.ts` создайте и экспортируйте класс `TestUser` со свойствами `email`, `role`, `isActive` и конструктором. Создайте два объекта: `adminUser` и `viewerUser`. Выведите несколько их свойств через `console.log`.

## Задание 4. Конструкторы и методы

В `02-constructors-methods.ts` создайте класс `TestCase`. Добавьте:

- `id`, `title` и `priority`;
- конструктор;
- метод `getFullTitle(): string`;
- метод `isHighPriority(): boolean`.

Создайте не менее двух тест-кейсов и вызовите оба метода.

## Задание 5. Инкапсуляция

В `03-encapsulation.ts` создайте класс `LoginCredentials`. Добавьте:

- свойство `email` с модификаторами `public readonly`;
- свойство `password` с модификатором `private`;
- метод `checkPassword(password: string): boolean`;
- метод `getMaskedPassword(): string`.

Не обращайтесь к private-свойству `password` извне класса. Добавьте закомментированный неверный пример и объясните в `result.md`, почему он неверен:

```ts
// console.log(credentials.password);
```

## Задание 6. Композиция

В `04-composition.ts` создайте классы `TestUser` и `TestRun`. `TestRun` должен получать `TestUser` через конструктор, хранить `testName` и `user`, а также иметь метод `getDescription(): string`. Создайте пользователя, передайте его в новый тестовый запуск и вызовите `getDescription`.

## Задание 7. Обзор наследования

В `05-inheritance-overview.ts` создайте:

- класс `BaseUser` с `email` и методом `getEmail()`;
- класс `AdminUser extends BaseUser` с методом `canManageUsers()`.

Добавьте короткий комментарий: наследование показано только обзорно; в большинстве примеров курса предпочтительны простые классы и композиция.

## Задание 8. Асинхронный метод

В `06-async-service.ts` создайте и экспортируйте класс `TestUserService` с методом `async createUser(role: 'admin' | 'viewer'): Promise<TestUser>`. Метод возвращает нового пользователя с почтой вида `admin.user@example.com` или `viewer.user@example.com`. Класс `TestUser` импортируйте из `01-classes-objects.ts`.

Так же будут устроены методы Page Object в модуле 09: класс, асинхронный метод и вызов через `await`.

## Задание 9. Подготовить index.ts

В `index.ts` импортируйте примеры из файлов упражнений и вызовите их внутри асинхронной функции `main`:

```ts
import { TestUserService } from './06-async-service';

async function main(): Promise<void> {
  const service = new TestUserService();
  const admin = await service.createUser('admin');
  const viewer = await service.createUser('viewer');

  console.log(admin.email);
  console.log(viewer.email);
}

void main();
```

Добавьте в `main` вызовы методов из других упражнений: `getFullTitle`, `getDescription`, `canManageUsers`.

## Задание 10. Запустить код и проверку типов

Запустите `index.ts` и убедитесь, что в терминале появились почты обоих пользователей и результаты остальных методов:

```bash
npm run exercise homework/module-06-oop-basics/exercises/index.ts
```

Затем проверьте типы:

```bash
npm run typecheck
```

Исправьте все ошибки TypeScript до создания PR.

## Задание 11. Заполнить result.md

В `homework/module-06-oop-basics/result.md` укажите:

- текущую ветку;
- созданные файлы;
- использованные команды;
- вывод `index.ts`, запущенного через `npm run exercise`;
- результат `npm run typecheck`;
- краткие объяснения класса, объекта и конструктора;
- краткие объяснения свойств, методов и `this`;
- чем асинхронный метод отличается от обычного;
- назначение `public`, `private` и `readonly`;
- краткие объяснения композиции и наследования;
- возникшие вопросы или проблемы.

## Задание 12. Создать commit, отправить изменения и открыть PR

```bash
git status
git add .
git commit -m "Complete module 06 OOP basics homework"
git push
```

Параметры PR:

```text
base: student/{student-name-slug}/master
compare: student/{student-name-slug}/module-06-oop-basics
```

Не открывайте PR в общий `master` репозитория: домашние задания принимаются только в вашу личную ветку `student/{student-name-slug}/master`.

## Ожидаемый результат

- ветка модуля 06 обновлена из личной ветки `student/{student-name-slug}/master` до начала работы;
- TypeScript-файлы созданы в `homework/module-06-oop-basics/exercises/`;
- `index.ts` запускается через `npm run exercise` и выводит почты пользователей, созданных `TestUserService`;
- `result.md` заполнен;
- `npm run typecheck` проходит;
- изменения сохранены в commit и отправлены на GitHub;
- PR открыт в личную ветку `student/{student-name-slug}/master`;
- `node_modules` и сгенерированные отчёты не добавлены в Git;
- в коде и документации нет настоящих имён студентов.

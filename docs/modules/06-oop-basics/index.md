# Модуль 06: ООП — основы

## Главное в модуле

- объекты, классы и конструкторы;
- поля, методы и инкапсуляция;
- композиция небольших объектов.

## Минимальный результат

После модуля студент должен уметь:

- создать простой класс TypeScript;
- скрыть внутренние данные и открыть понятные методы;
- объяснить, когда композиция полезнее наследования.


## Цель модуля

Цель модуля — понять базовые понятия объектно-ориентированного программирования (ООП), полезные в проектах автоматизации. Материал опирается на основы JavaScript и TypeScript из модулей 03–04 и работу с `async`/`await` и Promise из модуля 05.

После модуля вы сможете:

- объяснить, что такое класс и объект;
- создать простой класс в TypeScript и объект через `new`;
- использовать конструктор, свойства и методы, в том числе асинхронные;
- на базовом уровне применять `public`, `private` и `readonly`;
- понимать простую композицию и читать простой пример наследования;
- объяснить, почему ООП пригодится при изучении Page Object Model.

## Почему ООП важно для Automation QA

В проекте автоматизации часто повторяются данные и действия. Классы помогают собрать связанные данные и поведение в одном месте, а вспомогательные объекты и классы-сервисы делают тесты понятнее. Page Object Model тоже обычно строится на классах. Базовое знание ООП помогает не превращать растущий проект в набор разрозненных функций и переменных.

## Темы модуля

- объект (object) и класс (class);
- свойства (properties), методы (methods) и конструктор (constructor);
- асинхронные методы;
- создание объектов через `new`;
- `public`, `private` и `readonly`;
- простая инкапсуляция;
- композиция (composition);
- обзор наследования (inheritance);
- ошибки применения ООП в автоматизации тестирования;
- связь с будущим Page Object Model.

## 1. Что такое объект

Объект — структура данных, которая содержит связанные поля и значения.

```ts
const user = {
  email: 'qa.user@example.com',
  role: 'viewer',
  isActive: true,
};
```

Этот объект описывает одного пользователя. Поля хранят данные именно об этом пользователе.

## 2. Что такое класс

Класс — шаблон для создания объектов.

```ts
class TestUser {
  email: string;
  role: string;
  isActive: boolean;

  constructor(email: string, role: string, isActive: boolean) {
    this.email = email;
    this.role = role;
    this.isActive = isActive;
  }
}

const user = new TestUser('qa.user@example.com', 'viewer', true);
```

`class TestUser` описывает данные тестового пользователя, `new TestUser(...)` создаёт объект этого класса, а `this` указывает на текущий объект.

## 3. Конструктор

Конструктор запускается при создании нового объекта, получает начальные данные и подготавливает состояние объекта.

```ts
class TestCase {
  id: string;
  title: string;
  priority: string;

  constructor(id: string, title: string, priority: string) {
    this.id = id;
    this.title = title;
    this.priority = priority;
  }
}

const loginTest = new TestCase(
  'TC-001',
  'User can log in with valid credentials',
  'high',
);
```

## 4. Свойства

Свойства — данные, которые хранятся внутри объекта.

```ts
class BrowserConfig {
  browserName: string;
  isHeadless: boolean;
  timeoutMs: number;

  constructor(browserName: string, isHeadless: boolean, timeoutMs: number) {
    this.browserName = browserName;
    this.isHeadless = isHeadless;
    this.timeoutMs = timeoutMs;
  }
}
```

`browserName`, `isHeadless` и `timeoutMs` — свойства класса.

## 5. Методы

Методы — функции внутри класса. Они описывают поведение, связанное с объектом.

```ts
class TestUser {
  email: string;
  role: string;
  isActive: boolean;

  constructor(email: string, role: string, isActive: boolean) {
    this.email = email;
    this.role = role;
    this.isActive = isActive;
  }

  getDisplayName(): string {
    return `${this.email} (${this.role})`;
  }

  canLogin(): boolean {
    return this.isActive;
  }
}

const user = new TestUser('qa.user@example.com', 'viewer', true);

console.log(user.getDisplayName());
console.log(user.canLogin());
```

`getDisplayName` и `canLogin` — методы. Через `this` они используют свойства текущего объекта.

Методы могут быть асинхронными, как функции из модуля 05. Такой метод объявляют с `async` и вызывают с `await`:

```ts
class TestUserService {
  async createUser(email: string): Promise<TestUser> {
    return new TestUser(email, 'viewer', true);
  }
}

async function main(): Promise<void> {
  const service = new TestUserService();
  const user = await service.createUser('new.user@example.com');

  console.log(user.getDisplayName());
}

void main();
```

Почти все методы Page Object в следующих модулях будут асинхронными, потому что действия в браузере занимают время.

## 6. Краткая запись конструктора в TypeScript

В TypeScript часто встречается краткая запись:

```ts
class TestUser {
  constructor(
    public email: string,
    public role: string,
    public isActive: boolean,
  ) {}

  canLogin(): boolean {
    return this.isActive;
  }
}
```

Так TypeScript одновременно создаёт свойства и присваивает им значения. Эта запись короче и распространена в проектах, но для первого знакомства полная запись из предыдущих примеров нагляднее.

## 7. `public`, `private` и `readonly`

- `public` разрешает обращаться к свойству или методу извне класса;
- `private` ограничивает использование пределами класса;
- `readonly` позволяет присвоить значение при создании, но запрещает менять его позднее.

```ts
class TestUser {
  constructor(
    public readonly email: string,
    private password: string,
    public role: string,
  ) {}

  checkPassword(password: string): boolean {
    return this.password === password;
  }
}

const user = new TestUser('qa.user@example.com', 'Password123!', 'viewer');

console.log(user.email);
console.log(user.role);
console.log(user.checkPassword('Password123!'));
```

`email` доступен для чтения извне, а `password` является private. Внешний код не должен обращаться к `password` напрямую. Здесь речь идёт об организации кода и инкапсуляции, а не о полноценной защите секретов.

## 8. Инкапсуляция

Инкапсуляция означает, что объект хранит внутренние детали внутри и открывает другому коду только необходимое.

```ts
class LoginCredentials {
  constructor(
    private email: string,
    private password: string,
  ) {}

  getEmail(): string {
    return this.email;
  }

  isPasswordValid(password: string): boolean {
    return this.password === password;
  }
}
```

Внешнему коду не нужно знать, как хранится пароль: для работы с объектом он использует методы.

## 9. Композиция

Композиция означает, что один класс использует внутри объект другого класса.

```ts
class TestUser {
  constructor(
    public email: string,
    public role: string,
  ) {}
}

class TestRun {
  constructor(
    public testName: string,
    public user: TestUser,
  ) {}

  getDescription(): string {
    return `${this.testName} is executed by ${this.user.email}`;
  }
}

const user = new TestUser('qa.user@example.com', 'viewer');
const testRun = new TestRun('Login test', user);

console.log(testRun.getDescription());
```

`TestRun` содержит `TestUser`. Такой подход часто безопаснее и проще наследования. Композиция особенно полезна в автоматизации тестирования, где разные небольшие объекты совместно решают задачу.

## 10. Наследование: только первое знакомство

Наследование позволяет одному классу расширить другой.

```ts
class BaseTestUser {
  constructor(public email: string) {}

  getEmail(): string {
    return this.email;
  }
}

class AdminUser extends BaseTestUser {
  canManageUsers(): boolean {
    return true;
  }
}

const admin = new AdminUser('admin@example.com');

console.log(admin.getEmail());
console.log(admin.canManageUsers());
```

Наследование бывает полезно, но при чрезмерном использовании усложняет код. Для этого курса достаточно уметь читать простое наследование. Обычно мы будем предпочитать небольшие классы и композицию.

## 11. Статические методы

Статический метод (static method) принадлежит самому классу, а не созданному объекту.

```ts
class EmailFactory {
  static createEmail(prefix: string): string {
    return `${prefix}@example.com`;
  }
}

const email = EmailFactory.createEmail('qa.user');
```

Создавать `new EmailFactory()` не требуется. Это удобно для простых вспомогательных методов, но злоупотреблять статическими методами не стоит.

## 12. Как это связано с будущим Page Object Model

В Page Object Model страницу часто представляет класс, действия страницы становятся асинхронными методами, а зависимости передаются через конструктор. Знания из этого модуля подготовят вас к чтению такой структуры.

```ts
// Предварительный пример для следующих модулей
class LoginPage {
  constructor(private page: unknown) {}

  async open(): Promise<void> {
    // Логика открытия страницы будет добавлена позднее
  }
}
```

Это только предварительный пример. Настоящий Page Object Model с Playwright будет рассмотрен в следующих модулях.

## 13. Типичные ошибки

- создавать класс там, где достаточно простого объекта;
- собирать несвязанные методы в одном классе;
- слишком рано применять наследование;
- делать всё `public`;
- делать всё `private` без причины;
- забывать `this` при обращении к данным объекта;
- создавать методы, которые не используют данные класса;
- излишне усложнять простые тестовые данные.

## Что обязательно понять в этом модуле

- класс и объект;
- конструктор, свойства и методы;
- значение `this`;
- создание объекта через `new`;
- базовое назначение `public` и `private`;
- композиция;
- асинхронный метод и его вызов через `await`.

## Что пока достаточно узнать обзорно

- наследование;
- статические методы;
- связь с будущим Page Object Model.

## Практика на занятии

1. Откройте репозиторий домашних заданий `Pw-Ts-Qa-Hw` в VS Code.
2. Проверьте текущую ветку.
3. Переключитесь на личную ветку `student/{student-name-slug}/master` и получите обновления.
4. Переключитесь на ветку модуля 06.
5. Перед началом работы добавьте в неё изменения из личной ветки `student/{student-name-slug}/master`.
6. Создайте файлы упражнений по ООП.
7. Создайте простые классы.
8. Добавьте конструкторы.
9. Добавьте свойства и методы.
10. Используйте `public`, `private` и `readonly`.
11. Создайте пример композиции.
12. Добавьте один простой пример наследования.
13. Добавьте асинхронный метод и вызовите его из `main`.
14. Запустите `index.ts` через `npm run exercise` и проверьте типы через `npm run typecheck`.

```bash
git fetch origin

git switch student/{student-name-slug}/master
git pull origin student/{student-name-slug}/master

git switch student/{student-name-slug}/module-06-oop-basics
git merge origin/student/{student-name-slug}/master
git push
```

```bash
npm run exercise homework/module-06-oop-basics/exercises/index.ts
npm run typecheck
```

## Вопросы для проверки понимания

1. Что такое объект?
2. Что такое класс?
3. Чем объект отличается от класса?
4. Для чего нужен конструктор?
5. Что такое свойства?
6. Что такое методы?
7. На какой объект указывает `this`?
8. Что делает `new`?
9. Что означает `public`?
10. Что означает `private`?
11. Что означает `readonly`?
12. Что такое инкапсуляция?
13. Что такое композиция?
14. Почему композиция полезна в автоматизации тестирования?
15. Что такое наследование?
16. Почему наследование не следует использовать без необходимости?
17. Что такое статический метод?
18. Как ООП поможет позднее понять Page Object Model?
19. Какие ошибки применения ООП часто встречаются в автоматизации тестирования?

## Краткий итог

Теперь вы понимаете основы ООП, можете создать простой класс, добавить конструктор, свойства и методы, в том числе асинхронные, и использовать `this`. Вы познакомились с базовой инкапсуляцией и композицией, получили обзор наследования и подготовились к будущему изучению Page Object Model.

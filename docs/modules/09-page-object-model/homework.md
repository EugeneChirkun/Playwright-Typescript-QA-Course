# Домашнее задание: Модуль 09

Работа выполняется в [репозитории домашних заданий](https://github.com/EugeneChirkun/Pw-Ts-Qa-Hw), а не в репозитории документации курса.

## Цель

Создать Page Objects для формы входа и каталога Sauce Demo и использовать их в тестах Playwright. Работу выполняйте в отдельном репозитории с домашними заданиями, ссылка на который приведена в [ресурсах модуля](resources.md).

Не создавайте новый проект Playwright. Используйте проект, подготовленный в предыдущих модулях.

## Ожидаемая структура

```text
src/pages/login.page.ts
src/pages/inventory.page.ts
tests/module-09/login-pom.spec.ts
homework/module-09-page-object-model/result.md
```

Сохраните принятую в репозитории структуру, если она немного отличается от примера.

## Задание 1. Подготовить ветку

Получите актуальные изменения из личной ветки `student/{student-name-slug}/master` и добавьте их в ветку модуля:

```bash
git fetch origin

git switch student/{student-name-slug}/master
git pull origin student/{student-name-slug}/master

git switch student/{student-name-slug}/module-09-page-object-model
git merge origin/student/{student-name-slug}/master
git push
```

Если ветка модуля не найдена, обратитесь к преподавателю. Не создавайте ветку самостоятельно: ветки модулей подготовлены заранее.

## Задание 2. Создать `LoginPage`

Создайте `src/pages/login.page.ts`. В классе `LoginPage`:

- примите `Page` в конструкторе;
- перенесите в класс локаторы поля имени пользователя, поля пароля, кнопки входа и сообщения об ошибке;
- объявите поля с типом `Locator` и заполните их в конструкторе;
- используйте понятные названия полей и методов;
- добавьте возвращаемый тип `Promise<void>` для асинхронных методов.

Сайт для задания — Sauce Demo: `https://www.saucedemo.com/`. Не копируйте пример из урока механически: откройте страницу входа и проверьте локаторы сами, например через режим UI или инструменты разработчика в браузере.

## Задание 3. Добавить методы действий

Реализуйте методы:

- `open()`;
- `fillUsername(username: string)`;
- `fillPassword(password: string)`;
- `clickLogin()`;
- `login(username: string, password: string)`;
- `expectErrorMessage(text: string)`.

Метод `login()` должен объединять заполнение формы и нажатие кнопки, используя локаторы или более узкие методы класса.

Метод `expectErrorMessage()` проверяет текст сообщения об ошибке. Название начинается с `expect`, чтобы проверка была очевидна.

## Задание 4. Создать тест с Page Object

Создайте `tests/module-09/login-pom.spec.ts` и напишите три теста:

- вход пользователя `standard_user` открывает каталог: адрес содержит `inventory.html`;
- пользователь `locked_out_user` видит сообщение `Sorry, this user has been locked out.`;
- неверный пароль показывает сообщение `Username and password do not match any user in this service`.

Каждый тест:

1. получает `page` от Playwright;
2. создает `LoginPage`;
3. открывает страницу входа;
4. выполняет действия через методы `LoginPage`;
5. содержит понятное название и не дублирует локаторы из Page Object.

Сохраните в тесте главную проверку результата. Тест должен читаться как сценарий, а не как набор технических команд.

## Задание 5. Создать `InventoryPage`

Создайте `src/pages/inventory.page.ts` для страницы каталога, которая открывается после входа. Добавьте:

- метод `addToCart(productName: string)`, который нажимает `Add to cart` в карточке нужного товара;
- метод `expectCartCount(count: string)`, который проверяет число на значке корзины (`[data-test="shopping-cart-badge"]`).

Карточку товара найдите через `page.locator('[data-test="inventory-item"]').filter({ hasText: productName })`. Не переносите в `InventoryPage` детали формы входа и не создавайте общий класс для всего приложения.

Добавьте в `login-pom.spec.ts` четвёртый тест: войти как `standard_user`, добавить в корзину `Sauce Labs Backpack` и проверить, что на значке корзины `1`.

## Задание 6. Проверить результат

Запустите проверку типов и тесты командами, предусмотренными в репозитории:

```bash
npm run typecheck
npm run test
```

Все четыре теста должны проходить. Если Sauce Demo временно недоступен, повторите запуск позже и опишите ситуацию в `result.md`.

## Задание 7. Заполнить `result.md`

В `homework/module-09-page-object-model/result.md` укажите:

- какие Page Objects созданы;
- какие локаторы и действия перенесены из теста;
- какие сценарии используют `LoginPage` и `InventoryPage`;
- какие команды проверки запускались и каков результат;
- вопросы или трудности, если они были;
- ссылку на PR.

Не добавляйте в Git пароли, токены, файлы с секретами, `node_modules`, отчеты и результаты тестовых запусков.

## Задание 8. Подготовить commit и PR

Проверьте изменения, создайте commit и отправьте ветку:

```bash
git status
git add src/pages tests/module-09 homework/module-09-page-object-model/result.md
git commit -m "Add module 09 page objects"
git push
```

Откройте pull request (PR) со следующими ветками:

```text
base: student/{student-name-slug}/master
compare: student/{student-name-slug}/module-09-page-object-model
```

Не открывайте PR в общий `master` репозитория: домашние задания принимаются только в вашу личную ветку `student/{student-name-slug}/master`.

В описании PR кратко перечислите Page Objects, тестовые сценарии и результаты команд проверки.

## Ожидаемый результат

- Созданы `LoginPage` и `InventoryPage`.
- `Page` передается в конструктор, локаторы заполняются в нем же.
- Локаторы формы входа находятся в `LoginPage`, локаторы каталога — в `InventoryPage`.
- Методы действий имеют понятные названия и типы.
- Четыре теста используют Page Objects и не дублируют их локаторы.
- Заполнен `result.md`.
- `npm run typecheck` и `npm run test` проходят.
- PR открыт из ветки модуля в личную ветку `student/{student-name-slug}/master`.

## Чеклист перед отправкой

- [ ] Работа выполнена в репозитории с домашними заданиями.
- [ ] Ветка модуля обновлена из личной ветки `student/{student-name-slug}/master`.
- [ ] Созданы `LoginPage` и `InventoryPage` с конструктором, локаторами и методами.
- [ ] Тест читаем и использует Page Object.
- [ ] Page Object не содержит несвязанные страницы и весь тестовый сценарий.
- [ ] `npm run typecheck` выполнена успешно.
- [ ] `npm run test` выполнена успешно.
- [ ] В репозитории нет секретов и сгенерированных файлов.
- [ ] `result.md` заполнен.
- [ ] PR направлен в личную ветку `student/{student-name-slug}/master`.

# Лабораторна робота №3

## Модульне тестування програмного коду за допомогою Vitest

**Виконав:** Демешко Євгеній  
**Група:** 6.1213-пі.2  
**Дата виконання:** 14.12.2026

## Мета

Ознайомитися з принципами модульного тестування, створити автоматизовані unit tests у Vitest за схемою Arrange–Act–Assert, застосувати параметризовані тести та Boundary Value Analysis, проаналізувати code coverage.

## Тестове середовище

- Операційна система: Windows 11
- Node.js: v26.8.1
- npm: 11.5.2
- Test runner: Vitest 5.0.3
- Каталог проєкту: `lb3`

## Test Object

`src/shop-utils.js`

Експортовані функції:

- `calculateDiscount(price, percent)`
- `validateQuantity(quantity)`
- `getShippingCost(total)`

## Test Basis

| Функція | Правила |
|---------|---------|
| `calculateDiscount` | `price` — невід'ємне скінченне число; `percent` — від 0 до 100 включно; результат = `price - price × percent / 100`; некоректні аргументи → `Error` |
| `validateQuantity` | лише ціле число в діапазоні 1–10; допустиме → `true`, інакше → `false` |
| `getShippingCost` | `total` — невід'ємне скінченне число; `total < 1000` → `100`; `total ≥ 1000` → `0`; некоректне значення → `Error` |

Тексти помилок у коді:

- `Price must be a non-negative number`
- `Discount must be between 0 and 100`
- `Total must be a non-negative number`

## Test Design

### calculateDiscount

**Test Conditions:** коректний розрахунок знижки; нижня і верхня межа `percent`; від'ємна ціна; знижка поза діапазоном; нескінченні `price` і `percent` (додатково для покриття гілок).

**Test Data (основні сценарії з методички):**

| price | percent | Expected |
|------:|--------:|----------|
| 100 | 10 | 90 |
| 100 | 0 | 100 |
| 100 | 100 | 0 |
| −10 | 10 | Error (ціна) |
| 100 | 101 | Error (знижка) |

Перевірка помилки для від'ємної ціни (сценарій 3 з методички) використовує `toThrow` із обгорткою `() => calculateDiscount(...)`, щоб Vitest перехопив виняток під час виконання.

### validateQuantity

**Equivalence partitions:**

| Partition | Приклади | Expected |
|-----------|----------|----------|
| `< 1` | 0 | false |
| `1–10`, ціле | 1, 2, 9, 10 | true |
| `> 10` | 11 | false |
| не ціле | 1.5 | false |

**Boundary Value Analysis:** 0 | 1 | 2 та 9 | 10 | 11 плюс 1.5 для правила «тільки ціле».

Усі сім пар даних оформлено одним `test.for()` з шаблоном назви `validateQuantity($quantity) returns $expected`.

### getShippingCost

**Гілки логіки:**

| total | Expected |
|------:|----------|
| 999 | 100 (діапазон `< 1000`) |
| 1000 | 0 (межа `≥ 1000`) |
| −1 | Error |
| NaN | Error (додатково для повного branch coverage) |

## Структура тестів

Файл `tests/shop-utils.test.js`: три блоки `describe` за функціями. Приклад першого тесту з AAA:

```javascript
test(
    'returns 90 for price 100 and discount 10%',
    () => {
        const price = 100;
        const percent = 10;

        const result = calculateDiscount(price, percent);

        expect(result).toBe(90);
    }
);
```

Параметризований фрагмент для `validateQuantity`:

```javascript
test.for([
    { quantity: 0, expected: false },
  // ...
])(
    'validateQuantity($quantity) returns $expected',
    ({ quantity, expected }) => {
        expect(validateQuantity(quantity)).toBe(expected);
    }
);
```

## Результати тестування

Прогін: `npx vitest run` (каталог `lb3`), 14.12.2026.

| Група тестів | Кількість | Result |
|--------------|----------:|--------|
| calculateDiscount | 7 | Pass |
| validateQuantity | 7 | Pass |
| getShippingCost | 4 | Pass |
| **Разом** | **18** | **Pass** |

Жодного Fail не виявлено: Actual Result збігся з Expected Result для всіх перевірок.

Вивід `npx vitest run` у PowerShell (каталог `lb3`):

![Прогін Vitest: 18 тестів Pass](screenshots/01-vitest-run.png)

## Coverage

Прогін: `npm run coverage` (каталог `lb3`).

| Metric | Result |
|--------|-------:|
| Statements | 100% (11/11) |
| Branches | 100% (18/18) |
| Functions | 100% (3/3) |
| Lines | 100% (11/11) |

Vitest повідомив: «No files with missing coverage».

Вивід `npm run coverage` у PowerShell:

![Coverage report: 100% для shop-utils.js](screenshots/02-coverage.png)

Для перегляду непокритих рядків по гілках локально можна відкрити `coverage/index.html` у браузері після прогону coverage.

**Що залишилось поза тестами за змістом вимог:** інші некоректні варіанти `percent` (наприклад, −1) або `Infinity` не додавались окремо — гілки валідації вже покриті сценаріями з `NaN` і `percent = 101`. Coverage показує лише те, які рядки й умови виконувались під час прогону; він не доводить, що всі бізнес-вимоги вичерпні.

## Висновок

З Test Basis для трьох функцій сформовано unit-тести у Vitest з групуванням через `describe`, структурою AAA і assertion `expect`. Для `validateQuantity` застосовано BVA та `test.for()`. Для помилкових вхідних даних використано `toThrow` з повідомленнями з коду. Усі 18 тестів пройшли успішно. Coverage report зафіксував повне виконання `shop-utils.js` за метриками Statements, Branches, Functions і Lines. Навіть при 100% coverage якість тестів залежить від правильності Test Data та Expected Result, а не лише від відсотка покриття.

## Контрольні питання

1. **Що таке Unit Testing?**  
   Перевірка окремої одиниці коду (тут — функції в `shop-utils.js`) ізольовано від інших частин системи. У роботі кожен тест викликає одну функцію і порівнює результат або виняток з очікуванням.

3. **Для чого використовується `test()` у Vitest?**  
   Оголошує один автоматизований тест із назвою-сценарієм і функцією, яку Vitest виконує під час `vitest run`.

4. **Для чого використовується `expect()`?**  
   Створює assertion: порівнює фактичний результат (число, boolean, виняток) з очікуваним, наприклад `expect(result).toBe(90)`.

5. **Що таке assertion?**  
   Перевірка, що фактична поведінка відповідає Expected Result. У Vitest це ланцюжок після `expect`, зокрема `toBe` або `toThrow`.

6. **Що означає схема ААА (Arrange–Act–Assert)?**  
   Три етапи тесту: підготовка даних, виклик тестованої функції, перевірка результату.

7. **Що відбувається на етапі Arrange?**  
   Задаються вхідні дані, наприклад `const price = 100` і `const percent = 10`.

8. **Що відбувається на етапі Act?**  
   Виконується тестована функція, наприклад `const result = calculateDiscount(price, percent)`.

9. **Що відбувається на етапі Assert?**  
   Порівнюється результат із очікуванням, наприклад `expect(result).toBe(90)`.

10. **Для чого використовується `describe()`?**  
    Групує пов’язані тести в іменований набір, наприклад усі перевірки `calculateDiscount` в одному блоці.

11. **Для чого використовується `toThrow()`?**  
    Перевіряє, що виклик функції кидає `Error` з очікуваним текстом, як у тесті для від'ємної ціни.

12. **Чому виклик функції при `toThrow()` передається всередині іншої функції?**  
    Vitest має сам викликати код у момент перевірки, щоб перехопити виняток. Прямий виклик `calculateDiscount(-10, 10)` кинув би помилку до того, як спрацює `expect`.

13. **Для чого використовується `test.for()`?**  
    Запускає один шаблон тесту для багатьох наборів даних; для `validateQuantity` це сім boundary-значень без дублювання однакової структури тесту.

17. **Що показує Code Coverage?**  
    Які рядки, гілки умов і функції виконувались під час прогону тестів. У цій роботі HTML-звіт у `coverage/` показує повне покриття `shop-utils.js`.

19. **Чому 100% Coverage не гарантує відсутність дефектів?**  
    Coverage не перевіряє, чи правильні Test Data й Expected Result і чи враховані всі вимоги. Можна виконати всі гілки, але пропустити логічну помилку в очікуванні, як у прикладі з методички про додаткові бали.
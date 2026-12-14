# Лабораторна робота №2

## Проєктування тестів. Checklist, Test Cases та Decision Table

**Виконав:** Демешко Євгеній  
**Група:** 6.1213-пі.2  
**Дата виконання:** 14.12.2026

## Мета

Навчитися визначати умови тестування на основі вимог, формувати checklist, описувати test cases, розрізняти позитивні та негативні перевірки, застосовувати Decision Table і фіксувати Pass / Fail.

Порядок роботи: Test Basis → Test Conditions → Checklist → Test Cases → Execution.

## Тестовий об’єкт

SauceDemo  
https://www.saucedemo.com/

## Тестове середовище

- Операційна система: Windows 11
- Браузер: Google Chrome 158.0.8127.108
- Дата тестування: 14.12.2026

## Test Basis

| ID | Умова | Очікувана поведінка |
|----|--------|---------------------|
| TB-01 | Поле Username порожнє | Авторизація не виконується. Повідомлення: «Epic sadface: Username is required» |
| TB-02 | Username заповнений, Password порожній | Авторизація не виконується. Повідомлення: «Epic sadface: Password is required» |
| TB-03 | Допустимі облікові дані | Usernames: `standard_user`, `locked_out_user`, `problem_user`, `performance_glitch_user`, `error_user`, `visual_user`. Пароль для них: `secret_sauce` |
| TB-04 | Валідні дані і користувач не заблокований | Після Login система переходить на `/inventory.html`, сторінку Products |
| TB-05 | `locked_out_user` навіть із правильним паролем | Login відхиляється. Повідомлення: «Epic sadface: Sorry, this user has been locked out.» |
| TB-06 | Username або Password не збігаються з допустимими даними | Login відхиляється. Повідомлення: «Epic sadface: Username and password do not match any user in this service» |

Порожній Username і порожній Password SauceDemo перевіряє окремо, до звірки облікових даних. Тому TB-01 і TB-02 не входять у Decision Table і лишаються окремими пунктами checklist.

## Test Conditions

На цьому етапі зафіксовано лише те, що треба перевірити. Кроків тут немає.

- **TCND-01.** Успішна авторизація валідного користувача.
- **TCND-02.** Авторизація з неправильним Username.
- **TCND-03.** Авторизація з неправильним Password.
- **TCND-04.** Авторизація з порожнім Username.
- **TCND-05.** Авторизація з порожнім Password.
- **TCND-06.** Авторизація заблокованого користувача.

## Checklist

| ID | Що перевірити | Basis | Чи достатньо деталей |
|----|----------------|-------|----------------------|
| TCND-01 | Валідний незаблокований користувач входить і потрапляє на Products | TB-03, TB-04 | Ні. Не названі конкретний username, сторінка старту, кнопка і ознака успіху. Потрібен test case |
| TCND-02 | Неправильний Username відхиляється повідомленням про невідповідність даних | TB-06 | Частково. Текст відмови відомий, але не задані конкретні значення полів |
| TCND-03 | Неправильний Password відхиляється тим самим повідомленням | TB-06 | Частково. Та сама прогалина, тому нижче оформлено TC-LOGIN-02 |
| TCND-04 | Порожній Username не авторизує і показує «Username is required» | TB-01 | Так для швидкої перевірки: поле порожнє, текст помилки заданий |
| TCND-05 | Заповнений Username і порожній Password показують «Password is required» | TB-02 | Так: умова і текст помилки вже визначені |
| TCND-06 | `locked_out_user` із правильним паролем отримує відмову про блокування | TB-05 | Частково. Повідомлення відоме, кроки і дані винесені в TC-LOGIN-03 |

Сторінка, з якої починається кожна перевірка:

![Сторінка Login SauceDemo](screenshots/01-login-page.png)

## Test Cases

### TC-LOGIN-01

| Поле | Значення |
|------|----------|
| ID | TC-LOGIN-01 |
| Title | Успішна авторизація standard_user |
| Type | Positive |
| Preconditions | Відкрита сторінка Login SauceDemo. Користувач не авторизований |
| Test Data | Username: `standard_user`. Password: `secret_sauce` |
| Steps | 1. У поле Username ввести `standard_user`. 2. У поле Password ввести `secret_sauce`. 3. Натиснути кнопку Login |
| Expected Result | Після введення `standard_user` і правильного пароля та натискання Login користувач успішно авторизується і переходить на сторінку Products |
| Actual Result | Після введення `standard_user` і правильного пароля та натискання Login відкрилася сторінка Products. Адреса: `https://www.saucedemo.com/inventory.html`. У каталозі шість товарів |
| Result | Pass |

Дані перед натисканням Login:

![TC-LOGIN-01: заповнені standard_user і пароль](screenshots/02-tc-login-01-filled.png)

Сторінка після Login:

![TC-LOGIN-01: сторінка Products](screenshots/03-tc-login-01-products.png)

### TC-LOGIN-02

Перевіряє TCND-03.

| Поле | Значення |
|------|----------|
| ID | TC-LOGIN-02 |
| Title | Відмова у вході з неправильним паролем |
| Type | Negative |
| Preconditions | Відкрита сторінка Login SauceDemo. Користувач не авторизований |
| Test Data | Username: `standard_user`. Password: `wrong_password` |
| Steps | 1. У поле Username ввести `standard_user`. 2. У поле Password ввести `wrong_password`. 3. Натиснути кнопку Login |
| Expected Result | Після введення `standard_user` і пароля `wrong_password` та натискання Login авторизація не виконується. Користувач лишається на сторінці Login. Система показує «Epic sadface: Username and password do not match any user in this service» |
| Actual Result | Після введення `standard_user` і пароля `wrong_password` та натискання Login сторінка Products не відкрилась. Адреса лишилась `https://www.saucedemo.com/`. Система показала «Epic sadface: Username and password do not match any user in this service» |
| Result | Pass |

Дані перед натисканням Login:

![TC-LOGIN-02: standard_user і неправильний пароль](screenshots/06-tc-login-02-filled.png)

Відмова:

![TC-LOGIN-02: повідомлення про невідповідність облікових даних](screenshots/07-tc-login-02-error.png)

### TC-LOGIN-03

Перевіряє TCND-06.

| Поле | Значення |
|------|----------|
| ID | TC-LOGIN-03 |
| Title | Відмова у вході заблокованого користувача |
| Type | Negative |
| Preconditions | Відкрита сторінка Login SauceDemo. Користувач не авторизований |
| Test Data | Username: `locked_out_user`. Password: `secret_sauce` |
| Steps | 1. У поле Username ввести `locked_out_user`. 2. У поле Password ввести `secret_sauce`. 3. Натиснути кнопку Login |
| Expected Result | Після введення `locked_out_user` і правильного пароля та натискання Login авторизація відхиляється. Користувач лишається на сторінці Login. Система показує «Epic sadface: Sorry, this user has been locked out.» |
| Actual Result | Після введення `locked_out_user` і пароля `secret_sauce` та натискання Login сторінка Products не відкрилась. Адреса лишилась `https://www.saucedemo.com/`. Система показала «Epic sadface: Sorry, this user has been locked out.» |
| Result | Pass |

Дані перед натисканням Login:

![TC-LOGIN-03: locked_out_user і правильний пароль](screenshots/08-tc-login-03-filled.png)

Відмова:

![TC-LOGIN-03: повідомлення про блокування](screenshots/09-tc-login-03-error.png)

## Decision Table

Умови:

1. Username входить до списку допустимих?
2. Password правильний?
3. Користувач заблокований?

Позначення: T = True, F = False, `-` = значення не впливає на результат.

Дії:

- A1 — перейти до Products
- A2 — показати повідомлення про блокування
- A3 — показати повідомлення про неправильні credentials

| Умова / дія | R1 | R2 | R3 | R4 | R5 |
|-------------|----|----|----|----|----|
| Username входить до списку допустимих? | T | T | F | T | F |
| Password правильний? | T | T | T | F | F |
| Користувач заблокований? | F | T | - | - | - |
| A1: Products | X | | | | |
| A2: Locked message | | X | | | |
| A3: Invalid credentials | | | X | X | X |

- **R1.** Валідний Username, правильний пароль, користувач не заблокований → Products.
- **R2.** Валідний Username, правильний пароль, користувач заблокований → відмова з повідомленням про блокування.
- **R3.** Невалідний Username і правильний пароль → повідомлення про невідповідність облікових даних. Ознака блокування не застосовується.
- **R4.** Валідний Username і неправильний пароль → те саме повідомлення про невідповідність.
- **R5.** Невалідний Username і неправильний пароль → те саме повідомлення про невідповідність.

Порожній Username і порожній Password у таблицю не входять.

### Покриття Test Cases

| Правило | Test Case |
|---------|-----------|
| R1 | TC-LOGIN-01 |
| R2 | TC-LOGIN-03 |
| R3 | окремого test case немає |
| R4 | TC-LOGIN-02 |
| R5 | окремого test case немає |

Decision Table показала дві комбінації, яких немає серед детальних test cases: вхід із невідомим ім’ям (R3) і вхід, де хибні одразу обидва поля (R5). Обидві за TB-06 мають дати повідомлення про невідповідність даних. Нові test cases для них не створювались: мета таблиці тут — побачити пропущені перевірки. TCND-02 лишається в checklist і якраз відповідає R3, але без покрокового test case.

## Результати виконання

| ID | Type | Result |
|----|------|--------|
| TC-LOGIN-01 | Positive | Pass |
| TC-LOGIN-02 | Negative | Pass |
| TC-LOGIN-03 | Negative | Pass |

Для негативних перевірок Pass означає, що система відхилила вхід саме так, як вимагає Test Basis. Actual Result збігся з Expected Result, тому Fail немає і окремий Issue не створювався.

## Висновок

З Test Basis для Login отримано шість Test Conditions. Checklist достатній для порожніх полів, бо текст помилки вже заданий. Для успішного входу, хибного пароля і заблокованого користувача деталей не вистачало, тому їх оформлено як TC-LOGIN-01, TC-LOGIN-02 і TC-LOGIN-03. Прогін на SauceDemo дав Pass для всіх трьох: `standard_user` потрапляє на Products, хибний пароль і `locked_out_user` лишаються на Login із повідомленнями з TB-06 і TB-05. Decision Table з п’яти правил покрита цими трьома cases лише частково: без окремого test case лишились R3 і R5.

## Контрольні питання

1. **Що таке Test Basis і навіщо він потрібний?**  
   Test Basis — це основа тесту: вимоги, правила або інший опис того, що система повинна робити. Без неї Expected Result доводиться вгадувати. У цій роботі основа — TB-01…TB-06 для Login.

2. **Чим Test Condition відрізняється від Test Case?**  
   Test Condition відповідає на питання «що перевірити» і не розписує кроки. Test Case вже каже, з якими даними, з якої сторінки, які дії виконати і який результат вважати успішним.

3. **На яке питання відповідає Test Analysis?**  
   На питання «що саме потрібно перевірити?». На цьому етапі зі Test Basis з’являються Test Conditions.

4. **На яке питання відповідає Test Design?**  
   На питання «як це перевірити?». Тут умови перетворюються на checklist, test cases і Decision Table.

5. **Для чого використовується checklist?**  
   Щоб коротко зафіксувати набір перевірок без повного опису кожного кроку. Його достатньо там, де умова і очікуваний результат уже однозначні.

6. **Чому checklist не завжди може замінити детальний test case?**  
   З рядка «успішна авторизація» не видно, який username взяти, звідки почати, що натиснути і як зрозуміти, що перевірка пройшла. Інша людина може виконати її інакше й отримати інший результат.

7. **Чим positive test відрізняється від negative test?**  
   Positive test перевіряє штатний успішний сценарій, наприклад вхід `standard_user`. Negative test перевіряє, що система правильно відхиляє неприпустимі дані або заблокованого користувача.

8. **Чому negative test може мати результат Pass?**  
   Pass означає, що Actual Result збігся з Expected Result. Для негативного тесту очікується саме відмова. Якщо відмова і текст помилки правильні, результат — Pass. У цій роботі так вийшло для TC-LOGIN-02 і TC-LOGIN-03.

9. **Для чого використовується Decision Table?**  
   Щоб систематично перебрати комбінації умов і не пропустити важливу пару Username та Password. Тут таблиця показала R3 і R5, для яких окремого test case немає.

10. **Навіщо порівнювати Expected Result та Actual Result?**  
    Expected Result задається до виконання зі Test Basis. Actual Result — це те, що спостерігали. Порівняння показує, чи система поводиться як вимагають умови, і дає Pass або Fail без підгонки очікування під факт.

11. **Що означають Pass та Fail?**  
    Pass — Actual Result збігається з Expected Result. Fail — не збігається. У разі Fail очікуваний результат не переписують і не ставлять Pass, щоб «зійшлося»: фіксують фактичну поведінку.

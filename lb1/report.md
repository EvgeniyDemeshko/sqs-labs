# Лабораторна робота №1

## Аналіз якості програмного продукту. Виявлення та документування аномалій

**Виконав:** Демешко Євгеній  
**Група:** 6.1213-пі.2
**Дата виконання:** 07.12.2026

## Тестовий об’єкт

SauceDemo  
https://www.saucedemo.com/

## Тестове середовище

- Операційна система: Windows 11
- Браузер: Google Chrome 158.0.8127.108
- Дата тестування: 07.12.2026

## Базовий сценарій

За допомогою облікового запису `standard_user` було перевірено авторизацію, перегляд каталогу, додавання товару до кошика та оформлення замовлення.

Пароль для тестових облікових записів: `secret_sauce`.

На сторінці входу доступні поля Username і Password та кнопка Login.

![Сторінка входу SauceDemo](screenshots/01-login-page.png)

Після входу як `standard_user` відкрилась сторінка Products. У каталозі шість товарів, у кожного власне зображення і ціна.

![Каталог Products для standard_user](screenshots/03-standard-products.png)

До кошика додано Sauce Labs Backpack ($29.99). Біля піктограми кошика з’явилась кількість товарів.

![Рюкзак додано до кошика](screenshots/04-standard-added-backpack.png)

У кошику та сама позиція, кількість 1, ціна $29.99.

![Кошик із Sauce Labs Backpack](screenshots/05-standard-cart.png)

Форму Checkout заповнено даними: Євгеній, Демешко, індекс 69000.

![Форма Checkout: Your Information](screenshots/07-standard-checkout-filled.png)

Після Continue відкрився огляд замовлення: Item total $29.99, Tax $2.40, Total $32.39.

![Огляд замовлення перед Finish](screenshots/08-standard-overview.png)

Після Finish замовлення завершено: «Thank you for your order!».

![Замовлення завершено](screenshots/09-standard-complete.png)

Вихід виконано через меню: Logout.

![Меню із пунктом Logout](screenshots/10-standard-menu.png)

Основний сценарій було завершено успішно. Поведінку `standard_user` далі використано як базу для порівняння.

## Виявлені аномалії

| № | Користувач | Короткий опис | Severity | Priority | Issue |
|---|------------|----------------|----------|----------|-------|
| 1 | performance_glitch_user | Затримка близько 5,1 с під час відкриття Products після Login | Medium | Medium | [#1](https://github.com/EvgeniyDemeshko/sqs-labs/issues/1) |
| 2 | problem_user | Усі товари на Products мають одне й те саме зображення | Medium | Medium | [#2](https://github.com/EvgeniyDemeshko/sqs-labs/issues/2) |
| 3 | visual_user | Ціни не збігаються з standard_user і змінюються між входами; зображення та розмітка карток порушені | High | High | [#3](https://github.com/EvgeniyDemeshko/sqs-labs/issues/3) |

Для `performance_glitch_user` після Login сторінка Products відкрилась приблизно за 5,1 с. Той самий перехід для `standard_user` тривав близько 0,1 с. Сам каталог після очікування виглядає так само, як у базовому сценарії.

![Products після входу performance_glitch_user](screenshots/22-glitch-products.png)

Для `problem_user` назви й ціни товарів збігаються з `standard_user`, але замість окремих фотографій скрізь показано одне зображення собаки з м’ячем.

![Однакове зображення всіх товарів для problem_user](screenshots/30-problem-products.png)

Для `visual_user` на зафіксованому екрані ціни були такими: Backpack $49.19, Bike Light $75.94, Bolt T-Shirt $44.68, Fleece Jacket $12.87, Onesie $63.25, T-Shirt (Red) $26.12. У `standard_user` ті самі товари коштують $29.99, $9.99, $15.99, $49.99, $7.99 і $15.99. Повторний вхід дав інший набір цін, тобто ціни не лише хибні відносно бази, а й нестабільні. Зображення рюкзака замінене і ширше за сусідні, кнопка Add to cart червоної футболки виходить за картку, а кошик перекриває сортування.

![Каталог visual_user з іншими цінами та зламаною розміткою](screenshots/50-visual-products.png)

## Висновок

Базовий сценарій покупки для `standard_user` проходить від Login до Finish без збоїв. Порівняння з іншими обліковими записами показало три аномалії: багатосекундна затримка відкриття Products, однакові зображення товарів і некоректні нестабільні ціни разом із візуальними зсувами. Відмінність від `standard_user` сама по собі ще не є дефектом і потребує аналізу.

Окремо перевірено `locked_out_user`. Вхід відхилено повідомленням «Sorry, this user has been locked out.» За назвою облікового запису це очікувана поведінка заблокованого користувача, тому відмову у вході не зареєстровано як аномалію.

![Очікувана відмова у вході для locked_out_user](screenshots/60-locked-expected-error.png)

# Верстак — интернет-магазин столов

## Контрольная работа №1

Тема: «HTML и CSS: разработка многостраничного сайта».

Дисциплина: «Фронтенд и бэкенд разработка», 3 семестр, 2026/2027 уч. год.

Студент: **Прищепа Александр Андреевич, ЭФБО-02-25** 

Ссылка на github pages: **https://alex304343.github.io/kr1-html-css-shop/**
## Описание проекта

Многостраничный HTML/CSS-сайт магазина столов: обеденных, письменных, журнальных и барных.

## Структура проекта

```
kr1-html-css-shop/
├── index.html        
├── catalog.html      
├── product.html      
├── order.html        
├── delivery.html     
├── contacts.html     
├── css/style.css     
├── js/main.js        
├── images/           
├── README.md
└── .gitignore
```

## Используемые технологии

- CSS3: переменные, Flexbox, Grid, sticky/fixed/absolute, БЭМ
- JavaScript 
- GitHub и GitHub Pages


## Страницы

| Страница | Что на ней |
|---|---|
| `index.html` | hero, преимущества (`#advantages`), популярные столы (`#popular`), отзывы (`#reviews`), вопросы (`#faq`) |
| `catalog.html` | карточки товаров, категории, статический блок фильтров |
| `product.html` | изображение и описание, цена, таблица характеристик, таблица комплектаций, модальное окно |
| `order.html` | форма заявки: имя, e-mail, телефон, модель, комментарий, согласие, отправка |
| `contacts.html` | адрес, часы работы, форма обратной связи |

Во всех страницах: корректная структура HTML, уникальные `title` и `meta description`, единое меню, общий `css/style.css`, один `main`, шапка и подвал.

## Где что реализовано

- **Семантика**: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `address`, `figure`.
- **Навигация**: единое меню на всех страницах, активный пункт `site-nav__link--active`, якорные ссылки `index.html#advantages`, `#popular`, `#reviews`, `#faq`, `#contacts` в подвале.
- **Карточки**: `product-card` с бейджами «Хит», «Скидка», «Новинка» и модификаторами `--discount`, `--new`, `--hit`.
- **Таблицы**: `caption`, `thead`, `tbody`, `th`, `td` (характеристики, комплектации, условия доставки).
- **Формы**: у каждого поля `label` с совпадающими `for`/`id`, атрибуты `name`, `required`, `type="email"`, `type="tel"`, чекбокс согласия.
- **Модальное окно**: `<dialog>` на `product.html`, кнопка «Быстрая заявка», закрытие по крестику, кнопке «Отмена» и клику по фону.
- **CSS-переменные**: блок `:root` в начале `css/style.css`.
- **Состояния**: `:hover`, `:focus-visible`, `:disabled`, `:user-invalid`.
- **Flexbox**: шапка, меню, группы кнопок, чипсы категорий, внутренняя раскладка карточки.
- **Grid**: сетка карточек, страница каталога с фильтрами, страница товара (`grid-template-areas`), hero, подвал.
- **БЭМ**: `site-header`, `site-nav__link--active`, `product-card__badge--discount`, `order-form__field--check` и др.
- **Позиционирование**: `relative` + `absolute` (карточка и бейдж, размерные линии на чертеже), `sticky` (шапка и фильтры), `fixed` (кнопка «Наверх»)

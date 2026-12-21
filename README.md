<div align="center">

<img src="docs/cover.jpg" alt="Rusoil — оптовые поставки топлива" width="100%" />

# Rusoil — корпоративный сайт оптовых поставок топлива

**Сайт компании из Набережных Челнов: продукты, услуги, калькулятор стоимости, блог, форма заявки и обратный звонок.**

[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=white)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=flat-square&logo=shadcnui&logoColor=white)](https://ui.shadcn.com)

</div>

---

## О проекте

**Rusoil** — корпоративный сайт компании, специализирующейся на оптовых поставках топлива в Набережных Челнах и Татарстане. Сайт рассказывает о продукции и услугах, показывает преимущества компании, ведёт новости и собирает заявки через интерактивные формы.

## Возможности

- **Каталог продукции** — виды топлива, характеристики и условия поставки.
- **Услуги и преимущества** — отдельные секции с описанием работы компании.
- **Калькулятор стоимости** — выбор типа топлива, расчёт с учётом региона и доставки.
- **Формы обратной связи** — заявка на поставку и обратный звонок с валидацией и состояниями загрузки.
- **Блог и контакты** — новости компании, контактная информация, карта.
- **Адаптивная вёрстка** — мобильное меню и сетки для всех экранов.

## Технологии

| Слой | Технологии |
|------|------------|
| UI | React 18, Tailwind CSS, shadcn/ui, Lucide React |
| Сборка | Vite |
| Состояние | React hooks |
| Секции | `Header`, `HeroSection`, `ProductsSection`, `ServicesSection`, `AboutSection`, `BlogSection`, `ContactsSection`, `Footer` |
| Интерактив | `CostCalculatorModal`, `CallRequestModal` |

## Разработка

```bash
npm install
npm run dev       # dev-сервер
npm run build     # production-сборка в dist/
npm run preview   # предпросмотр сборки
```

## Структура

```
src/
├── components/
│   ├── ui/                 # базовые UI-компоненты (shadcn/ui)
│   └── rusoil/             # секции и модальные окна сайта
├── lib/
│   └── utils.js            # утилиты
├── App.jsx                 # сборка страницы
├── main.jsx                # точка входа
└── index.css               # глобальные стили
```

## Автор

Сделано в [**Bansheebbyy**](https://bansheee46.github.io/Bansheebbyy/) — digital-студия уютных интерфейсов · 2026  
[GitHub](https://github.com/Bansheee46) · [Все проекты](https://github.com/Bansheee46?tab=repositories)

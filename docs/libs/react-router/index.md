---
description: Обзор актуального React Router — режимы Declarative, Data и Framework, установка и ссылки на официальную документацию
---

# React Router

[:octicons-tag-24: React Router v8](https://reactrouter.com/home)

**React Router** — маршрутизатор для React с несколькими стратегиями использования. Его можно подключить как небольшую библиотеку для клиентской навигации или развернуть как полноценный фреймворк с загрузкой данных, серверным рендерингом и статической генерацией.

Основной пакет в текущей документации — [`react-router`](https://www.npmjs.com/package/react-router). API для браузера, например `RouterProvider`, импортируют из `react-router/dom`.

Официальная документация: [reactrouter.com/home](https://reactrouter.com/home).

!!!info "Предыдущие версии"

    На этом сайте сохранены переводы более ранних выпусков: [React Router v6](../react-router.6/index.md) и [React Router v5](../react-router.5.md).

## Три режима

React Router работает в трёх режимах. Возможности нарастают от декларативного режима к режиму данных и далее к режиму фреймворка: каждый следующий режим добавляет функции и берёт на себя больше архитектурных решений.

Режим определяется верхнеуровневым API роутера. Подробное сравнение — в руководстве [Picking a Mode](https://reactrouter.com/start/modes).

### Декларативный режим

Декларативный режим даёт базовую маршрутизацию: сопоставление URL с компонентами, переходы по приложению и активные состояния ссылок через `<Link>`, `useNavigate` и `useLocation`. Маршруты описывают в дереве React с помощью `<Routes>` и `<Route>`.

```jsx
import { BrowserRouter, Routes, Route, Link } from "react-router";

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
      </nav>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
      </Routes>
    </BrowserRouter>
  );
}
```

Приложение оборачивают в `<BrowserRouter>`:

```jsx
import { BrowserRouter } from "react-router";

ReactDOM.createRoot(root).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>,
);
```

### Режим данных

В режиме данных конфигурацию маршрутов выносят из рендера React. Появляются загрузка данных, действия форм, состояния ожидания и API вроде `loader`, `action` и `useFetcher`.

```jsx
import { createBrowserRouter } from "react-router";
import { RouterProvider } from "react-router/dom";

const router = createBrowserRouter([
  {
    path: "/",
    Component: Root,
    loader: loadRootData,
  },
  {
    path: "teams/:teamId",
    loader: async ({ params }) => {
      const team = await fetchTeam(params.teamId);
      return { name: team.name };
    },
    Component: Team,
  },
]);

ReactDOM.createRoot(root).render(
  <RouterProvider router={router} />,
);
```

Роутер создают один раз вне дерева React и передают в `<RouterProvider>`. Дополнительные маршруты можно добавлять программно через `patchRoutesOnNavigation`.

### Режим фреймворка

Режим фреймворка оборачивает режим данных Vite-плагином и даёт полный опыт React Router:

- типобезопасный `href`;
- типобезопасный Route Module API;
- автоматическое разделение кода;
- стратегии SPA, SSR и статического рендеринга.

Маршруты задают в `app/routes.ts`:

```ts
import { index, route } from "@react-router/dev/routes";

export default [
  index("./home.tsx"),
  route("products/:pid", "./product.tsx"),
];
```

Модуль маршрута экспортирует загрузчик и компонент с типизированными данными:

```tsx
import type { Route } from "./+types/product.tsx";

export async function loader({ params }: Route.LoaderArgs) {
  let product = await getProduct(params.pid);
  return { product };
}

export default function Product({
  loaderData,
}: Route.ComponentProps) {
  return <div>{loaderData.product.name}</div>;
}
```

## Как выбрать режим

Любой режим поддерживает разные архитектуры и цели деплоя, включая SPA и серверный рендеринг. Выбор зависит от того, сколько работы вы хотите оставить себе и сколько помощи ждать от React Router.

**Режим фреймворка** подходит, если вы:

- только начинаете и ещё не сложилось мнение об архитектуре;
- сравниваете React Router с Next.js, Solid Start, SvelteKit, Astro, TanStack Start и похожими фреймворками;
- хотите просто собирать приложение на React;
- рассматриваете серверный рендеринг как возможный вариант;
- переходите с Next.js.

Начало работы: [Framework Mode](https://reactrouter.com/start/framework/installation).

**Режим данных** подходит, если вы:

- хотите загрузку данных и при этом контролировать сборку, слой данных и серверные абстракции;
- уже используете data router из React Router 6.4 и вас это устраивает.

Начало работы: [Data Mode](https://reactrouter.com/start/data/installation).

**Декларативный режим** подходит, если вы:

- хотите использовать React Router как можно проще;
- пришли с более ранних версий и привыкли к `<BrowserRouter>`;
- уже используете слой данных, который сам закрывает состояния ожидания (local-first, фоновая репликация) или даёт для них свои абстракции;
- переходите с Create React App — в этом случае стоит также рассмотреть режим фреймворка.

Начало работы: [Declarative Mode](https://reactrouter.com/start/declarative/installation).

## Установка

### Декларативный режим и режим данных

Можно начать с шаблона Vite и выбрать React либо собрать проект привычным способом.

```bash
npx create-vite@latest
npm i react-router
```

В декларативном режиме оберните приложение в `<BrowserRouter>`. В режиме данных создайте роутер через `createBrowserRouter` и отрисуйте его через `<RouterProvider>` из `react-router/dom`.

- [Установка декларативного режима](https://reactrouter.com/start/declarative/installation)
- [Установка режима данных](https://reactrouter.com/start/data/installation)

### Режим фреймворка

Большинство проектов начинают с официального шаблона:

```bash
npx create-react-router@latest my-react-router-app
cd my-react-router-app
npm i
npm run dev
```

Приложение откроется по адресу `http://localhost:5173`. Готовые к деплою шаблоны ставятся так:

```bash
npx create-react-router@latest --template remix-run/react-router-templates/<template-name>
```

- [Установка режима фреймворка](https://reactrouter.com/start/framework/installation)

## Обновление

Если в React Router v7 уже включены актуальные future-флаги, переход на v8 обычно проходит без ломающих изменений. Команда рекомендует включать флаги по одному и выпускать приложение после каждого шага.

Перед обновлением до v8 проверьте минимальные версии:

- `node@22.22+`
- `react@19.2.7+` / `react-dom@19.2.7+`

Режим фреймворка также требует `vite@7+`.

В v8 пакет `react-router-dom` больше не реэкспортирует API. Импорты переносят на `react-router`, а DOM-специфичные API — на `react-router/dom`:

```js
import { Link, useLocation } from "react-router";
import { RouterProvider } from "react-router/dom";
```

Полное руководство: [Upgrading from v7](https://reactrouter.com/upgrading/v7).

## Официальная документация

- [Главная страница](https://reactrouter.com/home)
- [Выбор режима](https://reactrouter.com/start/modes)
- [Декларативный режим](https://reactrouter.com/start/declarative/installation)
- [Режим данных](https://reactrouter.com/start/data/installation)
- [Режим фреймворка](https://reactrouter.com/start/framework/installation)
- [Обновление с v7](https://reactrouter.com/upgrading/v7)
- [Справочник API](https://api.reactrouter.com/v8/)

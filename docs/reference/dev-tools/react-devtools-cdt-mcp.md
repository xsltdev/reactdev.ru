---
status: experimental
description: react-devtools-cdt-mcp даёт ИИ-агентам то же представление приложения, что и React DevTools
---

# React DevTools для агентов

!!!example "Экспериментальная возможность"

    **`react-devtools-cdt-mcp` — экспериментальный пакет.** Он построен на [экспериментальном API сторонних инструментов разработчика](https://developer.chrome.com/blog/devtools-for-agents-3p-tools) в [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp), поэтому и сами инструменты, и их вывод могут меняться между релизами.

<big>`react-devtools-cdt-mcp` даёт ИИ-агентам то же представление приложения, что и React DevTools: дерево компонентов, пропсы, хуки, владельцев, расположение в исходниках и время рендера.</big>

```js
import 'react-devtools-cdt-mcp/register';
```

## Обзор {#overview}

Агенты, которые управляют браузером через [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp), могут кликать, делать снимки и читать DOM, но DOM не говорит, какой компонент отрисовал кнопку, какое у неё состояние и почему взаимодействие было медленным.

`react-devtools-cdt-mcp` — небольшая браузерная библиотека, которую вы импортируете в отлаживаемую страницу. Она регистрирует группу React-инструментов на странице. Когда Chrome DevTools MCP подключается к этой странице, он автоматически обнаруживает инструменты, и агент может вызывать их как любой другой MCP-инструмент.

!!!note "Примечание"

    `react-devtools-cdt-mcp` — **не** MCP-сервер, и его не нужно добавлять в конфигурацию MCP-клиента. Он работает внутри страницы. Единственный MCP-сервер, который вы настраиваете, — Chrome DevTools MCP.

## Настройка {#setup}

#### Установите пакет {#install-the-package}

```bash
npm install --save-dev react-devtools-cdt-mcp
```

#### Импортируйте его до React {#import-it-before-react}

Импортируйте точку входа `register` в самом верху входного файла приложения, **до** любого импорта `react-dom`:

```js hl_lines="1"
import 'react-devtools-cdt-mcp/register';

import { createRoot } from 'react-dom/client';
import App from './App';

createRoot(document.getElementById('root')).render(<App />);
```

`react-devtools-cdt-mcp` должен загрузиться раньше React. Если импортировать его после React, инструменты не увидят ваши компоненты.

!!!warning "Подводный камень"

    `react-devtools-cdt-mcp` подключается к React так же, как расширение React DevTools, и заставляет React сообщать ему о каждом коммите. Это замедляет приложение, поэтому подключайте пакет только в сборках для разработки.

#### Настройте Chrome DevTools MCP {#set-up-chrome-devtools-mcp}

Агенту нужен [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) с включёнными [сторонними инструментами разработчика](https://developer.chrome.com/blog/devtools-for-agents-3p-tools). Следуйте [документации Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp#getting-started). Когда агент откроет страницу, которая импортирует `react-devtools-cdt-mcp/register`, он сможет получить список React-инструментов и вызвать их.

## Попробуйте {#try-it}

Чтобы увидеть, что возвращают инструменты, агент не нужен. Песочница на [официальной странице](https://react.dev/reference/dev-tools/react-devtools-cdt-mcp) импортирует `react-devtools-cdt-mcp/register` так же, как вы сделали бы в приложении, и добавляет небольшую **консоль инструментов** под приложением. Консоль обнаруживает React-инструменты так же, как Chrome DevTools MCP — через событие `devtoolstooldiscovery`, — и позволяет вызывать их вручную.

Выберите инструмент, измените JSON-параметры и нажмите **Run tool**. Пример сессии отладки, в которой вы играете роль агента:

1.  **Найдите компонент.** Вызовите `react_find_components` с `{"name": "Row"}`. У каждого результата есть `uid`, например `"r12"`, который принимают остальные инструменты.
2.  **Изучите его.** Вызовите `react_get_component_by_uid` с одним из этих uid и `"includeHooks": true`, чтобы увидеть пропсы и хуки.
3.  **Начните с экрана.** Выберите `react_get_component_by_dom_element`, нажмите **Pick element** и кликните товар в списке, чтобы получить хост-компонент, который его отрисовал.
4.  **Профилируйте взаимодействие.** Вызовите `react_start_profiling`, нажмите **Add to cart** в приложении, затем вызовите `react_stop_profiling`.
5.  **Посмотрите, что отрендерилось.** Вызовите `react_get_trace_overview`, затем `react_get_commit_report` для коммита `0`, чтобы увидеть, какие компоненты отрендерились в этом коммите и сколько занял каждый.

Пример приложения из этой песочницы:

```js
import { useState } from 'react';

const PRODUCTS = Array.from({ length: 20 }, (_, i) => ({
    id: i,
    name: 'Product ' + (i + 1),
    price: 10 + i,
}));

export default function App() {
    const [query, setQuery] = useState('');
    const visibleProducts = PRODUCTS.filter((product) =>
        product.name.toLowerCase().includes(query.toLowerCase())
    );
    return (
        <main>
            <Cart />
            <input
                value={query}
                onChange={(e) => setQuery(e.target.value)}
                placeholder="Filter products"
            />
            <ProductList products={visibleProducts} />
        </main>
    );
}

function Cart() {
    const [count, setCount] = useState(0);
    return (
        <header>
            <CartBadge count={count} />
            <button onClick={() => setCount((c) => c + 1)}>
                Add to cart
            </button>
        </header>
    );
}

function CartBadge({ count }) {
    return <span className="badge">Cart: {count}</span>;
}

function ProductList({ products }) {
    return (
        <ul>
            {products.map((product) => (
                <ProductRow key={product.id} product={product} />
            ))}
        </ul>
    );
}

function ProductRow({ product }) {
    return (
        <li>
            {product.name} <b>${product.price}</b>
        </li>
    );
}
```

```js
import 'react-devtools-cdt-mcp/register';

import { createRoot } from 'react-dom/client';
import App from './App';

createRoot(document.getElementById('root')).render(<App />);
```

!!!note "Примечание"

    Консоль инструментов в песочнице заменяет Chrome DevTools MCP, чтобы инструменты можно было попробовать на странице. В своём приложении этот код писать не нужно: Chrome DevTools MCP обнаруживает инструменты, а агент сам решает, какие из них вызвать.

## Справочник {#reference}

### Инструменты {#tools}

`react-devtools-cdt-mcp` регистрирует группу инструментов `react`. Агент вызывает эти инструменты через Chrome DevTools MCP.

-   `react_get_component_tree`: возвращает снимок дерева компонентов.
-   `react_find_components`: находит компоненты по имени.
-   `react_get_component_by_uid`: возвращает пропсы и хуки компонента.
-   `react_get_component_by_dom_element`: возвращает React-хост-компонент для DOM-элемента.
-   `react_get_parent_stack`: возвращает, где компонент смонтирован в дереве.
-   `react_get_owner_stack`: возвращает компоненты, которые создали компонент в своём JSX.
-   `react_get_owner_stack_trace`: возвращает стек владельцев компонента как трассировку стека.
-   `react_get_component_source`: возвращает, где определён компонент.
-   `react_start_profiling`: начинает запись времени рендера.
-   `react_stop_profiling`: останавливает запись времени рендера.
-   `react_get_trace_overview`: возвращает сводку по каждому коммиту в записи.
-   `react_get_commit_report`: возвращает, какие компоненты отрендерились в коммите и сколько занял каждый.

Компоненты идентифицируются короткими стабильными uid вроде `"r5"`. Uid остаётся тем же во всех инструментах и при повторных рендерах, но не переживает перезагрузку страницы.

Каждый инструмент возвращает обычный сериализуемый объект. Если инструмент завершается с ошибкой, он возвращает объект с сообщением `error`.

### `register(target?)` {#register}

Вызовите `register`, чтобы самостоятельно установить хук React DevTools и зарегистрировать React-инструменты в Chrome DevTools MCP, вместо импорта `react-devtools-cdt-mcp/register`.

```js
import { register } from 'react-devtools-cdt-mcp';

register();
```

#### Параметры {#register-parameters}

-   **опционально** `target`: глобальный объект, на котором устанавливается хук. По умолчанию `globalThis`.

#### Возвращаемое значение {#register-returns}

`register` возвращает объект с двумя свойствами:

-   `facade`: установленный хук React DevTools и состояние, из которого читают инструменты.
-   `unregister`: функция, которая прекращает регистрацию React-инструментов в Chrome DevTools MCP.

#### Ограничения {#register-caveats}

-   Вызывайте `register` до инициализации React, иначе React не подключится к хуку.
-   Повторный вызов `register` для того же `target` возвращает уже существующую регистрацию.

## Решение проблем {#troubleshooting}

#### Агент не видит React-инструменты {#my-agent-doesnt-see-any-react-tools}

Проверьте, что в настройке Chrome DevTools MCP включены [сторонние инструменты разработчика](https://developer.chrome.com/blog/devtools-for-agents-3p-tools). Затем проверьте, что страница, выбранная в Chrome DevTools MCP, импортирует `react-devtools-cdt-mcp/register`. Инструменты обнаруживаются для каждой страницы, когда она загружается или выбирается.

#### Дерево компонентов пустое {#the-component-tree-is-empty}

`react-devtools-cdt-mcp/register` импортировали после инициализации React. Перенесите импорт на самую первую строку входного файла, до любого импорта, который загружает `react-dom`.

#### Появляется ошибка про браузерное окружение {#im-getting-an-error-about-a-browser-like-environment}

`react-devtools-cdt-mcp/register` выбрасывает ошибку, если его импортируют вне браузера, например при серверном рендеринге или в тестах. Импортируйте его только из клиентского кода или сами вызовите `register()` из корня пакета там, где это безопасно.

#### Расположение в исходниках и стеки владельцев пустые {#source-locations-and-owner-stacks-are-empty}

Эти данные есть только в сборках React для разработки. Убедитесь, что вы запускаете сервер разработки приложения, а не production-сборку.

#### Uid перестал работать {#a-uid-stopped-working}

Uid не переживают перезагрузку страницы. После перезагрузки получите новые uid через `react_get_component_tree` или `react_find_components`.

<small>:material-information-outline: Источник &mdash; [https://react.dev/reference/dev-tools/react-devtools-cdt-mcp](https://react.dev/reference/dev-tools/react-devtools-cdt-mcp)</small>

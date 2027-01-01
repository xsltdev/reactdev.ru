---
description: Компонент встроенный в браузер form позволяет создавать интерактивные элементы управления для отправки информации
---

# &lt;form&gt;

<big>Компонент [встроенный в браузер `<form>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form) позволяет создавать интерактивные элементы управления для отправки информации.</big>

```js
<form action={search}>
    <input name="query" />
    <button type="submit">Search</button>
</form>
```

## Описание {#reference}

### `<form>` {#form}

Чтобы создать интерактивные элементы управления для отправки информации, отрендерите [встроенный компонент браузера `<form>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form).

```js
<form action={search}>
    <input name="query" />
    <button type="submit">Search</button>
</form>
```

[Другие примеры ниже.](#usage)

#### Пропсы {#props}

`<form>` поддерживает все [общие пропсы элементов](./common.md#props).

-   [`action`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form#action): строка с URL или функция. Если передать URL, форма ведёт себя как обычная HTML-форма. Если передать функцию, она обрабатывает отправку. См. [Обработка отправки формы через проп action](#handle-form-submission-with-an-action-prop).
    -   Если в `action` передана функция, React запускает её в [переходе](../../react/useTransition.md) по [паттерну пропа Action](../../react/useTransition.md#exposing-action-props-from-components).
    -   Функция может быть асинхронной. React вызывает её с одним аргументом — [данными формы](https://developer.mozilla.org/en-US/docs/Web/API/FormData) отправленной формы.
    -   Проп `formAction` у `<button>`, `<input type="submit">` или `<input type="image">` переопределяет этот `action`.
-   [`method`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form#method): строка, которая задаёт HTTP-метод, когда `action` — URL. По умолчанию `get`.
-   `onSubmit`: функция-[обработчик события](common.md#react-event-object). Срабатывает при отправке формы. См. [Обработка отправки формы через обработчик события](#handle-form-submission-with-an-event-handler).

#### Ограничения {#caveats}

-   Если в `action` или `formAction` передана функция, HTTP-метод будет `POST` независимо от значения пропа `method`.
-   Если в `action` или `formAction` передана функция, после успешного действия React сбрасывает все [неконтролируемые](input.md#reading-the-input-values-when-submitting-a-form) поля. См. [Сохранение значений формы после действия](#preserve-form-values-after-an-action).

## Использование {#usage}

### Обработка отправки формы через обработчик события {#handle-form-submission-with-an-event-handler}

Передайте функцию в обработчик события `onSubmit`, чтобы выполнить код при отправке формы. По умолчанию браузер отправляет данные формы на текущий URL и обновляет страницу. Вызов [`e.preventDefault()`](https://developer.mozilla.org/en-US/docs/Web/API/Event/preventDefault) в обработчике отменяет это поведение.

Если вы также передали функцию в `action`, React запустит её после `onSubmit`, если только `onSubmit` не вызвал `e.preventDefault()`.

```js
export default function Search() {
    function handleSubmit(e) {
        // Prevent the browser from reloading the page
        e.preventDefault();
        const form = e.target;
        const formData = new FormData(form);
        const query = formData.get('query');
        alert(`You searched for '${query}'`);
    }

    return (
        <form onSubmit={handleSubmit}>
            <input name="query" />
            <button type="submit">Search</button>
        </form>
    );
}
```

!!!note "Примечание"

    `onSubmit` работает в любой версии React и даёт прямой доступ к [событию отправки](https://developer.mozilla.org/en-US/docs/Web/API/HTMLFormElement/submit_event). Начиная с React 19 предпочтительный API для отправки форм — [проп `action`](#handle-form-submission-with-an-action-prop). С `action` React запускает отправку в [переходе](../../react/useTransition.md) и управляет состоянием ожидания и конкурентностью при нескольких отправках. Можно также использовать оптимистичные обновления, границы ошибок и [серверные функции](../../rsc/server-functions.md).

<a id="handle-form-submission-on-the-client"></a>

### Обработка отправки формы через проп action {#handle-form-submission-with-an-action-prop}

Передайте функцию в проп `action`, чтобы выполнить её при отправке формы. React вызывает функцию с объектом [`FormData`](https://developer.mozilla.org/en-US/docs/Web/API/FormData), в котором есть значения всех полей с атрибутом `name`. Поля могут быть [неконтролируемыми](input.md#reading-the-input-values-when-submitting-a-form). Пары `value`/`onChange`, обработчик `onSubmit` и `e.preventDefault()` не нужны.

Когда в `action` передана функция, React:

-   Запускает функцию в [переходе](../../react/useTransition.md).
-   Делает состояние ожидания доступным дочерним компонентам через [`useFormStatus`](../hooks/useFormStatus.md).
-   Передаёт ошибки ближайшей границе ошибки.
-   Сбрасывает неконтролируемые поля формы, когда функция завершается успешно. Чтобы сохранить значения, см. [Сохранение значений формы после действия](#preserve-form-values-after-an-action).

Если вы обрабатываете отправку вручную, то же поведение сброса можно [запросить через `requestFormReset`](../requestFormReset.md#requesting-a-reset-in-a-custom-form-action).

Поскольку действие выполняется в переходе, можно также использовать [`useActionState`](../../react/useActionState.md) для состояния формы и [`useOptimistic`](../../react/useOptimistic.md) для оптимистичного интерфейса. Про [серверные функции](../../rsc/server-functions.md) и прогрессивное улучшение см. [Обработка отправки формы серверной функцией](#handle-form-submission-with-a-server-function).

```js
export default function Search() {
    function search(formData) {
        const query = formData.get('query');
        alert(`You searched for '${query}'`);
    }
    return (
        <form action={search}>
            <input name="query" />
            <button type="submit">Search</button>
        </form>
    );
}
```

<a id="handle-form-submission-with-a-server-action"></a>

### Обработка отправки формы серверной функцией {#handle-form-submission-with-a-server-function}

Проп `action` у `<form>` может запускать серверную функцию (функцию с пометкой [`'use server'`](../../rsc/use-server.md)), когда пользователь отправляет форму. Пользователь может отправить такую форму до загрузки JavaScript или при отключённом JavaScript. Это совпадает с поведением форм, когда в `action` передан URL.

React вызывает серверную функцию с [`FormData`](https://developer.mozilla.org/en-US/docs/Web/API/FormData) формы и включает каждое поле с атрибутом `name`. Чтобы передать дополнительные данные, например ID из пропсов, см. [Передача дополнительных данных в действие](#passing-extra-data-to-an-action).

```jsx
import { addComment } from './actions.js';

function CommentForm() {
    return (
        <form action={addComment}>
            <textarea name="comment" />
            <button type="submit">Comment</button>
        </form>
    );
}
```

```js
// actions.js
'use server';

export async function addComment(formData) {
    const comment = formData.get('comment');
    // ...
}
```

#### Передача дополнительных данных в действие {#passing-extra-data-to-an-action}

Действие получает отправленный [`FormData`](https://developer.mozilla.org/en-US/docs/Web/API/FormData). Чтобы включить данные, которые пользователь не вводил, например ID из пропсов, используйте один из способов:

-   **Скрытые поля** добавляют значение в `FormData`. Значение видно в HTML, а `formData.get` возвращает строку. Пользователь может отправить форму до загрузки JavaScript.
-   **Привязка через `bind`** передаёт значение аргументом серверной функции, перед `formData`. Аргумент сохраняет тип, поэтому число остаётся числом. Он должен быть [сериализуемым](../../rsc/use-server.md#serializable-parameters-and-return-values). Пользователь может отправить форму до загрузки JavaScript.
-   **Функция в компоненте** читает пропсы и состояние напрямую. Она выполняется после загрузки JavaScript, а затем вызывает серверную функцию с этими значениями.

Клиент отправляет значения скрытых полей и привязанные аргументы. На сервере проверяйте, что вошедший пользователь имеет право выполнить действие. См. [Соображения безопасности](../../rsc/use-server.md#security).

#### Скрытые поля {#passing-extra-data-hidden-fields}

В серверном компоненте отрендерите `<input type="hidden">` с `name` и `value`. React включит это значение в `FormData`, который передаётся действию.

```jsx
// Server Component
import { updateCart } from './lib.js';

function AddToCart({ productId }) {
    async function addToCart(formData) {
        'use server';
        await updateCart(formData.get('productId'));
    }
    return (
        <form action={addToCart}>
            <input type="hidden" name="productId" value={productId} />
            <button type="submit">Add to Cart</button>
        </form>
    );
}
```

React включает `name` и `value` кнопки отправки в `FormData`, когда форму отправляет эта кнопка.

#### Привязка через `bind` {#passing-extra-data-bind}

В серверном компоненте вызовите [`bind`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind) у серверной функции и передайте привязанную функцию в `action`. Первым аргументом `bind` передайте `null`. Каждый аргумент после `null` идёт перед аргументом `formData`, который React передаёт при отправке формы.

```jsx
// Server Component
import { updateCart } from './lib.js';

function AddToCart({ productId }) {
    async function addToCart(productId, formData) {
        'use server';
        await updateCart(productId);
    }
    const addProductToCart = addToCart.bind(null, productId);
    return (
        <form action={addProductToCart}>
            <button type="submit">Add to Cart</button>
        </form>
    );
}
```

Когда форма отправлена, React вызывает `addProductToCart(formData)`, а тот вызывает `addToCart(productId, formData)`.

Если вы также используете [`useActionState`](../../react/useActionState.md), серверная функция получает `productId`, `previousState` и `formData` именно в этом порядке. Определите такую функцию в отдельном файле и привяжите её из клиентского компонента.

#### Функция в компоненте {#passing-extra-data-function}

Определите функцию, переданную в `action`, в клиентском компоненте, чтобы она могла читать пропсы или состояние компонента. Эта функция передаёт значения серверной функции.

```jsx
// AddToCart.js
'use client';

import { updateCart } from './actions.js';

function AddToCart({ productId }) {
    async function addToCart(formData) {
        await updateCart(productId, formData);
    }
    return (
        <form action={addToCart}>
            <button type="submit">Add to Cart</button>
        </form>
    );
}
```

```js
// actions.js
'use server';

export async function updateCart(productId, formData) {
    // ...
}
```

Поскольку `addToCart` выполняется в браузере, JavaScript компонента должен загрузиться, прежде чем форму можно будет отправить.

### Отображение состояния ожидания во время отправки формы {#display-a-pending-state-during-form-submission}

Чтобы показать состояние ожидания во время отправки формы, вызовите хук [`useFormStatus`](../hooks/useFormStatus.md) в компоненте, который рендерится внутри `<form>`, и прочитайте возвращённое свойство `pending`.

Здесь свойство `pending` показывает, что форма отправляется.

=== "App.js"

    ```js
    import { useFormStatus } from 'react-dom';
    import { submitForm } from './actions.js';

    function Submit() {
        const { pending } = useFormStatus();
        return (
            <button type="submit" disabled={pending}>
                {pending ? 'Submitting...' : 'Submit'}
            </button>
        );
    }

    function Form({ action }) {
        return (
            <form action={action}>
                <Submit />
            </form>
        );
    }

    export default function App() {
        return <Form action={submitForm} />;
    }
    ```

=== "CodeSandbox"

    <iframe src="https://codesandbox.io/embed/2qyqy4?view=Editor+%2B+Preview&module=%2Fsrc%2FApp.js" style="width:100%; height: 500px; border:0; border-radius: 4px; overflow:hidden;" title="serene-satoshi-2qyqy4" allow="accelerometer; ambient-light-sensor; camera; encrypted-media; geolocation; gyroscope; hid; microphone; midi; payment; usb; vr; xr-spatial-tracking" sandbox="allow-forms allow-modals allow-popups allow-presentation allow-same-origin allow-scripts"></iframe>

Подробнее о хуке `useFormStatus` читайте в [справочной документации](../hooks/useFormStatus.md).

### Оптимистическое обновление данных формы {#optimistically-updating-form-data}

Хук [`useOptimistic`](../../react/useOptimistic.md) позволяет оптимистично обновить интерфейс до завершения фоновой операции, например сетевого запроса. В формах это помогает сделать приложение отзывчивее. Когда пользователь отправляет форму, интерфейс сразу обновляется ожидаемым результатом, не дожидаясь ответа сервера.

Например, когда пользователь вводит сообщение и нажимает «Send», хук `useOptimistic` сразу показывает сообщение в списке с пометкой «Sending...», ещё до отправки на сервер. Такой «оптимистичный» подход создаёт ощущение скорости. Затем форма пытается действительно отправить сообщение в фоне. Когда сервер подтверждает получение, пометка «Sending...» снимается.

=== "App.js"

    ```js
    import { startTransition, useOptimistic, useState, useRef } from 'react';
    import { deliverMessage } from './actions.js';

    function Thread({ messages, sendMessage }) {
        const formRef = useRef(null);
        async function formAction(formData) {
            addOptimisticMessage(formData.get('message'));
            formRef.current.reset();
            await sendMessage(formData);
        }
        const [optimisticMessages, addOptimisticMessage] = useOptimistic(
            messages,
            (state, newMessage) => [
                ...state,
                {
                    text: newMessage,
                    sending: true,
                },
            ]
        );

        return (
            <>
                {optimisticMessages.map((message, index) => (
                    <div key={index}>
                        {message.text}
                        {!!message.sending && (
                            <small> (Sending...)</small>
                        )}
                    </div>
                ))}
                <form action={formAction} ref={formRef}>
                    <input
                        type="text"
                        name="message"
                        placeholder="Hello!"
                    />
                    <button type="submit">Send</button>
                </form>
            </>
        );
    }

    export default function App() {
        const [messages, setMessages] = useState([
            { text: 'Hello there!', sending: false, key: 1 },
        ]);
        async function sendMessage(formData) {
            const sentMessage = await deliverMessage(
                formData.get('message')
            );
            startTransition(() => {
                setMessages((messages) => [
                    ...messages,
                    { text: sentMessage },
                ]);
            });
        }
        return (
            <Thread
                messages={messages}
                sendMessage={sendMessage}
            />
        );
    }
    ```

=== "actions.js"

    ```js
    export async function deliverMessage(message) {
        // Simulate a message delivery delay
        await new Promise((res) => setTimeout(res, 1000));
        return message;
    }
    ```

=== "CodeSandbox"

    <iframe src="https://codesandbox.io/embed/g9tj8k?view=Editor+%2B+Preview&module=%2Fsrc%2FApp.js" style="width:100%; height: 500px; border:0; border-radius: 4px; overflow:hidden;" title="blue-wave-g9tj8k" allow="accelerometer; ambient-light-sensor; camera; encrypted-media; geolocation; gyroscope; hid; microphone; midi; payment; usb; vr; xr-spatial-tracking" sandbox="allow-forms allow-modals allow-popups allow-presentation allow-same-origin allow-scripts"></iframe>

Подробнее о хуке `useOptimistic` читайте в [справочной документации](../../react/useOptimistic.md).

### Обработка ошибок отправки формы {#handling-form-submission-errors}

Чтобы обработать ошибки, которые бросает функция в пропе `action` у `<form>`, оберните форму в [границу ошибки](../../react/Component.md#catching-rendering-errors-with-an-error-boundary). Когда функция бросает ошибку, React показывает запасной интерфейс границы.

=== "App.js"

    ```js
    import { ErrorBoundary } from 'react-error-boundary';

    export default function Search() {
        function search() {
            throw new Error('search error');
        }
        return (
            <ErrorBoundary
                fallback={
                    <p>
                        There was an error while submitting the
                        form
                    </p>
                }
            >
                <form action={search}>
                    <input name="query" />
                    <button type="submit">Search</button>
                </form>
            </ErrorBoundary>
        );
    }
    ```

=== "CodeSandbox"

    <iframe src="https://codesandbox.io/embed/xyv5wq?view=Editor+%2B+Preview&module=%2Fsrc%2FApp.js" style="width:100%; height: 500px; border:0; border-radius: 4px; overflow:hidden;" title="async-wave-xyv5wq" allow="accelerometer; ambient-light-sensor; camera; encrypted-media; geolocation; gyroscope; hid; microphone; midi; payment; usb; vr; xr-spatial-tracking" sandbox="allow-forms allow-modals allow-popups allow-presentation allow-same-origin allow-scripts"></iframe>

#### Обработка ошибок отправки формы до загрузки JavaScript {#display-a-form-submission-error-without-javascript}

Чтобы показать сообщение об ошибке отправки формы до загрузки пакета JavaScript при прогрессивном улучшении, нужно:

1.  Чтобы `<form>` рендерил [клиентский компонент](../../rsc/use-client.md)
2.  Чтобы функция в пропе `action` у `<form>` была [серверной функцией](../../rsc/server-functions.md)
3.  Чтобы хук [`useActionState`](../../react/useActionState.md) показывал сообщение об ошибке

Определите серверную функцию в отдельном файле с директивой [`'use server'`](../../rsc/use-server.md). Она получает предыдущее состояние, а затем отправленный `FormData`:

```js
// actions.js
'use server';

import { signUpNewUser } from './api.js';

export async function signup(previousState, formData) {
    const email = formData.get('email');
    try {
        await signUpNewUser(email);
        return null;
    } catch (error) {
        return error.message;
    }
}
```

В клиентском компоненте передайте серверную функцию в `useActionState`. Передайте возвращённое действие в проп `action` формы и отрендерите возвращённое состояние:

```js
// Signup.js
'use client';

import { useActionState } from 'react';
import { signup } from './actions.js';

export default function Signup() {
    const [message, signupAction] = useActionState(signup, null);
    return (
        <form action={signupAction}>
            <label htmlFor="email">Email: </label>
            <input
                name="email"
                id="email"
                placeholder="react@example.com"
            />
            <button>Sign up</button>
            {message && <p>{message}</p>}
        </form>
    );
}
```

Если форму отправили до загрузки JavaScript, React включает возвращённое серверной функцией сообщение об ошибке в ответ, отрендеренный на сервере.

### Сохранение значений формы после действия {#preserve-form-values-after-an-action}

Когда функция в `action` или `formAction` завершается без ошибки, React сбрасывает [неконтролируемые поля](input.md#reading-the-input-values-when-submitting-a-form) формы. Иногда нужно сохранить отправленные значения после сохранения правок или когда действие возвращает [ошибку проверки](../../react/useActionState.md#displaying-validation-errors-and-preserving-form-values).

Чтобы сохранить эти значения, запишите их через [`useState`](../../react/useState.md) и передайте в [`defaultValue`](input.md#providing-an-initial-value-for-an-input) каждого поля. Обновите состояние, когда действие завершится. React применит новые значения по умолчанию до сброса формы, поэтому поля сохранят эти значения.

Попробуйте изменить заголовок и нажать **Save**. В этом примере [`useFormStatus`](../hooks/useFormStatus.md) показывает «Saving...» во время имитации запроса длительностью одну секунду. Затем `setTitle` обновляет сохранённый заголовок и оставляет его в поле.

```js
import { startTransition, useState } from 'react';
import SaveButton from './SaveButton.js';

export default function EditForm() {
    const [title, setTitle] = useState('My draft');

    async function saveAction(formData) {
        await new Promise((res) => setTimeout(res, 1000));
        startTransition(() => {
            setTitle(formData.get('title'));
        });
    }

    return (
        <form action={saveAction}>
            <input name="title" defaultValue={title} />
            <SaveButton />
            <p>Saved title: {title}</p>
        </form>
    );
}
```

```js
import { useFormStatus } from 'react-dom';

export default function SaveButton() {
    const { pending } = useFormStatus();
    return (
        <button type="submit" disabled={pending}>
            {pending ? 'Saving...' : 'Save'}
        </button>
    );
}
```

Вызов `setTitle` [после `await`](../../react/useTransition.md#react-doesnt-treat-my-state-update-after-await-as-a-transition) нужно обернуть ещё одним [`startTransition`](../../react/startTransition.md), чтобы пометить обновление как переход.

`saveAction` также может вызвать [серверную функцию](../../rsc/server-functions.md) и сохранить возвращённое значение:

```js
// actions.js
'use server';

import { saveTitle } from './api.js';

export async function submitTitle(formData) {
    const title = formData.get('title');
    await saveTitle(title);
    return title;
}
```

Добавьте [`'use client'`](../../rsc/use-client.md) в начало файла компонента, импортируйте `submitTitle` и замените `saveAction`. Остальная форма остаётся прежней:

```js
import { submitTitle } from './actions.js';

async function saveAction(formData) {
    const savedTitle = await submitTitle(formData);
    startTransition(() => {
        setTitle(savedTitle);
    });
}
```

#### Сохранение значений формы до загрузки JavaScript {#preserving-form-values-before-javascript-loads}

С [`useActionState`](../../react/useActionState.md) React может показать возвращённое значение [серверной функции](../../rsc/server-functions.md) до завершения гидратации. Форма может использовать эти значения как новые значения по умолчанию. В [клиентском компоненте](../../rsc/use-client.md) `useActionState` получает серверную функцию и возвращает действие для пропа `action` формы.

То же поведение для ошибок описано в разделе [Обработка ошибок отправки формы до загрузки JavaScript](#display-a-form-submission-error-without-javascript).

Серверная функция получает предыдущее состояние, а затем отправленный `FormData`. В этом примере `updateTitle` сохраняет заголовок и возвращает `{ title }`, которое становится новым состоянием. Передача `state.title` в `defaultValue` сохраняет заголовок после сброса:

```js
// actions.js
'use server';

import { saveTitle } from './api.js';

export async function updateTitle(previousState, formData) {
    const title = formData.get('title');
    await saveTitle(title);
    return { title };
}
```

```js
// EditForm.js
'use client';

import { useActionState } from 'react';
import { updateTitle } from './actions.js';

export default function EditForm() {
    const [state, updateTitleAction, isPending] = useActionState(
        updateTitle,
        {
            title: 'My draft',
        }
    );

    return (
        <form action={updateTitleAction}>
            <input name="title" defaultValue={state.title} />
            <button type="submit" disabled={isPending}>
                {isPending ? 'Saving...' : 'Save'}
            </button>
        </form>
    );
}
```

#### Другие способы управлять сбросом формы {#other-ways-to-control-form-resets}

Примеры выше сохраняют все отправленные значения, записывая их до сброса. Можно также выбрать, какие значения останутся, или когда произойдёт сброс:

-   **Сохранять значения только при ошибке проверки.** Возвращайте из каждой отправки состояние одной и той же формы. При ошибке проверки включите отправленный `FormData` и читайте каждое поле через `state.submitted?.get('title') ?? ''`. При успешной проверке установите этот `FormData` в `null`, чтобы сброс очистил поля. Этот паттерн показан в [`useActionState`](../../react/useActionState.md#displaying-validation-errors-and-preserving-form-values).
-   **Пропустить сброс через `onSubmit`.** Обработайте отправку в `onSubmit`, вызовите `e.preventDefault()` и запустите действие внутри [`startTransition`](../../react/useTransition.md). Поскольку `action` формы не выполняется, React не сбрасывает форму.
-   **Сбросить в конкретный момент.** Вызовите метод [`reset()`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLFormElement/reset) элемента формы, чтобы сразу сбросить неконтролируемые поля к значениям по умолчанию. Чтобы запланировать сброс как часть действия или перехода, вызовите [`requestFormReset`](../requestFormReset.md) из `react-dom`.
-   **Сбросить форму и состояние компонента вместе.** Измените [`key`](../../../learn/preserving-and-resetting-state.md#resetting-a-form-with-a-key) компонента, который рендерит форму. React создаст компонент и его DOM заново, что сбросит поля и локальное состояние.

### Обработка нескольких типов отправки {#handling-multiple-submission-types}

У формы может быть несколько кнопок отправки, каждая со своим действием. Кнопка без `formAction` запускает `action` формы; кнопка с `formAction` запускает своё действие. Например, форма ниже по умолчанию публикует статью, а кнопка **Save draft** сохраняет текущее содержимое без публикации. Она использует [`useActionState`](../../react/useActionState.md), чтобы сохранить черновик:

```js
import { useActionState } from 'react';

export default function ArticleForm() {
    // Preserve the saved draft after submission
    const [formState, dispatchFormState] = useActionState(
        (state, payload) => {
            const content = payload.data.get('content');
            switch (payload.type) {
                case 'save':
                    alert(
                        `Your draft of '${content}' was saved!`
                    );
                    return payload.data;
                case 'publish':
                    alert(`'${content}' was published!`);
                    return new FormData();
                default:
                    return state;
            }
        },
        new FormData()
    );

    function publish(formData) {
        dispatchFormState({
            type: 'publish',
            data: formData,
        });
    }

    function save(formData) {
        dispatchFormState({
            type: 'save',
            data: formData,
        });
    }

    return (
        <form action={publish}>
            <textarea
                name="content"
                rows={4}
                cols={40}
                defaultValue={formState?.get('content') || ''}
            />
            <br />
            <button type="submit" name="button" value="submit">
                Publish
            </button>
            <button formAction={save}>Save draft</button>
        </form>
    );
}
```

## Решение проблем {#troubleshooting}

### Поля формы очищаются после отправки {#my-form-fields-are-cleared-after-submission}

Когда функция в `action` или `formAction` завершается успешно, React сбрасывает неконтролируемые поля формы к значениям по умолчанию. Текстовые поля без `defaultValue` становятся пустыми. Возврат ошибки проверки вместо выброса ошибки тоже вызывает этот сброс.

Чтобы сохранить отправленное значение, запишите его в состояние и передайте в `defaultValue` поля. Примеры есть в разделе [Сохранение значений формы после действия](#preserve-form-values-after-an-action) и в разделе [сохранение значений при ошибке проверки](../../react/useActionState.md#displaying-validation-errors-and-preserving-form-values).

<small>:material-information-outline: Источник &mdash; [https://react.dev/reference/react-dom/components/form](https://react.dev/reference/react-dom/components/form)</small>

---
description: useFormStatus — хук, который даёт информацию о статусе последней отправки формы
---

# useFormStatus

<big>`useFormStatus` — хук, который даёт информацию о статусе последней отправки формы.</big>

```js
const { pending, data, method, action } = useFormStatus();
```

## Описание {#reference}

### `useFormStatus()` {#use-form-status}

Хук `useFormStatus` предоставляет информацию о статусе последней отправки формы.

```js
import { useFormStatus } from "react-dom";
import action from './actions';

function Submit() {
  const status = useFormStatus();
  return <button disabled={status.pending}>Submit</button>
}

export default App() {
  return (
    <form action={action}>
      <Submit />
    </form>
  );
}
```

Чтобы получить информацию о статусе, компонент `Submit` должен быть отображен внутри `<form>`. Хук возвращает информацию, например, свойство `pending`, которое говорит вам, активно ли отправляется форма.

В приведенном выше примере `Submit` использует эту информацию, чтобы отключить нажатие `<button>`, пока форма отправляется.

**Параметры**

`useFormStatus` не принимает никаких параметров.

**Возвращаемое значение**

Объект `status` со следующими свойствами:

-   `pending`: булево. `true`, пока родительская `<form>` отправляет действие или [выполняет переход из `onSubmit`](#display-a-pending-state-with-an-onsubmit-handler). Иначе `false`.

-   `data`: Объект, реализующий интерфейс [`FormData`](https://developer.mozilla.org/docs/Web/API/FormData), который содержит данные, отправляемые родительской `<form>`. Если нет активной отправки или нет родительской `<form>`, то это будет `null`.

-   `method`: Строковое значение либо `'get'`, либо `'post'`. Это означает, что родительская `<form>` отправляется с помощью `GET` или `POST` [HTTP-метода](https://developer.mozilla.org/docs/Web/HTTP/Methods). По умолчанию `<form>` использует метод `GET` и может быть указан свойством [`method`](https://developer.mozilla.org/docs/Web/HTML/Element/form#method).

-   `action`: Ссылка на функцию, переданную в свойство `action` на родительской `<form>`. Если родительская `<form>` отсутствует, свойство равно `null`. Если свойству `action` передано значение URI или свойство `action` не указано, `status.action` будет равно `null`.

**Ограничения**

-   Хук `useFormStatus` должен быть вызван из компонента, который отображается внутри `<form>`.
-   `useFormStatus` будет возвращать информацию о состоянии только для родительской `<form>`. Он не будет возвращать информацию о статусе для любой из `<form>`, отображаемой в том же компоненте или дочерних компонентах.

## Использование {#usage}

### Отображение состояния ожидания во время отправки формы {#display-a-pending-state-during-form-submission}

Чтобы отобразить состояние ожидания во время отправки формы, вы можете вызвать хук `useFormStatus` в компоненте, отображаемом в `<form>`, и прочитать возвращаемое свойство `pending`.

Здесь мы используем свойство `pending`, чтобы указать, что форма отправляется.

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

### Отображение состояния ожидания с обработчиком `onSubmit` {#display-a-pending-state-with-an-onsubmit-handler}

Если отправку формы нужно обработать в обработчике события `onSubmit`, а не передавать функцию в [проп `<form action>`](../components/form.md#handle-form-submission-with-an-action-prop), вызовите [`event.preventDefault()`](https://developer.mozilla.org/en-US/docs/Web/API/Event/preventDefault) и [запустите переход](../../react/startTransition.md) в том же обработчике. Тогда компонент внутри формы сможет прочитать состояние ожидания через `useFormStatus`, пока действие выполняется.

```js
import { startTransition } from 'react';
import { useFormStatus } from 'react-dom';
import { submitForm } from './submitForm.js';

function SubmitButton() {
    const { pending } = useFormStatus();
    return (
        <button type="submit" disabled={pending}>
            {pending ? 'Submitting...' : 'Submit'}
        </button>
    );
}

function Form({ submitAction }) {
    function handleSubmit(e) {
        e.preventDefault();
        const formData = new FormData(e.currentTarget);
        startTransition(async () => {
            await submitAction(formData);
        });
    }

    return (
        <form onSubmit={handleSubmit}>
            <input name="query" />
            <SubmitButton />
        </form>
    );
}

export default function App() {
    async function submitAction(formData) {
        await submitForm(formData);
    }

    return <Form submitAction={submitAction} />;
}
```

В отличие от функции в пропе `<form action>`, такая обработка отправки [не сбрасывает форму автоматически](../components/form.md#other-ways-to-control-form-resets).

!!!warning "`useFormStatus` не будет возвращать информацию о статусе для `<form>`, отображаемой в том же компоненте"

    Хук `useFormStatus` возвращает информацию о статусе только для родительской `<form>`, но не для всех `<form>`, отображаемых в том же компоненте, который вызывает хук, или в дочерних компонентах.

    ```js
    function Form() {
    	// 🚩 `pending` will never be true
    	// useFormStatus does not track the form rendered in this component
    	const { pending } = useFormStatus();
    	return <form action={submit}></form>;
    }
    ```

    Вместо этого вызовите `useFormStatus` из компонента, который находится внутри `<form>`.

    ```js
    function Submit() {
    	// ✅ `pending` will be derived from the form that wraps the Submit component
    	const { pending } = useFormStatus();
    	return <button disabled={pending}>...</button>;
    }

    function Form() {
    	// This is the <form> `useFormStatus` tracks
    	return (
    		<form action={submit}>
    			<Submit />
    		</form>
    	);
    }
    ```

### Считывание данных из формы {#read-form-data-being-submitted}

Вы можете использовать свойство `data` информации о состоянии, возвращаемой из `useFormStatus`, чтобы показать, какие данные отправляет пользователь.

Здесь у нас есть форма, в которой пользователь может запросить имя пользователя. Мы можем использовать `useFormStatus` для отображения временного сообщения о статусе, подтверждающего, какое имя пользователя было запрошено.

=== "UsernameForm.js"

    ```js
    import { useFormStatus } from 'react-dom';

    export default function UsernameForm() {
        const { pending, data } = useFormStatus();

        return (
            <div>
                <h3>Request a Username: </h3>
                <input
                    type="text"
                    name="username"
                    disabled={pending}
                />
                <button type="submit" disabled={pending}>
                    Submit
                </button>
                <br />
                <p>
                    {data
                        ? `Requesting ${data?.get('username')}...`
                        : ''}
                </p>
            </div>
        );
    }
    ```

=== "App.js"

    ```js
    import UsernameForm from './UsernameForm';
    import { submitForm } from './actions.js';
    import { useRef } from 'react';

    export default function App() {
        const ref = useRef(null);
        return (
            <form
                ref={ref}
                action={async (formData) => {
                    await submitForm(formData);
                    ref.current.reset();
                }}
            >
                <UsernameForm />
            </form>
        );
    }
    ```

## Решение проблем {#troubleshooting}

### `status.pending` никогда не бывает `true` {#pending-is-never-true}

`useFormStatus` будет возвращать информацию о статусе только для родительской `<form>`.

Если компонент, вызывающий `useFormStatus`, не вложен в `<form>`, `status.pending` всегда будет возвращать `false`. Убедитесь, что `useFormStatus` вызывается в компоненте, который является дочерним элементом `<form>`.

`useFormStatus` не будет отслеживать статус `<form>`, отображаемого в том же компоненте.

<small>:material-information-outline: Источник &mdash; [https://react.dev/reference/react-dom/hooks/useFormStatus](https://react.dev/reference/react-dom/hooks/useFormStatus)</small>

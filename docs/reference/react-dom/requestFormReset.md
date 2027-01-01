---
description: requestFormReset позволяет сбросить форму, которой управляет React, после завершения действия или перехода
---

# requestFormReset

<big>`requestFormReset` позволяет сбросить форму, которой управляет React, после завершения действия (Action) или перехода (Transition).</big>

```js
requestFormReset(form)
```

## Описание {#reference}

### `requestFormReset(form)` {#requestformreset}

Вызовите `requestFormReset`, чтобы запросить сброс формы после завершения текущего действия или перехода.

```js
import { startTransition } from 'react';
import { requestFormReset } from 'react-dom';

function handleSubmit(form) {
    startTransition(async () => {
        const formData = new FormData(form);
        requestFormReset(form);
        await save(formData);
    });
}
```

[Другие примеры ниже.](#usage)

#### Параметры {#parameters}

-   `form`: [HTML-элемент формы](https://developer.mozilla.org/en-US/docs/Web/API/HTMLFormElement), который отрендерил React.

#### Возвращаемое значение {#returns}

`requestFormReset` ничего не возвращает.

#### Ограничения {#caveats}

-   Передавайте элемент формы, который отрендерил React. Если передать не форму или форму, которой React не управляет, будет выброшена ошибка.
-   `requestFormReset` предназначен для действий и переходов. Если вызвать его вне действия или перехода, React предупредит в режиме разработки и выполнит синхронный сброс.
-   `requestFormReset` полезен, когда вы сами реализуете отправку формы (например, через `onSubmit` + `startTransition`) и всё равно хотите получить поведение сброса формы из React.
-   Этот API запрашивает сброс неконтролируемых полей формы. Для контролируемых полей сбрасывайте значения через состояние, например в `onReset`.

## Использование {#usage}

### Запрос сброса в собственном действии формы {#requesting-a-reset-in-a-custom-form-action}

React [автоматически сбрасывает неконтролируемые поля после успешной отправки `<form action={...}>`](components/form.md#handle-form-submission-with-an-action-prop). Если вы реализуете отправку вручную, то же поведение можно включить вызовом `requestFormReset`.

```js
import { startTransition } from 'react';
import { requestFormReset } from 'react-dom';

function SearchForm() {
    async function onSubmit(event) {
        event.preventDefault();

        const form = event.currentTarget;
        const formData = new FormData(form);

        startTransition(async () => {
            requestFormReset(form);
            await submitSearch(formData);
        });
    }

    return (
        <form onSubmit={onSubmit}>
            <input name="query" defaultValue="react" />
            <button type="submit">Search</button>
        </form>
    );
}
```

Если отправка использует встроенное поведение `<form action={...}>`, вызывать `requestFormReset` вручную не нужно.

<small>:material-information-outline: Источник &mdash; [https://react.dev/reference/react-dom/requestFormReset](https://react.dev/reference/react-dom/requestFormReset)</small>

---
description: В предыдущей главе вы узнали, как перехватывать ошибки и показывать пользователю запасной интерфейс. В этой главе вы добавите серверную проверку формы и улучшите доступность.
---

# Улучшение доступности

<big>В предыдущей главе вы узнали, как перехватывать ошибки, включая ошибки 404, и показывать пользователю запасной интерфейс. Осталась ещё одна часть: проверка формы. Посмотрим, как реализовать серверную проверку с Server Actions и как показывать ошибки формы с помощью хука React `useActionState`, не забывая о доступности.</big>

!!!tip "Вот темы, которые мы рассмотрим"

    -   Как использовать `eslint-plugin-jsx-a11y` в Next.js, чтобы соблюдать практики доступности.
    -   Как реализовать серверную проверку формы.
    -   Как использовать хук React `useActionState` для обработки ошибок формы и показа их пользователю.

## Что такое доступность?

Доступность означает проектирование и реализацию веб-приложений, которыми может пользоваться каждый, включая людей с инвалидностью. Это широкая тема: навигация с клавиатуры, семантический HTML, изображения, цвета, видео и многое другое.

В этом курсе мы не будем глубоко разбирать доступность, но обсудим возможности Next.js и несколько распространённых практик, которые делают приложения доступнее.

!!!note "Полезно знать"

    Если хотите узнать больше, рекомендуем курс [Learn Accessibility](https://web.dev/learn/accessibility) от web.dev.

## Плагин доступности ESLint в Next.js

Конфигурация ESLint в Next.js включает плагин `eslint-plugin-jsx-a11y`, который помогает рано находить проблемы доступности. Например, плагин предупреждает об изображениях без текста `alt`, о неверном использовании атрибутов `aria-*` и `role` и о других ошибках.

Сначала установите ESLint:

```bash
pnpm add -D eslint eslint-config-next
```

Затем создайте в корне проекта файл `eslint.config.mjs` со следующим содержимым:

```js title="/eslint.config.mjs"
import { defineConfig, globalIgnores } from 'eslint/config';
import nextVitals from 'eslint-config-next/core-web-vitals';

const eslintConfig = defineConfig([
    ...nextVitals,
    globalIgnores([
        '.next/**',
        'out/**',
        'build/**',
        'next-env.d.ts',
    ]),
]);

export default eslintConfig;
```

Эта конфигурация использует `eslint-config-next/core-web-vitals`, куда входит плагин `eslint-plugin-jsx-a11y`.

Теперь добавьте скрипт `lint` в `package.json`:

```json
"scripts": {
    "build": "next build",
    "dev": "next dev",
    "start": "next start",
    "lint": "eslint ."
}
```

Затем выполните в терминале `pnpm lint`:

```bash
pnpm lint
```

Если ошибок линтера нет, ESLint завершится без вывода. А что будет, если у изображения нет текста `alt`? Давайте проверим.

Откройте `/app/ui/invoices/table.tsx` и удалите проп `alt` у изображения. Чтобы быстро найти `<Image>`, можно воспользоваться поиском в редакторе:

```tsx
<Image
    src={invoice.image_url}
    className="rounded-full"
    width={28}
    height={28}
    alt={`${invoice.name}'s profile picture`} // Delete this line
/>
```

Снова выполните `pnpm lint`. Должно появиться предупреждение:

```bash
./app/ui/invoices/table.tsx
45:25  Warning: Image elements must have an alt prop,
either with meaningful text, or an empty string for decorative images. jsx-a11y/alt-text
```

Установка и настройка линтера не обязательны, но помогают находить проблемы доступности во время разработки.

## Улучшение доступности форм

Три вещи мы уже делаем, чтобы формы были доступнее:

-   **Семантический HTML.** Используем семантические элементы (`<input>`, `<option>` и другие), а не `<div>`. Вспомогательные технологии могут сфокусироваться на полях и дать пользователю нужный контекст, поэтому формой проще пользоваться.
-   **Подписи.** `<label>` и атрибут `htmlFor` дают каждому полю текстовую подпись. Это помогает вспомогательным технологиям и позволяет сфокусировать поле кликом по подписи.
-   **Обводка фокуса.** Поля оформлены так, что при фокусе видна обводка. Это важно для доступности: активный элемент на странице виден и пользователям клавиатуры, и пользователям скринридеров. Проверить можно клавишей `tab`.

Эти практики дают хорошую основу, но не закрывают проверку формы и ошибки.

## Проверка формы

Откройте http://localhost:3000/dashboard/invoices/create и отправьте пустую форму. Что происходит?

Вы получите ошибку: в Server Action уходят пустые значения. Это можно предотвратить проверкой на клиенте или на сервере.

### Проверка на клиенте

Есть несколько способов проверить форму на клиенте. Самый простой — опереться на встроенную проверку браузера и добавить атрибут `required` к элементам `<input>` и `<select>`. Например:

```tsx title="/app/ui/invoices/create-form.tsx"
<input
    id="amount"
    name="amount"
    type="number"
    placeholder="Enter USD amount"
    className="peer block w-full rounded-md border border-gray-200 py-2 pl-10 text-sm outline-2 placeholder:text-gray-500"
    required
/>
```

Отправьте форму снова. Браузер покажет предупреждение, если попытаться отправить пустые значения.

Этот подход обычно приемлем, потому что некоторые вспомогательные технологии поддерживают проверку браузера.

Альтернатива — серверная проверка. Её мы разберём в следующем разделе. Пока удалите атрибуты `required`, если вы их добавляли.

### Проверка на сервере

Проверяя формы на сервере, вы можете:

-   Убедиться, что данные в ожидаемом формате, прежде чем отправлять их в базу.
-   Снизить риск того, что злоумышленник обойдёт клиентскую проверку.
-   Иметь один источник правды о том, какие данные считаются допустимыми.

В компоненте `create-form.tsx` импортируйте хук `useActionState` из `react`. Поскольку `useActionState` — хук, форму нужно сделать клиентским компонентом директивой `"use client"`:

```tsx
'use client';

// ...
import { useActionState } from 'react';
```

Внутри компонента формы хук `useActionState`:

-   Принимает два аргумента: `(action, initialState)`.
-   Возвращает два значения: `[state, formAction]` — состояние формы и функцию, которую вызывают при отправке.

Передайте действие `createInvoice` в `useActionState`, а в атрибуте `<form action={}>` вызовите `formAction`.

```tsx
// ...
import { useActionState } from 'react';

export default function Form({
    customers,
}: {
    customers: CustomerField[];
}) {
    const [state, formAction] = useActionState(
        createInvoice,
        initialState
    );

    return <form action={formAction}>...</form>;
}
```

`initialState` может быть любым значением, которое вы определите. В этом случае создайте объект с двумя пустыми ключами, `message` и `errors`, и импортируйте тип `State` из файла `actions.ts`. Типа `State` пока нет, мы создадим его дальше:

```tsx
// ...
import { createInvoice, State } from '@/app/lib/actions';
import { useActionState } from 'react';

export default function Form({
    customers,
}: {
    customers: CustomerField[];
}) {
    const initialState: State = { message: null, errors: {} };
    const [state, formAction] = useActionState(
        createInvoice,
        initialState
    );

    return <form action={formAction}>...</form>;
}
```

Сначала это может показаться запутанным, но станет понятнее после обновления серверного действия. Сделаем это сейчас.

В файле `actions.ts` можно проверять данные формы с помощью Zod. Обновите `FormSchema` так:

```ts
const FormSchema = z.object({
    id: z.string(),
    customerId: z.string({
        invalid_type_error: 'Please select a customer.',
    }),
    amount: z.coerce
        .number()
        .gt(0, {
            message: 'Please enter an amount greater than $0.',
        }),
    status: z.enum(['pending', 'paid'], {
        invalid_type_error: 'Please select an invoice status.',
    }),
    date: z.string(),
});
```

-   `customerId` — Zod и так выбросит ошибку, если поле клиента пустое, потому что ожидает тип `string`. Добавим понятное сообщение, если пользователь не выбрал клиента.
-   `amount` — поскольку тип суммы приводится из `string` к `number`, пустая строка станет нулём. Скажем Zod, что сумма всегда должна быть больше 0, с помощью `.gt()`.
-   `status` — Zod и так выбросит ошибку, если статус пустой, потому что ожидает `"pending"` или `"paid"`. Добавим понятное сообщение, если пользователь не выбрал статус.

Затем обновите действие `createInvoice`, чтобы оно принимало два параметра: `prevState` и `formData`:

```ts
export type State = {
    errors?: {
        customerId?: string[];
        amount?: string[];
        status?: string[];
    };
    message?: string | null;
};

export async function createInvoice(
    prevState: State,
    formData: FormData
) {
    // ...
}
```

-   `formData` — как и раньше.
-   `prevState` — состояние, переданное из хука `useActionState`. В этом примере действие его не использует, но параметр обязателен.

Затем замените функцию Zod `parse()` на `safeParse()`:

```ts
export async function createInvoice(
    prevState: State,
    formData: FormData
) {
    // Validate form fields using Zod
    const validatedFields = CreateInvoice.safeParse({
        customerId: formData.get('customerId'),
        amount: formData.get('amount'),
        status: formData.get('status'),
    });

    // ...
}
```

`safeParse()` вернёт объект с полем `success` или `error`. Так проверку можно обработать аккуратно, не помещая эту логику в блок `try/catch`.

Перед отправкой данных в базу проверьте, что поля формы прошли проверку:

```ts
export async function createInvoice(
    prevState: State,
    formData: FormData
) {
    // Validate form fields using Zod
    const validatedFields = CreateInvoice.safeParse({
        customerId: formData.get('customerId'),
        amount: formData.get('amount'),
        status: formData.get('status'),
    });

    // If form validation fails, return errors early. Otherwise, continue.
    if (!validatedFields.success) {
        return {
            errors: validatedFields.error.flatten().fieldErrors,
            message: 'Missing Fields. Failed to Create Invoice.',
        };
    }

    // ...
}
```

Если `validatedFields` неуспешен, функция завершается раньше и возвращает сообщения об ошибках из Zod.

!!!tip "Совет"

    Выведите `validatedFields` через `console.log` и отправьте пустую форму, чтобы увидеть форму объекта.

Наконец, поскольку проверка формы обрабатывается отдельно, вне блока `try/catch`, для ошибок базы можно вернуть отдельное сообщение. Итоговый код должен выглядеть так:

```ts
export async function createInvoice(
    prevState: State,
    formData: FormData
) {
    // Validate form using Zod
    const validatedFields = CreateInvoice.safeParse({
        customerId: formData.get('customerId'),
        amount: formData.get('amount'),
        status: formData.get('status'),
    });

    // If form validation fails, return errors early. Otherwise, continue.
    if (!validatedFields.success) {
        return {
            errors: validatedFields.error.flatten().fieldErrors,
            message: 'Missing Fields. Failed to Create Invoice.',
        };
    }

    // Prepare data for insertion into the database
    const { customerId, amount, status } = validatedFields.data;
    const amountInCents = amount * 100;
    const date = new Date().toISOString().split('T')[0];

    // Insert data into the database
    try {
        await sql`
      INSERT INTO invoices (customer_id, amount, status, date)
      VALUES (${customerId}, ${amountInCents}, ${status}, ${date})
    `;
    } catch (error) {
        // If a database error occurs, return a more specific error.
        return {
            message: 'Database Error: Failed to Create Invoice.',
        };
    }

    // Revalidate the cache for the invoices page and redirect the user.
    revalidatePath('/dashboard/invoices');
    redirect('/dashboard/invoices');
}
```

Теперь покажем ошибки в компоненте формы. В `create-form.tsx` к ошибкам можно обратиться через состояние формы `state`.

Добавьте тернарный оператор, который проверяет каждую конкретную ошибку. Например, после поля клиента можно добавить:

```tsx
<form action={formAction}>
    <div className="rounded-md bg-gray-50 p-4 md:p-6">
        {/* Customer Name */}
        <div className="mb-4">
            <label
                htmlFor="customer"
                className="mb-2 block text-sm font-medium"
            >
                Choose customer
            </label>
            <div className="relative">
                <select
                    id="customer"
                    name="customerId"
                    className="peer block w-full rounded-md border border-gray-200 py-2 pl-10 text-sm outline-2 placeholder:text-gray-500"
                    defaultValue=""
                    aria-describedby="customer-error"
                >
                    <option value="" disabled>
                        Select a customer
                    </option>
                    {customers.map((name) => (
                        <option key={name.id} value={name.id}>
                            {name.name}
                        </option>
                    ))}
                </select>
                <UserCircleIcon className="pointer-events-none absolute left-3 top-1/2 h-[18px] w-[18px] -translate-y-1/2 text-gray-500" />
            </div>
            <div
                id="customer-error"
                aria-live="polite"
                aria-atomic="true"
            >
                {state.errors?.customerId &&
                    state.errors.customerId.map(
                        (error: string) => (
                            <p
                                className="mt-2 text-sm text-red-500"
                                key={error}
                            >
                                {error}
                            </p>
                        )
                    )}
            </div>
        </div>
        // ...
    </div>
</form>
```

!!!tip "Совет"

    Можно вывести `state` через `console.log` внутри компонента и проверить, что всё связано правильно. Смотрите консоль в инструментах разработчика: форма теперь клиентский компонент.

В коде выше также добавлены aria-атрибуты:

-   `aria-describedby="customer-error"` связывает элемент `select` с контейнером сообщения об ошибке. Он указывает, что контейнер с `id="customer-error"` описывает `select`. Скринридер прочитает это описание, когда пользователь взаимодействует со списком, и сообщит об ошибках.
-   `id="customer-error"` однозначно идентифицирует HTML-элемент с сообщением об ошибке для `select`. Это нужно, чтобы `aria-describedby` мог установить связь.
-   `aria-live="polite"` говорит скринридеру вежливо сообщить пользователю, когда ошибка внутри `div` обновится. Когда содержимое меняется, например когда пользователь исправляет ошибку, скринридер объявит изменение, но только когда пользователь свободен, чтобы не прерывать его.

## Практика: добавление aria-меток

По примеру выше добавьте ошибки к остальным полям формы. Также покажите сообщение внизу формы, если какие-то поля не заполнены.

Когда будете готовы, выполните `pnpm lint` и проверьте, что aria-метки используются правильно.

Если хотите усложнить задачу, примените знания из этой главы и добавьте проверку формы в компонент `edit-form.tsx`.

Нужно будет:

-   Добавить `useActionState` в компонент `edit-form.tsx`.
-   Изменить действие `updateInvoice`, чтобы оно обрабатывало ошибки проверки Zod.
-   Показать ошибки в компоненте и добавить aria-метки для доступности.

Когда будете готовы, раскройте решение ниже.

??? note "Решение"

    ```tsx title="/app/ui/invoices/edit-form.tsx"
    'use client';

    import { CustomerField, InvoiceForm } from '@/app/lib/definitions';
    import {
        CheckIcon,
        ClockIcon,
        CurrencyDollarIcon,
        UserCircleIcon,
    } from '@heroicons/react/24/outline';
    import Link from 'next/link';
    import { Button } from '@/app/ui/button';
    import { updateInvoice, State } from '@/app/lib/actions';
    import { useActionState } from 'react';

    export default function EditInvoiceForm({
        invoice,
        customers,
    }: {
        invoice: InvoiceForm;
        customers: CustomerField[];
    }) {
        const initialState: State = { message: null, errors: {} };
        const updateInvoiceWithId = updateInvoice.bind(null, invoice.id);
        const [state, formAction] = useActionState(
            updateInvoiceWithId,
            initialState
        );

        return (
            <form action={formAction}>
                <div className="rounded-md bg-gray-50 p-4 md:p-6">
                    {/* Customer Name */}
                    <div className="mb-4">
                        <label
                            htmlFor="customer"
                            className="mb-2 block text-sm font-medium"
                        >
                            Choose customer
                        </label>
                        <div className="relative">
                            <select
                                id="customer"
                                name="customerId"
                                className="peer block w-full cursor-pointer rounded-md border border-gray-200 py-2 pl-10 text-sm outline-2 placeholder:text-gray-500"
                                defaultValue={invoice.customer_id}
                                aria-describedby="customer-error"
                            >
                                <option value="" disabled>
                                    Select a customer
                                </option>
                                {customers.map((customer) => (
                                    <option
                                        key={customer.id}
                                        value={customer.id}
                                    >
                                        {customer.name}
                                    </option>
                                ))}
                            </select>
                            <UserCircleIcon className="pointer-events-none absolute left-3 top-1/2 h-[18px] w-[18px] -translate-y-1/2 text-gray-500" />
                        </div>
                        <div
                            id="customer-error"
                            aria-live="polite"
                            aria-atomic="true"
                        >
                            {state.errors?.customerId &&
                                state.errors.customerId.map(
                                    (error: string) => (
                                        <p
                                            className="mt-2 text-sm text-red-500"
                                            key={error}
                                        >
                                            {error}
                                        </p>
                                    )
                                )}
                        </div>
                    </div>

                    {/* Invoice Amount */}
                    <div className="mb-4">
                        <label
                            htmlFor="amount"
                            className="mb-2 block text-sm font-medium"
                        >
                            Choose an amount
                        </label>
                        <div className="relative mt-2 rounded-md">
                            <div className="relative">
                                <input
                                    id="amount"
                                    name="amount"
                                    type="number"
                                    step="0.01"
                                    defaultValue={invoice.amount}
                                    placeholder="Enter USD amount"
                                    className="peer block w-full rounded-md border border-gray-200 py-2 pl-10 text-sm outline-2 placeholder:text-gray-500"
                                    aria-describedby="amount-error"
                                />
                                <CurrencyDollarIcon className="pointer-events-none absolute left-3 top-1/2 h-[18px] w-[18px] -translate-y-1/2 text-gray-500 peer-focus:text-gray-900" />
                            </div>
                            <div
                                id="amount-error"
                                aria-live="polite"
                                aria-atomic="true"
                            >
                                {state.errors?.amount &&
                                    state.errors.amount.map(
                                        (error: string) => (
                                            <p
                                                className="mt-2 text-sm text-red-500"
                                                key={error}
                                            >
                                                {error}
                                            </p>
                                        )
                                    )}
                            </div>
                        </div>
                    </div>

                    {/* Invoice Status */}
                    <fieldset>
                        <legend className="mb-2 block text-sm font-medium">
                            Set the invoice status
                        </legend>
                        <div className="rounded-md border border-gray-200 bg-white px-[14px] py-3">
                            <div className="flex gap-4">
                                <div className="flex items-center">
                                    <input
                                        id="pending"
                                        name="status"
                                        type="radio"
                                        value="pending"
                                        defaultChecked={
                                            invoice.status === 'pending'
                                        }
                                        className="h-4 w-4 cursor-pointer border-gray-300 bg-gray-100 text-gray-600 focus:ring-2"
                                        aria-describedby="status-error"
                                    />
                                    <label
                                        htmlFor="pending"
                                        className="ml-2 flex cursor-pointer items-center gap-1.5 rounded-full bg-gray-100 px-3 py-1.5 text-xs font-medium text-gray-600"
                                    >
                                        Pending{' '}
                                        <ClockIcon className="h-4 w-4" />
                                    </label>
                                </div>
                                <div className="flex items-center">
                                    <input
                                        id="paid"
                                        name="status"
                                        type="radio"
                                        value="paid"
                                        defaultChecked={
                                            invoice.status === 'paid'
                                        }
                                        className="h-4 w-4 cursor-pointer border-gray-300 bg-gray-100 text-gray-600 focus:ring-2"
                                        aria-describedby="status-error"
                                    />
                                    <label
                                        htmlFor="paid"
                                        className="ml-2 flex cursor-pointer items-center gap-1.5 rounded-full bg-green-500 px-3 py-1.5 text-xs font-medium text-white"
                                    >
                                        Paid{' '}
                                        <CheckIcon className="h-4 w-4" />
                                    </label>
                                </div>
                            </div>
                            <div
                                id="status-error"
                                aria-live="polite"
                                aria-atomic="true"
                            >
                                {state.errors?.status &&
                                    state.errors.status.map(
                                        (error: string) => (
                                            <p
                                                className="mt-2 text-sm text-red-500"
                                                key={error}
                                            >
                                                {error}
                                            </p>
                                        )
                                    )}
                            </div>
                        </div>
                    </fieldset>
                    <div aria-live="polite" aria-atomic="true">
                        {state.message ? (
                            <p className="mt-2 text-sm text-red-500">
                                {state.message}
                            </p>
                        ) : null}
                    </div>
                </div>
                <div className="mt-6 flex justify-end gap-4">
                    <Link
                        href="/dashboard/invoices"
                        className="flex h-10 items-center rounded-lg bg-gray-100 px-4 text-sm font-medium text-gray-600 transition-colors hover:bg-gray-200"
                    >
                        Cancel
                    </Link>
                    <Button type="submit">Edit Invoice</Button>
                </div>
            </form>
        );
    }
    ```

    ```ts title="/app/lib/actions.ts"
    export async function updateInvoice(
        id: string,
        prevState: State,
        formData: FormData
    ) {
        const validatedFields = UpdateInvoice.safeParse({
            customerId: formData.get('customerId'),
            amount: formData.get('amount'),
            status: formData.get('status'),
        });

        if (!validatedFields.success) {
            return {
                errors: validatedFields.error.flatten().fieldErrors,
                message: 'Missing Fields. Failed to Update Invoice.',
            };
        }

        const { customerId, amount, status } = validatedFields.data;
        const amountInCents = amount * 100;

        try {
            await sql`
          UPDATE invoices
          SET customer_id = ${customerId}, amount = ${amountInCents}, status = ${status}
          WHERE id = ${id}
        `;
        } catch (error) {
            return {
                message: 'Database Error: Failed to Update Invoice.',
            };
        }

        revalidatePath('/dashboard/invoices');
        redirect('/dashboard/invoices');
    }
    ```

## Вы завершили главу 13

Вы научились улучшать доступность форм с помощью проверки на сервере и состояния формы React.

Дальше: [добавление аутентификации](adding-authentication.md).

<small>:material-information-outline: Источник &mdash; <https://nextjs.org/learn/dashboard-app/improving-accessibility></small>

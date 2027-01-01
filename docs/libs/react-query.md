# React Query / TanStack Query

**TanStack Query** (ранее известная как **React Query**) — библиотека для получения, кэширования, синхронизации и обновления серверного состояния в веб-приложениях. В экосистеме React она по-прежнему часто называется React Query: пакет `@tanstack/react-query`, хуки `useQuery` и `useMutation`, клиент `QueryClient`.

Библиотека берёт на себя задачи, которые обычно приходится решать вручную: кэширование ответов, дедупликацию одинаковых запросов, фоновое обновление устаревших данных, повторные попытки при ошибках и сборку мусора неиспользуемого кэша.

Официальная документация: [TanStack Query — Overview](https://tanstack.com/query/latest/docs/framework/react/overview).

## Что такое серверное состояние

Большинство фреймворков не предлагают единого способа получать и обновлять данные. Разработчики либо опираются на метафреймворки с жёсткими правилами загрузки, либо собирают собственный слой из локального состояния компонента, эффектов и универсальных хранилищ.

Универсальные библиотеки управления состоянием хорошо работают с **клиентским** состоянием: открыта ли модалка, какой пункт меню выбран, какое значение в поле ввода. Серверное состояние устроено иначе:

- Данные хранятся удалённо, в месте, которым вы можете не владеть и которое не контролируете
- Для чтения и записи нужны асинхронные API
- Данные общие: их могут изменить другие пользователи или процессы без вашего ведома
- Локальная копия легко становится устаревшей, если её не обновлять

После того как природа серверного состояния становится понятной, появляются следующие задачи:

- Кэширование
- Объединение нескольких запросов одних и тех же данных в один сетевой вызов
- Фоновое обновление устаревших данных
- Определение момента, когда данные уже можно считать устаревшими
- Быстрое отражение изменений в интерфейсе
- Пагинация и ленивая загрузка
- Управление памятью и сборка мусора серверного состояния
- Стабилизация ссылок на результаты запросов через структурное разделение (structural sharing)

TanStack Query решает эти задачи «из коробки», с нулевой обязательной конфигурацией, и позволяет уточнять поведение по мере роста приложения.

На практике библиотека обычно:

- Заменяет десятки строк ручной загрузки, индикаторов и обработки ошибок несколькими хуками
- Упрощает добавление новых источников серверных данных
- Делает интерфейс отзывчивее за счёт кэша и фоновых обновлений
- Снижает лишний трафик за счёт дедупликации и разумного повторного использования кэша

## Установка

Установите пакет через npm (или другой менеджер пакетов):

```bash
npm i @tanstack/react-query
```

```bash
yarn add @tanstack/react-query
```

```bash
pnpm add @tanstack/react-query
```

```bash
bun add @tanstack/react-query
```

TanStack Query совместима с **React 18+** и работает с React DOM и React Native.

Рекомендуется также поставить ESLint-плагин, который помогает ловить ошибки в ключах запросов и зависимостях:

```bash
npm i -D @tanstack/eslint-plugin-query
```

Инструменты разработчика ставятся отдельным пакетом:

```bash
npm i @tanstack/react-query-devtools
```

### Требования к браузерам

Библиотека рассчитана на современные браузеры:

- Chrome >= 91
- Firefox >= 90
- Edge >= 91
- Safari >= 15
- iOS >= 15
- Opera >= 77

Для более старых окружений может понадобиться транспиляция пакета из `node_modules` и полифиллы.

### CDN

Если сборщик не используется, библиотеку можно подключить через ESM-совместимый CDN, например ESM.sh:

```html
<script type="module">
  import { QueryClient } from 'https://esm.sh/@tanstack/react-query';
  import ReactDOM from 'https://esm.sh/react-dom@18.2.0';
  import React from 'https://esm.sh/react@18.2.0';
</script>
```

## Быстрый старт

Минимальная настройка состоит из трёх шагов:

1. Создать экземпляр `QueryClient`
2. Обернуть приложение в `QueryClientProvider`
3. Подписаться на данные через `useQuery` с объектом `{ queryKey, queryFn }`

```js
import {
  QueryClient,
  QueryClientProvider,
  useQuery,
} from '@tanstack/react-query';

const queryClient = new QueryClient();

export default function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <Example />
    </QueryClientProvider>
  );
}

function Example() {
  const { isPending, error, data } = useQuery({
    queryKey: ['repoData'],
    queryFn: async () => {
      const response = await fetch(
        'https://api.github.com/repos/TanStack/query'
      );
      if (!response.ok) {
        throw new Error('Не удалось загрузить данные репозитория');
      }
      return response.json();
    },
  });

  if (isPending) return <p>Загрузка...</p>;

  if (error) return <p>Ошибка: {error.message}</p>;

  return (
    <div>
      <h1>{data.name}</h1>
      <p>{data.description}</p>
      <strong>👀 {data.subscribers_count}</strong>{' '}
      <strong>✨ {data.stargazers_count}</strong>{' '}
      <strong>🍴 {data.forks_count}</strong>
    </div>
  );
}
```

В этом примере:

- `queryKey: ['repoData']` — уникальный ключ, по которому библиотека кэширует и разделяет результат
- `queryFn` возвращает промис с данными или выбрасывает ошибку
- `isPending` означает, что данных ещё нет
- После успешного ответа `data` содержит результат запроса

Клиент обычно создают один раз на приложение и передают в провайдер через проп `client`. Компоненты внутри дерева получают доступ к тому же клиенту через `useQueryClient`.

## Важные настройки по умолчанию

TanStack Query поставляется с агрессивными, но разумными настройками. Их полезно знать заранее:

- Запросы, созданные через `useQuery` или `useInfiniteQuery`, по умолчанию считают кэшированные данные **устаревшими** (`staleTime` равен `0`)
- Устаревшие запросы автоматически повторно выполняются в фоне, когда:
  - монтируется новый экземпляр запроса
  - окно браузера снова получает фокус
  - восстанавливается сетевое соединение
- Результаты без активных наблюдателей помечаются как **неактивные** и остаются в кэше
- Неактивные запросы по умолчанию удаляются сборщиком мусора через **5 минут** (`gcTime`)
- Неудачные запросы по умолчанию повторяются **3 раза** с экспоненциально растущей задержкой, и только потом ошибка попадает в интерфейс
- Результаты структурно разделяются: если данные не изменились, ссылка на `data` остаётся прежней, что помогает стабилизировать значения в `useMemo` и `useCallback`

Чтобы данные реже перезапрашивались, увеличьте `staleTime`. Чтобы неиспользуемый кэш жил дольше или короче, измените `gcTime`.

## Запросы

**Запрос** — декларативная зависимость от асинхронного источника данных, привязанная к уникальному ключу. Запрос подходит для любого метода, который возвращает промис, включая `GET` и даже `POST`, если вы только читаете данные. Если метод **изменяет** данные на сервере, используйте мутации.

Чтобы подписаться на запрос в компоненте или пользовательском хуке, вызовите `useQuery` как минимум с:

- Уникальным ключом запроса (`queryKey`)
- Функцией (`queryFn`), которая возвращает промис и:
  - разрешается данными, или
  - выбрасывает ошибку

```js
import { useQuery } from '@tanstack/react-query';

function App() {
  const info = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodoList,
  });
}
```

Ключ используется внутри библиотеки для повторных запросов, кэширования и разделения данных между компонентами.

### Состояния запроса

Объект, который возвращает `useQuery`, содержит всё необходимое для рендеринга:

```js
const result = useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodoList,
});
```

В каждый момент времени запрос находится в одном из основных состояний:

- `isPending` или `status === 'pending'` — данных ещё нет
- `isError` или `status === 'error'` — запрос завершился ошибкой
- `isSuccess` или `status === 'success'` — запрос успешен, данные доступны

Дополнительно доступны:

- `error` — ошибка, если запрос в состоянии `isError`
- `data` — данные, если запрос в состоянии `isSuccess`
- `isFetching` — `true`, пока выполняется любой запрос, включая фоновое обновление
- `isLoading` — производный флаг: `isPending && isFetching`. Он равен `true`, только когда данных ещё нет **и** запрос сейчас выполняется

Для большинства запросов достаточно проверить `isPending`, затем `isError`, а затем считать, что данные уже есть:

```js
function Todos() {
  const { isPending, isError, data, error } = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodoList,
  });

  if (isPending) {
    return <span>Загрузка...</span>;
  }

  if (isError) {
    return <span>Ошибка: {error.message}</span>;
  }

  return (
    <ul>
      {data.map((todo) => (
        <li key={todo.id}>{todo.title}</li>
      ))}
    </ul>
  );
}
```

То же самое можно выразить через `status`:

```js
function Todos() {
  const { status, data, error } = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodoList,
  });

  if (status === 'pending') {
    return <span>Загрузка...</span>;
  }

  if (status === 'error') {
    return <span>Ошибка: {error.message}</span>;
  }

  return (
    <ul>
      {data.map((todo) => (
        <li key={todo.id}>{todo.title}</li>
      ))}
    </ul>
  );
}
```

Флаг `isLoading` удобен для отключённых и «ленивых» запросов: у такого запроса `isPending` может быть `true`, пока `queryFn` ещё не запускалась, а спиннер нужен только во время первой реальной загрузки.

### `status` и `fetchStatus`

Кроме `status`, у запроса есть `fetchStatus`:

- `fetchStatus === 'fetching'` — функция запроса сейчас выполняется
- `fetchStatus === 'paused'` — запрос хотел выполниться, но поставлен на паузу (например, нет сети)
- `fetchStatus === 'idle'` — запрос сейчас ничего не делает

Эти два поля независимы. Фоновое обновление и логика stale-while-revalidate допускают разные комбинации:

- Успешный запрос обычно имеет `fetchStatus: 'idle'`, но может быть в `fetching` во время фонового обновления
- Запрос без данных обычно находится в `pending` и `fetching`, но может быть в `paused`, если нет сети
- Запрос может быть в `pending` и при этом **не** выполняться — например, если он отключён через `enabled: false`

Практическое правило:

- `status` отвечает на вопрос: **есть ли данные?**
- `fetchStatus` отвечает на вопрос: **выполняется ли `queryFn`?**

### Ключи запроса

TanStack Query кэширует данные по **ключам запроса**. На верхнем уровне ключ всегда должен быть **массивом**. Он может быть простым массивом из одной строки или массивом из строк и вложенных объектов. Ключ должен сериализоваться через `JSON.stringify` и однозначно описывать данные.

#### Простые ключи

Простейший ключ — массив с константами. Такой формат подходит для:

- Общих списков и индексных ресурсов
- Неиерархических ресурсов

```js
// Список задач
useQuery({ queryKey: ['todos'], queryFn: fetchTodos });

// Любой другой самостоятельный ресурс
useQuery({
  queryKey: ['something', 'special'],
  queryFn: fetchSomethingSpecial,
});
```

#### Ключи с переменными

Когда для описания данных нужно больше информации, в массив добавляют идентификаторы и параметры. Такой формат подходит для:

- Иерархических или вложенных ресурсов — обычно передают `id`, индекс или другой примитив
- Запросов с дополнительными параметрами — обычно передают объект настроек

```js
// Конкретная задача
useQuery({ queryKey: ['todo', 5], queryFn: () => fetchTodo(5) });

// Та же задача в режиме превью
useQuery({
  queryKey: ['todo', 5, { preview: true }],
  queryFn: () => fetchTodo(5, { preview: true }),
});

// Список выполненных задач
useQuery({
  queryKey: ['todos', { type: 'done' }],
  queryFn: () => fetchTodos({ type: 'done' }),
});
```

#### Ключи хешируются детерминированно

Порядок ключей **внутри объекта** не имеет значения:

```js
// Эти запросы считаются одинаковыми
useQuery({ queryKey: ['todos', { status, page }], queryFn: fetchTodos });
useQuery({ queryKey: ['todos', { page, status }], queryFn: fetchTodos });
useQuery({
  queryKey: ['todos', { page, status, other: undefined }],
  queryFn: fetchTodos,
});
```

Порядок элементов **в массиве** имеет значение:

```js
// Эти запросы считаются разными
useQuery({ queryKey: ['todos', status, page], queryFn: fetchTodos });
useQuery({ queryKey: ['todos', page, status], queryFn: fetchTodos });
useQuery({
  queryKey: ['todos', undefined, page, status],
  queryFn: fetchTodos,
});
```

#### Переменные функции запроса входят в ключ

Если функция запроса использует переменную, эта переменная должна быть частью ключа. Тогда каждый набор параметров кэшируется отдельно, а изменение переменной приводит к новому запросу (с учётом `staleTime`):

```js
function Todos({ todoId }) {
  const result = useQuery({
    queryKey: ['todos', todoId],
    queryFn: () => fetchTodoById(todoId),
  });
}
```

Ключи запроса фактически играют роль зависимостей для `queryFn`.

### Функции запроса

Функцией запроса может быть любая функция, которая возвращает промис. Промис должен либо разрешиться данными, либо выбросить ошибку.

Успешный результат может быть любым значением, кроме `undefined`. Запрос, который разрешился в `undefined`, считается неудачным. Если нужно сохранить «пустоту» как успешный результат, верните `null`.

Допустимые варианты:

```js
useQuery({ queryKey: ['todos'], queryFn: fetchAllTodos });

useQuery({
  queryKey: ['todos', todoId],
  queryFn: () => fetchTodoById(todoId),
});

useQuery({
  queryKey: ['todos', todoId],
  queryFn: async () => {
    const data = await fetchTodoById(todoId);
    return data;
  },
});

useQuery({
  queryKey: ['todos', todoId],
  queryFn: ({ queryKey }) => fetchTodoById(queryKey[1]),
});
```

#### Ошибки

Чтобы TanStack Query считала запрос неудачным, функция должна выбросить исключение или вернуть отклонённый промис:

```js
const { error } = useQuery({
  queryKey: ['todos', todoId],
  queryFn: async () => {
    if (somethingGoesWrong) {
      throw new Error('Что-то пошло не так');
    }
    if (somethingElseGoesWrong) {
      return Promise.reject(new Error('Что-то пошло не так'));
    }

    return data;
  },
});
```

Клиенты вроде `axios` обычно сами выбрасывают ошибку при неуспешном HTTP-ответе. `fetch` этого не делает, поэтому ошибку нужно выбросить вручную:

```js
useQuery({
  queryKey: ['todos', todoId],
  queryFn: async () => {
    const response = await fetch('/todos/' + todoId);
    if (!response.ok) {
      throw new Error('Сетевой ответ был неуспешным');
    }
    return response.json();
  },
});
```

#### Контекст функции запроса

Ключ передаётся в `queryFn` как часть контекста. Это позволяет вынести функцию запроса из компонента:

```js
function Todos({ status, page }) {
  const result = useQuery({
    queryKey: ['todos', { status, page }],
    queryFn: fetchTodoList,
  });
}

function fetchTodoList({ queryKey }) {
  const [_key, { status, page }] = queryKey;
  return fetch(`/todos?status=${status}&page=${page}`).then((res) => {
    if (!res.ok) throw new Error('Не удалось загрузить задачи');
    return res.json();
  });
}
```

В контекст функции запроса входят:

- `queryKey` — ключ запроса
- `client` — экземпляр `QueryClient`
- `signal` — `AbortSignal` для отмены запроса
- `meta` — необязательные дополнительные сведения о запросе

### Зависимые запросы

Зависимые (последовательные) запросы ждут завершения предыдущих. Для этого используется опция `enabled`:

```js
const { data: user } = useQuery({
  queryKey: ['user', email],
  queryFn: getUserByEmail,
});

const userId = user?.id;

const {
  status,
  fetchStatus,
  data: projects,
} = useQuery({
  queryKey: ['projects', userId],
  queryFn: getProjectsByUser,
  // Запрос не выполнится, пока не появится userId
  enabled: !!userId,
});
```

Пока пользователь ещё не загружен, запрос проектов находится в состоянии:

```js
status: 'pending'
isPending: true
fetchStatus: 'idle'
```

Как только `userId` появляется, запрос включается:

```js
status: 'pending'
isPending: true
fetchStatus: 'fetching'
```

После успешной загрузки:

```js
status: 'success'
isPending: false
fetchStatus: 'idle'
```

`useQueries` тоже может зависеть от предыдущего запроса:

```js
const { data: userIds } = useQuery({
  queryKey: ['users'],
  queryFn: getUsersData,
  select: (users) => users.map((user) => user.id),
});

const usersMessages = useQueries({
  queries: userIds
    ? userIds.map((id) => {
        return {
          queryKey: ['messages', id],
          queryFn: () => getMessagesByUsers(id),
        };
      })
    : [],
});
```

`useQueries` возвращает массив результатов запросов.

Зависимые запросы образуют водопад запросов и ухудшают производительность. Если оба запроса занимают одинаковое время, последовательное выполнение занимает вдвое больше времени, чем параллельное. Когда возможно, лучше изменить API так, чтобы данные можно было получить параллельно. В примере выше вместо цепочки `getUserByEmail` → `getProjectsByUser` помог бы отдельный метод `getProjectsByUserEmail`.

### Параллельные запросы

Параллельные запросы выполняются одновременно, чтобы максимально использовать параллелизм сети.

#### Ручные параллельные запросы

Если число параллельных запросов не меняется, достаточно вызвать несколько хуков `useQuery` или `useInfiniteQuery` рядом:

```js
function App() {
  const usersQuery = useQuery({
    queryKey: ['users'],
    queryFn: fetchUsers,
  });
  const teamsQuery = useQuery({
    queryKey: ['teams'],
    queryFn: fetchTeams,
  });
  const projectsQuery = useQuery({
    queryKey: ['projects'],
    queryFn: fetchProjects,
  });
}
```

В режиме Suspense этот приём не работает: первый `useSuspenseQuery` приостановит компонент до того, как выполнятся остальные хуки. В таком случае используйте `useSuspenseQueries` или разнесите запросы по отдельным компонентам.

#### Динамические параллельные запросы через `useQueries`

Если число запросов меняется от рендера к рендеру, обычные хуки нарушат правила хуков. Для этого есть `useQueries`: он принимает объект с массивом `queries` и возвращает массив результатов.

```js
function App({ users }) {
  const userQueries = useQueries({
    queries: users.map((user) => {
      return {
        queryKey: ['user', user.id],
        queryFn: () => fetchUserById(user.id),
      };
    }),
  });
}
```

### `staleTime` и `gcTime`

Два таймера отвечают за разное поведение кэша.

**`staleTime`** — сколько миллисекунд данные считаются свежими. Пока данные свежие, TanStack Query отдаёт их из кэша и не запускает автоматические повторные запросы из-за монтирования, фокуса окна или восстановления сети.

- По умолчанию `staleTime` равен `0`: данные сразу считаются устаревшими
- `staleTime: 2 * 60 * 1000` — данные читаются из кэша без повторных запросов в течение двух минут, пока запрос не инвалидируют вручную
- `staleTime: Infinity` — автоматические повторные запросы из-за устаревания не выполняются, но ручная инвалидация по-прежнему работает
- `staleTime: 'static'` — запрос не устаревает даже после `invalidateQueries`

**`gcTime`** — сколько миллисекунд неактивный запрос хранится в памяти после того, как у него не осталось наблюдателей. По умолчанию это 5 минут. Пока запрос используется хотя бы одним компонентом, `gcTime` не действует.

В более ранних версиях библиотеки опция `gcTime` называлась `cacheTime`. Название `cacheTime` вводило в заблуждение: оно звучало как «сколько времени данные хранятся в кэше», хотя таймер включается только после того, как запрос стал неиспользуемым. Актуальное имя — `gcTime` (garbage collection time).

```js
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60 * 1000, // 1 минута данные считаются свежими
      gcTime: 10 * 60 * 1000, // 10 минут неактивный кэш хранится в памяти
    },
  },
});
```

То же самое можно задать для отдельного запроса:

```js
useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
  staleTime: 5 * 60 * 1000,
  gcTime: 30 * 60 * 1000,
});
```

#### Жизненный цикл кэша

При значениях по умолчанию (`staleTime: 0`, `gcTime: 5 минут`) происходит следующее:

1. Монтируется первый `useQuery({ queryKey: ['todos'], queryFn: fetchTodos })`. Кэша ещё нет, поэтому показывается состояние ожидания и уходит сетевой запрос
2. После ответа данные сохраняются под ключом `['todos']` и сразу помечаются как устаревшие
3. Монтируется второй экземпляр того же запроса. Данные сразу берутся из кэша, и одновременно запускается фоновое обновление
4. Оба экземпляра размонтируются. Запрос становится неактивным, запускается таймер `gcTime`
5. Если до истечения `gcTime` снова смонтировать запрос, кэш отдаётся сразу, а свежие данные подгружаются в фоне
6. Если в течение 5 минут ни один экземпляр не появился, данные удаляются из памяти

### Повторное выполнение запросов

Устаревшие запросы обновляются автоматически в нескольких случаях. Поведение можно настроить глобально или для отдельного запроса.

#### Повтор при фокусе окна

Если пользователь ушёл со страницы и вернулся, а данные устарели, TanStack Query запрашивает свежие данные в фоне. Это можно отключить:

```js
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      refetchOnWindowFocus: false, // по умолчанию true
    },
  },
});
```

```js
useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
  refetchOnWindowFocus: false,
});
```

Похожие опции есть для монтирования и восстановления сети: `refetchOnMount` и `refetchOnReconnect`.

#### Интервал повторных запросов

`refetchInterval` запускает периодические обновления независимо от `staleTime`:

```js
useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
  refetchInterval: 30 * 1000, // каждые 30 секунд
});
```

#### Ручной повтор

Хук возвращает функцию `refetch`, которой можно обновить данные по действию пользователя:

```js
function Todos() {
  const { data, refetch, isFetching } = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  });

  return (
    <div>
      <button onClick={() => refetch()} disabled={isFetching}>
        Обновить
      </button>
      {/* ... */}
    </div>
  );
}
```

Через клиент можно повторно выполнить сразу несколько запросов:

```js
const queryClient = useQueryClient();

// Все запросы
queryClient.refetchQueries();

// Запросы, ключ которых начинается с ['todos']
queryClient.refetchQueries({ queryKey: ['todos'] });
```

#### Повторные попытки при ошибке

Если `queryFn` выбросила ошибку, запрос по умолчанию повторяется до 3 раз. На сервере число повторов по умолчанию равно `0`, чтобы серверный рендеринг оставался быстрым.

```js
useQuery({
  queryKey: ['todos', 1],
  queryFn: fetchTodoListPage,
  retry: 10,
});
```

- `retry: false` отключает повторы
- `retry: 6` повторяет запрос 6 раз
- `retry: true` повторяет бесконечно
- `retry: (failureCount, error) => boolean` задаёт свою логику

Задержка между попытками по умолчанию растёт экспоненциально, начиная с 1000 мс, и не превышает 30 секунд.

### Отключение и отложенные запросы

Опция `enabled: false` запрещает автоматический запуск запроса:

- Если в кэше уже есть данные, запрос будет в состоянии успеха
- Если данных нет, запрос останется в `status: 'pending'` и `fetchStatus: 'idle'`
- Запрос не выполнится при монтировании и не будет обновляться в фоне
- Инвалидация через `invalidateQueries` не заставит отключённый запрос выполниться
- Функция `refetch` из `useQuery` по-прежнему может запустить запрос вручную

```js
function Todos() {
  const { isPending, isError, data, error, refetch, isFetching } =
    useQuery({
      queryKey: ['todos'],
      queryFn: fetchTodoList,
      enabled: false,
    });

  return (
    <div>
      <button onClick={() => refetch()}>Загрузить задачи</button>
      {data ? (
        <ul>
          {data.map((todo) => (
            <li key={todo.id}>{todo.title}</li>
          ))}
        </ul>
      ) : isError ? (
        <span>Ошибка: {error.message}</span>
      ) : isPending ? (
        <span>Пока не загружено</span>
      ) : null}
      <div>{isFetching ? 'Загрузка...' : null}</div>
    </div>
  );
}
```

Чаще `enabled` используют не для постоянного отключения, а для отложенного запуска — например, когда запрос должен выполниться только после ввода фильтра:

```js
function Todos() {
  const [filter, setFilter] = React.useState('');

  const { data } = useQuery({
    queryKey: ['todos', filter],
    queryFn: () => fetchTodos(filter),
    enabled: !!filter,
  });

  return (
    <div>
      <FiltersForm onApply={setFilter} />
      {data && <TodosTable data={data} />}
    </div>
  );
}
```

В TypeScript для той же цели можно использовать `skipToken`:

```js
import { skipToken, useQuery } from '@tanstack/react-query';

function Todos() {
  const [filter, setFilter] = React.useState();

  const { data } = useQuery({
    queryKey: ['todos', filter],
    queryFn: filter ? () => fetchTodos(filter) : skipToken,
  });
}
```

У `skipToken` есть ограничение: ручной `refetch()` не сработает, потому что валидной `queryFn` нет. Если нужен ручной запуск, используйте `enabled: false`.

## Мутации

В отличие от запросов, **мутации** обычно создают, обновляют или удаляют данные либо выполняют побочные эффекты на сервере. Для этого TanStack Query предоставляет хук `useMutation`.

```js
import { useMutation } from '@tanstack/react-query';

function App() {
  const mutation = useMutation({
    mutationFn: (newTodo) => {
      return fetch('/todos', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(newTodo),
      }).then((response) => {
        if (!response.ok) {
          throw new Error('Не удалось создать задачу');
        }
        return response.json();
      });
    },
  });

  return (
    <div>
      {mutation.isPending ? (
        'Добавление задачи...'
      ) : (
        <>
          {mutation.isError ? (
            <div>Произошла ошибка: {mutation.error.message}</div>
          ) : null}

          {mutation.isSuccess ? <div>Задача добавлена!</div> : null}

          <button
            onClick={() => {
              mutation.mutate({
                id: Date.now(),
                title: 'Постирать бельё',
              });
            }}
          >
            Создать задачу
          </button>
        </>
      )}
    </div>
  );
}
```

Мутация в каждый момент находится в одном из состояний:

- `isIdle` или `status === 'idle'` — мутация ещё не запускалась или была сброшена
- `isPending` или `status === 'pending'` — мутация выполняется
- `isError` или `status === 'error'` — мутация завершилась ошибкой
- `isSuccess` или `status === 'success'` — мутация успешна, данные доступны

Дополнительно доступны `error` и `data`. Переменные передаются в `mutate` одним аргументом — значением или объектом.

Сами по себе мутации уже полезны, но вместе с `onSuccess`, `queryClient.invalidateQueries` и `queryClient.setQueryData` они становятся основным способом синхронизировать интерфейс после записи на сервер.

### Инвалидация после успешной мутации

Самый распространённый сценарий: после успешной записи пометить связанные запросы как устаревшие, чтобы активные наблюдатели перезапросили данные.

```js
import {
  useMutation,
  useQueryClient,
} from '@tanstack/react-query';

function AddTodo() {
  const queryClient = useQueryClient();

  const addMutation = useMutation({
    mutationFn: addTodo,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['todos'] });
    },
  });

  return (
    <button onClick={() => addMutation.mutate({ title: 'Новая задача' })}>
      Добавить
    </button>
  );
}
```

Если вернуть промис из `onSuccess` или `onSettled`, мутация останется в состоянии `pending`, пока промис не завершится. Это удобно, когда нужно дождаться инвалидации и повторной загрузки списка:

```js
useMutation({
  mutationFn: addTodo,
  onSuccess: () => {
    return queryClient.invalidateQueries({ queryKey: ['todos'] });
  },
});
```

### Побочные эффекты мутации

`useMutation` принимает колбэки жизненного цикла:

```js
useMutation({
  mutationFn: addTodo,
  onMutate: (variables, context) => {
    // Мутация вот-вот начнётся
    // Можно вернуть значение для отката
    return { id: 1 };
  },
  onError: (error, variables, onMutateResult, context) => {
    // Произошла ошибка
  },
  onSuccess: (data, variables, onMutateResult, context) => {
    // Мутация успешна
  },
  onSettled: (data, error, variables, onMutateResult, context) => {
    // Успех или ошибка — неважно
  },
});
```

Если колбэк возвращает промис, следующий колбэк дождётся его завершения.

Те же `onSuccess`, `onError` и `onSettled` можно передать вторым аргументом в `mutate`. Колбэки хука выполняются для каждого вызова. Колбэки конкретного `mutate` срабатывают только для последнего вызова и только если компонент ещё смонтирован.

```js
mutate(todo, {
  onSuccess: () => {
    // Локальный эффект компонента, например переход на другую страницу
  },
});
```

### `mutateAsync`, сброс и повторы

`mutateAsync` возвращает промис, который разрешается результатом или отклоняется ошибкой:

```js
const mutation = useMutation({ mutationFn: addTodo });

try {
  const todo = await mutation.mutateAsync(todoInput);
  console.log(todo);
} catch (error) {
  console.error(error);
}
```

Состояние мутации можно сбросить через `reset`:

```js
const mutation = useMutation({ mutationFn: createTodo });

if (mutation.error) {
  return (
    <h5 onClick={() => mutation.reset()}>
      {mutation.error.message}
    </h5>
  );
}
```

По умолчанию мутации **не** повторяются при ошибке. Повторы включаются явно:

```js
const mutation = useMutation({
  mutationFn: addTodo,
  retry: 3,
});
```

По умолчанию мутации выполняются параллельно, даже если вызвать `mutate` несколько раз у одного хука. Чтобы выстроить очередь, задайте `scope`:

```js
const mutation = useMutation({
  mutationFn: addTodo,
  scope: { id: 'todo' },
});
```

Все мутации с одинаковым `scope.id` выполняются последовательно.

## Инвалидация запросов

Ожидание, пока данные сами станут устаревшими, подходит не всегда. Если вы точно знаете, что данные изменились из-за действия пользователя, используйте `queryClient.invalidateQueries`. Метод помечает запросы как устаревшие и при необходимости сразу перезапрашивает их.

```js
// Инвалидировать все запросы в кэше
queryClient.invalidateQueries();

// Инвалидировать все запросы, ключ которых начинается с ['todos']
queryClient.invalidateQueries({ queryKey: ['todos'] });
```

При инвалидации происходят две вещи:

- Запрос помечается как устаревший. Это перекрывает любой `staleTime`, заданный в `useQuery` или связанных хуках
- Если запрос сейчас отрисован через `useQuery` или связанные хуки, он дополнительно выполняется в фоне

TanStack Query опирается на целевую инвалидацию, фоновое обновление и атомарную замену данных. Это избавляет от ручного сопровождения нормализованного кэша.

### Сопоставление запросов

Методы вроде `invalidateQueries` и `removeQueries` умеют находить запросы по префиксу ключа или по точному совпадению.

```js
import { useQuery, useQueryClient } from '@tanstack/react-query';

const queryClient = useQueryClient();

queryClient.invalidateQueries({ queryKey: ['todos'] });

// Оба запроса ниже будут инвалидированы
const todoListQuery = useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodoList,
});

const pagedTodoListQuery = useQuery({
  queryKey: ['todos', { page: 1 }],
  queryFn: fetchTodoList,
});
```

Более точный ключ сужает выборку:

```js
queryClient.invalidateQueries({
  queryKey: ['todos', { type: 'done' }],
});

// Этот запрос будет инвалидирован
useQuery({
  queryKey: ['todos', { type: 'done' }],
  queryFn: fetchTodoList,
});

// Этот запрос инвалидирован не будет
useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodoList,
});
```

Чтобы инвалидировать только точное совпадение без вложенных ключей, передайте `exact: true`:

```js
queryClient.invalidateQueries({
  queryKey: ['todos'],
  exact: true,
});

// Инвалидируется
useQuery({ queryKey: ['todos'], queryFn: fetchTodoList });

// Не инвалидируется
useQuery({
  queryKey: ['todos', { type: 'done' }],
  queryFn: fetchTodoList,
});
```

Для ещё более тонкой выборки можно передать `predicate`. Функция получает экземпляр запроса из кэша и возвращает `true` или `false`:

```js
queryClient.invalidateQueries({
  predicate: (query) =>
    query.queryKey[0] === 'todos' &&
    query.queryKey[1]?.version >= 10,
});
```

Инвалидацию обычно вызывают после мутации, после события с сервера или когда пользователь явно просит обновить данные.

## Оптимистичные обновления

Иногда интерфейс должен показать результат мутации сразу, не дожидаясь ответа сервера. TanStack Query даёт два способа сделать оптимистичное обновление: через UI на основе переменных мутации или через прямую запись в кэш.

### Через интерфейс

Это более простой вариант: кэш напрямую не меняется.

```js
const queryClient = useQueryClient();

const addTodoMutation = useMutation({
  mutationFn: (newTodo) =>
    fetch('/api/todos', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ text: newTodo }),
    }).then((res) => res.json()),
  // Верните промис инвалидации, чтобы мутация оставалась
  // в состоянии pending, пока не завершится повторная загрузка
  onSettled: () =>
    queryClient.invalidateQueries({ queryKey: ['todos'] }),
});

const { isPending, variables, mutate, isError } = addTodoMutation;
```

Пока мутация выполняется, в списке можно показать временный элемент из `variables`:

```js
<ul>
  {todos.map((todo) => (
    <li key={todo.id}>{todo.text}</li>
  ))}
  {isPending && (
    <li style={{ opacity: 0.5 }}>{variables}</li>
  )}
</ul>
```

Временный элемент исчезает после завершения мутации. Если повторная загрузка прошла успешно, задача появится уже как обычный элемент списка.

Если мутация завершилась ошибкой, элемент тоже пропадёт. При желании его можно оставить, проверив `isError`: переменные не очищаются при ошибке, поэтому можно показать кнопку повтора.

```js
{
  isError && (
    <li style={{ color: 'red' }}>
      {variables}
      <button onClick={() => mutate(variables)}>Повторить</button>
    </li>
  );
}
```

Если мутация и список живут в разных компонентах, переменные можно получить через `useMutationState`. Для этого мутации задают `mutationKey`:

```js
const { mutate } = useMutation({
  mutationFn: (newTodo) => addTodo(newTodo),
  onSettled: () =>
    queryClient.invalidateQueries({ queryKey: ['todos'] }),
  mutationKey: ['addTodo'],
});

const pendingTodos = useMutationState({
  filters: { mutationKey: ['addTodo'], status: 'pending' },
  select: (mutation) => mutation.state.variables,
});
```

`useMutationState` возвращает массив, потому что одновременно может выполняться несколько мутаций.

### Через кэш: `onMutate`, откат в `onError` и `onSettled`

При оптимистичной записи в кэш мутация может завершиться ошибкой. Часто достаточно инвалидировать запрос и заново получить серверное состояние. Если повторная загрузка невозможна или ошибка сервера мешает ей, обновление откатывают вручную.

Для этого `onMutate` возвращает значение, которое затем попадает в `onError`, `onSuccess` и `onSettled` как `onMutateResult`. Обычно туда кладут снимок предыдущих данных.

Общая схема:

1. В `onMutate` отменить исходящие повторные запросы, сохранить предыдущее значение и сразу записать оптимистичные данные в кэш
2. В `onError` восстановить снимок, если мутация не удалась
3. В `onSettled` инвалидировать запрос, чтобы кэш снова совпал с сервером — и после успеха, и после ошибки

```js
const queryClient = useQueryClient();

const addTodoMutation = useMutation({
  mutationFn: addTodo,
  onMutate: async (newTodo) => {
    // Отменяем текущие повторные запросы,
    // чтобы они не перезаписали оптимистичное обновление
    await queryClient.cancelQueries({ queryKey: ['todos'] });

    // Сохраняем предыдущее значение
    const previousTodos = queryClient.getQueryData(['todos']);

    // Оптимистично обновляем кэш
    queryClient.setQueryData(['todos'], (old) => [
      ...(old ?? []),
      newTodo,
    ]);

    // Это значение попадёт в onError как onMutateResult
    return { previousTodos };
  },
  onError: (_error, _newTodo, onMutateResult) => {
    queryClient.setQueryData(
      ['todos'],
      onMutateResult?.previousTodos
    );
  },
  onSettled: () => {
    queryClient.invalidateQueries({ queryKey: ['todos'] });
  },
});
```

Обновление одной записи выглядит так же, только ключ указывает на конкретный элемент:

```js
useMutation({
  mutationFn: updateTodo,
  onMutate: async (newTodo) => {
    await queryClient.cancelQueries({
      queryKey: ['todos', newTodo.id],
    });

    const previousTodo = queryClient.getQueryData([
      'todos',
      newTodo.id,
    ]);

    queryClient.setQueryData(['todos', newTodo.id], newTodo);

    return { previousTodo, newTodo };
  },
  onError: (_error, _newTodo, onMutateResult) => {
    queryClient.setQueryData(
      ['todos', onMutateResult.newTodo.id],
      onMutateResult.previousTodo
    );
  },
  onSettled: (_data, _error, variables) => {
    queryClient.invalidateQueries({
      queryKey: ['todos', variables.id],
    });
  },
});
```

В актуальном API колбэки также получают объект `context` с полем `client`. Через него можно работать с тем же `QueryClient`, не замыкаясь на переменную из хука:

```js
useMutation({
  mutationFn: updateTodo,
  onMutate: async (newTodo, context) => {
    await context.client.cancelQueries({ queryKey: ['todos'] });
    const previousTodos = context.client.getQueryData(['todos']);
    context.client.setQueryData(['todos'], (old) => [
      ...(old ?? []),
      newTodo,
    ]);
    return { previousTodos };
  },
  onError: (_error, _newTodo, onMutateResult, context) => {
    context.client.setQueryData(
      ['todos'],
      onMutateResult.previousTodos
    );
  },
  onSettled: (_data, _error, _variables, _onMutateResult, context) =>
    context.client.invalidateQueries({ queryKey: ['todos'] }),
});
```

### Когда какой подход выбирать

Если оптимистичный результат нужно показать в одном месте, обновление UI через `variables` требует меньше кода: откатывать кэш не нужно.

Если об обновлении должны знать несколько мест на экране, прямая запись в кэш автоматически покажет новое значение всем подписчикам соответствующего ключа.

## Инструменты разработчика

TanStack Query поставляется с отдельными инструментами разработчика. Они показывают состояние запросов и мутаций, кэш, статусы загрузки и помогают быстрее находить ошибки.

Пакет ставится отдельно:

```bash
npm i @tanstack/react-query-devtools
```

```js
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';
```

По умолчанию инструменты попадают в сборку только при `process.env.NODE_ENV === 'development'`, поэтому исключать их из production-сборки вручную не нужно.

Начиная с 5-й версии инструменты умеют наблюдать и за мутациями.

### Плавающий режим

Плавающий режим монтирует панель как фиксированный элемент и показывает кнопку в углу экрана. Состояние открытия сохраняется в `localStorage`.

Размещайте компонент как можно ближе к корню приложения:

```js
import { QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      {/* Остальное приложение */}
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  );
}
```

Полезные опции:

- `initialIsOpen` — если `true`, панель по умолчанию открыта
- `buttonPosition` — `"top-left" | "top-right" | "bottom-left" | "bottom-right" | "relative"`, по умолчанию `"bottom-right"`
- `position` — `"top" | "bottom" | "left" | "right"`, положение самой панели, по умолчанию `"bottom"`
- `client` — свой экземпляр `QueryClient`; иначе берётся клиент из ближайшего контекста
- `hideDisabledQueries` — скрыть отключённые запросы
- `theme` — `"light" | "dark" | "system"`

### Встроенный режим

Встроенный режим показывает панель как обычный элемент приложения. Видимостью управляете вы сами:

```js
import { ReactQueryDevtoolsPanel } from '@tanstack/react-query-devtools';

function App() {
  const [isOpen, setIsOpen] = React.useState(false);

  return (
    <QueryClientProvider client={queryClient}>
      <button onClick={() => setIsOpen(!isOpen)}>
        {isOpen ? 'Закрыть' : 'Открыть'} панель инструментов
      </button>
      {isOpen && (
        <ReactQueryDevtoolsPanel
          onClose={() => setIsOpen(false)}
        />
      )}
    </QueryClientProvider>
  );
}
```

Для панели можно задать `style`, `onClose`, `client` и те же опции темы и фильтрации, что и у плавающего режима.

### Инструменты в production

Иногда панель нужна и в production, но загружать её сразу нежелательно. Тогда её подключают лениво:

```js
import * as React from 'react';
import {
  QueryClient,
  QueryClientProvider,
} from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';

const queryClient = new QueryClient();

const ReactQueryDevtoolsProduction = React.lazy(() =>
  import('@tanstack/react-query-devtools/production').then(
    (d) => ({
      default: d.ReactQueryDevtools,
    })
  )
);

function App() {
  const [showDevtools, setShowDevtools] = React.useState(false);

  React.useEffect(() => {
    window.toggleDevtools = () =>
      setShowDevtools((old) => !old);
  }, []);

  return (
    <QueryClientProvider client={queryClient}>
      <Example />
      <ReactQueryDevtools initialIsOpen />
      {showDevtools && (
        <React.Suspense fallback={null}>
          <ReactQueryDevtoolsProduction />
        </React.Suspense>
      )}
    </QueryClientProvider>
  );
}
```

После этого вызов `window.toggleDevtools()` загрузит production-сборку панели и покажет её.

## Полный пример: запросы, мутации и инвалидация

Ниже собран типичный каркас приложения на TanStack Query: клиент, провайдер, список задач, добавление задачи и инвалидация после записи.

```js
import {
  QueryClient,
  QueryClientProvider,
  useMutation,
  useQuery,
  useQueryClient,
} from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';

import { getTodos, postTodo } from '../api';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 30 * 1000,
    },
  },
});

const App = () => (
  <QueryClientProvider client={queryClient}>
    <Todos />
    <ReactQueryDevtools initialIsOpen={false} />
  </QueryClientProvider>
);

function Todos() {
  const queryClient = useQueryClient();

  const todosQuery = useQuery({
    queryKey: ['todos'],
    queryFn: getTodos,
  });

  const mutation = useMutation({
    mutationFn: postTodo,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['todos'] });
    },
  });

  if (todosQuery.isPending) {
    return <p>Загрузка...</p>;
  }

  if (todosQuery.isError) {
    return <p>Ошибка: {todosQuery.error.message}</p>;
  }

  return (
    <div>
      <ul>
        {todosQuery.data.map((todo) => (
          <li key={todo.id}>{todo.title}</li>
        ))}
      </ul>

      <button
        onClick={() => {
          mutation.mutate({
            id: Date.now(),
            title: 'Привет',
          });
        }}
        disabled={mutation.isPending}
      >
        {mutation.isPending ? 'Добавление...' : 'Добавить задачу'}
      </button>
    </div>
  );
}

export default App;
```

## Официальная документация

Эта страница покрывает основные понятия и повседневные сценарии. Полные руководства, справочник API и примеры находятся в официальной документации TanStack Query:

- [Обзор](https://tanstack.com/query/latest/docs/framework/react/overview)
- [Установка](https://tanstack.com/query/latest/docs/framework/react/installation)
- [Запросы](https://tanstack.com/query/latest/docs/framework/react/guides/queries)
- [Ключи запросов](https://tanstack.com/query/latest/docs/framework/react/guides/query-keys)
- [Функции запросов](https://tanstack.com/query/latest/docs/framework/react/guides/query-functions)
- [Параллельные запросы](https://tanstack.com/query/latest/docs/framework/react/guides/parallel-queries)
- [Зависимые запросы](https://tanstack.com/query/latest/docs/framework/react/guides/dependent-queries)
- [Мутации](https://tanstack.com/query/latest/docs/framework/react/guides/mutations)
- [Инвалидация запросов](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation)
- [Оптимистичные обновления](https://tanstack.com/query/latest/docs/framework/react/guides/optimistic-updates)
- [Инструменты разработчика](https://tanstack.com/query/latest/docs/framework/react/devtools)
- [Важные настройки по умолчанию](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults)

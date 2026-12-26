# Smart Notes — разбор проекта

## 1. Назначение программы

Smart Notes — настольное приложение для конспектов. Например, для предмета «Сети» можно создать категорию, на первой странице записать определения, а на второй нарисовать схему и добавить подписи на стикерах. Для дальнейшего редактирования конспект можно сохранить в JSON, для сдачи — в PDF. Отдельные страницы можно выгрузить в PNG.

### Как устроено приложение

При запуске Rust создаёт окно Tauri. Внутри окна работает интерфейс React. Сначала открывается библиотека, после выбора конспекта — редактор. Текст, рисунки, картинки и стикеры находятся на отдельных слоях одного листа. У каждого листа свой набор объектов.

| Часть | Технологии | За что отвечает |
|---|---|---|
| Интерфейс | TypeScript, React 19, CSS, Tailwind CSS, Lucide | Экраны, панели, значки и оформление |
| Состояние | Zustand | Открытая страница, каталог и синхронизация |
| Текст | Tiptap, Lowlight | Форматирование и подсветка кода |
| Рисование | Konva, React Konva | Линии, стрелки и фигуры на холсте |
| Экспорт | html-to-image, jsPDF | Снимки листов и сборка PDF |
| Работа с системой | Rust, Tauri 2 | Доступ к файлам, диалогам, HTTP и внешним ссылкам |
| Сборка | npm, TypeScript, Vite, Cargo | Проверка типов, сборка интерфейса и нативной части |

Основная логика написана на TypeScript. Конспекты хранятся локально в виде файлов. После авторизации можно синхронизировать их с Яндекс Диском. Свой сервер для этого не нужен. Папка с Python относится к отдельному упражнению по UDP.

## 2. Структура проекта

В архиве проект лежит в папке `fullNotesTree/smart-notes`. В дереве я свернул две служебные папки. В `node_modules` находятся установленные пакеты npm, а в `src-tauri/target` — результаты компиляции Rust и зависимости Cargo.

<details>
<summary>Дерево каталогов и файлов</summary>

```text
smart-notes/
├── .vscode/
│   └── extensions.json
├── dist/
│   ├── assets/
│   │   ├── html2canvas-NJtsmf-C.js
│   │   ├── index-CNxw-nbO.css
│   │   ├── index-DV2f-5Vt.js
│   │   ├── index.es-Bj5Fn_S5.js
│   │   └── purify.es-D0l3hBMH.js
│   ├── index.html
│   ├── tauri.svg
│   └── vite.svg
├── node_modules/
├── public/
│   ├── tauri.svg
│   └── vite.svg
├── setevprogram/
│   ├── client.py
│   └── server.py
├── src/
│   ├── assets/
│   │   └── react.svg
│   ├── components/
│   │   ├── CanvasToolbar.tsx
│   │   ├── CategorySidebar.tsx
│   │   ├── CodeBlockComponent.tsx
│   │   ├── DrawingLayer.tsx
│   │   ├── EditorToolbar.tsx
│   │   ├── FileExportMenu.tsx
│   │   ├── FloatingImagesLayer.tsx
│   │   ├── LibraryHome.tsx
│   │   ├── PageNavigator.tsx
│   │   ├── StickerToolbar.tsx
│   │   ├── StickersLayer.tsx
│   │   ├── TextEditor.tsx
│   │   ├── TextStyleControls.tsx
│   │   └── YandexSyncWidget.tsx
│   ├── shared/
│   │   └── yandexDisk.ts
│   ├── store/
│   │   ├── useLibraryStore.ts
│   │   ├── useNoteStore.ts
│   │   └── useSyncStore.ts
│   ├── App.css
│   ├── App.tsx
│   ├── main.tsx
│   └── vite-env.d.ts
├── src-tauri/
│   ├── capabilities/
│   │   └── default.json
│   ├── gen/
│   │   └── schemas/
│   │       ├── acl-manifests.json
│   │       ├── capabilities.json
│   │       ├── desktop-schema.json
│   │       └── windows-schema.json
│   ├── icons/
│   │   ├── 128x128.png
│   │   ├── 128x128@2x.png
│   │   ├── 32x32.png
│   │   ├── Square107x107Logo.png
│   │   ├── Square142x142Logo.png
│   │   ├── Square150x150Logo.png
│   │   ├── Square284x284Logo.png
│   │   ├── Square30x30Logo.png
│   │   ├── Square310x310Logo.png
│   │   ├── Square44x44Logo.png
│   │   ├── Square71x71Logo.png
│   │   ├── Square89x89Logo.png
│   │   ├── StoreLogo.png
│   │   ├── icon.icns
│   │   ├── icon.ico
│   │   └── icon.png
│   ├── src/
│   │   ├── lib.rs
│   │   └── main.rs
│   ├── target/
│   ├── .gitignore
│   ├── Cargo.lock
│   ├── Cargo.toml
│   ├── build.rs
│   └── tauri.conf.json
├── .gitignore
├── README.md
├── index.html
├── package-lock.json
├── package.json
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts
```

</details>

### Корень и сборка

- `index.html` содержит элемент `root`, куда React выводит приложение. В `public` лежат статические значки Vite и Tauri, в `src/assets` — логотип React.
- `package.json` задаёт команды и зависимости. В `package-lock.json` записаны точные версии пакетов. Команда `npm run build` запускает `tsc && vite build`. Если проверка TypeScript завершится ошибкой, Vite не запустится.
- `tsconfig.json` задаёт правила TypeScript для интерфейса, `tsconfig.node.json` — для конфигурации сборки. В `vite.config.ts` подключены React и Tailwind, выбран порт 1420. Vite игнорирует изменения в папке Rust.
- В `dist` лежит собранный интерфейс. Файл `index.html` загружает JS и CSS из `assets`. Правки нужно вносить в `src`, иначе следующая сборка их затрёт.
- `.vscode/extensions.json` содержит рекомендации для редактора. Файлы `.gitignore` задают исключения для Git. В исходном `README.md` приведены сведения о шаблоне проекта.

### Интерфейс

В `src/main.tsx` метод `createRoot` подключает React к странице. Внутри `StrictMode` создаётся компонент `App`. Файл `App.css` задаёт стили и цвета, а `vite-env.d.ts` подключает типы Vite.

| Файл в src/components | Что делает код |
|---|---|
| LibraryHome.tsx | Сортирует копию списка по дате, берёт первые четыре записи для блока недавних и фильтрует заметки по названию и категории. |
| CategorySidebar.tsx | Функция renderTree рекурсивно выводит вложенные категории. toggleExpand раскрывает и сворачивает ветку. |
| PageNavigator.tsx | Показывает текущую страницу и позволяет переключать листы. |
| TextEditor.tsx | Настраивает расширения Tiptap, обрабатывает Tab и следит, чтобы текст помещался на листе. |
| EditorToolbar.tsx | Вызывает команды редактора, открывает палитру и загружает изображения. |
| TextStyleControls.tsx | Управляет оформлением выделенного текста, включая шрифт и цвет. |
| CodeBlockComponent.tsx | Нормализует название языка, меняет язык блока и позволяет скопировать код. |
| CanvasToolbar.tsx | Меняет параметры кисти и тип фигуры. |
| DrawingLayer.tsx | По движению указателя строит линии и фигуры на холсте Konva. |
| FloatingImagesLayer.tsx | При перетаскивании меняет координаты картинки, при растягивании — размер. Можно сменить слой. |
| StickerToolbar.tsx | Позволяет выбрать цвет и создать стикер по центру. |
| StickersLayer.tsx | Обрабатывает щелчок по листу, перемещение, изменение размера и слоя стикера. |
| FileExportMenu.tsx | Открывает системный диалог, читает и записывает JSON, готовит PNG и PDF. |
| YandexSyncWidget.tsx | Показывает состояние подключения и передаёт введённый токен на проверку. |

### Данные и системная часть

В `src/store` три хранилища. `useLibraryStore.ts` отвечает за категории и список конспектов, `useNoteStore.ts` — за содержимое листов, `useSyncStore.ts` — за подключение и обмен с облаком. Запросы к API вынесены в `src/shared/yandexDisk.ts`.

В `src-tauri` находятся `Cargo.toml` с зависимостями Rust, `Cargo.lock` с их версиями и сценарий сборки `build.rs`. Параметры окна и путь к интерфейсу задаёт `tauri.conf.json`. При разработке окно открывает localhost на порту 1420, в сборке берёт файлы из `../dist`.

В `src-tauri/src` файл `main.rs` передаёт управление функции `run` из `lib.rs`. Она подключает плагины HTTP, файловой системы, диалогов и открытия ссылок. Команда `greet` просто возвращает приветствие. За сохранение заметок отвечают вызовы файлового плагина из TypeScript.

В `capabilities/default.json` заданы разрешения главного окна, в том числе доступ к локальным данным приложения и доменам Яндекса. В `gen/schemas` лежат сгенерированные описания разрешений и схемы конфигурации. Папка `icons` содержит варианты значка для разных систем и размеров.

## 3. Ревью кода

Номера строк относятся к исходникам из архива.

### Как создаётся конспект

`src/components/LibraryHome.tsx`, строки 22–26

```tsx
const handleCreateNew = async () => {
  const id = await createNote(selectedCategoryId);
  resetNote("Новый конспект");
  await saveNoteContent(id, "Новый конспект", 1, exportNoteData());
};
```

Сначала createNote создаёт идентификатор через crypto.randomUUID() и добавляет запись в каталог. Затем resetNote очищает редактор, чтобы текст предыдущей заметки не попал в новую. Последний вызов записывает первую страницу на диск.

В каталоге AppLocalData файл `library-index.json` хранит категории и карточки заметок. Содержимое каждого конспекта находится в `notes/<id>.json`. Поэтому для показа списка не нужно читать все страницы и картинки.

`src/components/EditorToolbar.tsx`, строки 20–25

```tsx
const HIGHLIGHT_COLORS = [
  { name: "Пастельный жёлтый", color: "#fef08a" },
  { name: "Пастельный мятный", color: "#bbf7d0" },
  { name: "Пастельный голубой", color: "#bae6fd" },
  { name: "Пастельный розовый", color: "#fbcfe8" },
];
```

В начале файла подключены хуки React, тип Editor, значки Lucide, компонент TextStyleControls и хранилище заметки. Названия Underline и Code при импорте получили псевдонимы UnderlineIcon и CodeIcon.

В массиве у каждого маркера есть название и цвет. При первом открытии выбран первый цвет. useState хранит выбор и состояние палитры, а useRef даёт доступ к её элементу. В строках 37–45 обработчик закрывает палитру при щелчке снаружи. При удалении компонента обработчик снимается.

`src/components/EditorToolbar.tsx`, строки 67–71

```tsx
const toggleCodeBlockSafe = () => {
  const chain = editor.chain().focus();
  if (editor.isActive("blockquote")) chain.lift("blockquote");
  chain.toggleCodeBlock().run();
};
```

Если курсор стоит внутри цитаты, сначала снимается цитата. Затем редактор переключает блок кода. Метод focus возвращает фокус в текст после нажатия кнопки, а run выполняет цепочку команд.

При вставке картинки в строках 47–65 FileReader читает файл как Data URL. После загрузки addImage получает идентификатор, содержимое, начальные координаты и ширину 300. Поэтому изображение попадает в JSON вместе с текстом.

`src/store/useNoteStore.ts`, строки 135–139

```tsx
function patchCurrent(s: NoteState, patch: Partial<NotePage>) {
  const nextPages = [...s.pages];
  nextPages[s.currentPageIndex] = { ...nextPages[s.currentPageIndex], ...patch };
  return { pages: nextPages, ...patch };
}
```

Partial<NotePage> позволяет передать только изменённые поля. Сначала создаётся копия массива, затем по текущему индексу собирается новая страница. Если передать только images, текст и стикеры останутся на месте. При переключении листа syncPage ограничивает индекс допустимым диапазоном и загружает поля выбранной страницы.

В TextEditor.tsx обработчик onUpdate проверяет высоту содержимого. Если текст вышел за границу, редактор возвращает последний подходящий HTML и восстанавливает курсор. При загрузке страницы параметр emitUpdate со значением false предотвращает повторный вызов обработчика.

В DrawingLayer.tsx нажатие начинает штрих, движение мыши дописывает точки, отпускание завершает рисование. В useNoteStore.ts функция updateLastStroke меняет последний штрих. Поэтому одно движение кисти можно отменить целиком.

`src/App.tsx`, строки 56–73

```tsx
useEffect(() => {
  if (screen !== "editor" || !activeNoteId) return;
  const timer = setTimeout(async () => {
    const json = exportNoteData();
    await saveNoteContent(activeNoteId, title, pages.length, json);
    await pushSingleNote(activeNoteId, json);
  }, 1000);
  return () => clearTimeout(timer);
}, [
  screen,
  activeNoteId,
  title,
  theme,
  pages,
  saveNoteContent,
  exportNoteData,
  pushSingleNote,
]);
```

Таймер работает только в редакторе при наличии открытого конспекта. При следующем изменении React отменяет старый таймер. Через секунду после последней правки приложение сохраняет JSON локально и вызывает отправку в облако. При возврате в меню handleBackToMenu отдельно дожидается сохранения.

exportNoteData записывает версию формата 2, дату, название, тему и страницы. Если при импорте старого файла массива pages нет, importNoteData собирает один лист из полей старого формата.

### Экспорт и синхронизация

В FileExportMenu.tsx функции handleExportPng и handleExportPdf переключают страницы и ждут отрисовки через waitFrame. Затем renderCurrentSheet получает изображение листа. Для PNG оно записывается в файл, для PDF добавляется на страницу документа. Блок finally возвращает прежнюю страницу даже при ошибке.

В useSyncStore.ts функция syncNow собирает два Map по идентификаторам заметок. Set объединяет ключи без повторов. Если конспект есть только на одном устройстве, его копируют на другую сторону. Если есть обе версии, сравниваются даты updatedAt. Это выбор целого файла по дате, поэтому параллельные изменения разных страниц не объединяются.

### Что я бы исправил

1. **Пустая заметка после ошибки чтения.** В useLibraryStore.ts, строки 162–180, при ошибке openNote возвращает null и открывает редактор с тем же id. В LibraryHome.tsx, строки 28–35, вызывается resetNote. Через секунду автосохранение может перезаписать исходный файл. Я бы оставил пользователя в библиотеке и предложил повторить чтение. Для проверки можно временно сделать файл недоступным и убедиться, что его содержимое не изменилось.
2. **Дата меняется при просмотре.** openNote обновляет updatedAt даже без правок. Из-за этого старая локальная копия может считаться новее облачной. Для списка недавних я бы добавил lastOpenedAt и менял updatedAt только при изменении содержимого. Проверка — открыть старую копию без правок и сравнить даты до и после.
3. **Импорт повреждённого JSON.** В useNoteStore.ts, начиная со строки 309, проверяется наличие массива pages, но не структура каждого листа. Например, массив из одного null пройдёт первую проверку и вызовет ошибку в syncPage. Я бы проверял поля всех страниц до смены темы и замены открытого документа.

### Отдельный пример в setevprogram

В client.py и server.py реализована попытка передать сообщение частями через UDP. Клиент нумерует части и ждёт подтверждения, сервер складывает их в словарь и собирает сообщение по порядку номеров. Эти скрипты не участвуют в синхронизации Smart Notes.

В обмене есть несколько ошибок. После SYN_ACK сервер ждёт ACK-HANDSHAKE, но клиент сразу переходит к отправке данных. Кроме того, клиент сравнивает тип ответа с ACR, хотя сервер формирует ACK. В server.py у метода sendt0 последним символом стоит ноль вместо буквы o, а в print строки вычитаются друг из друга. В ветке имитации потери после сообщения нужен continue, иначе пакет всё равно попадёт в словарь.

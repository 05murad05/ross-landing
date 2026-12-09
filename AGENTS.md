<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->

# Правила проекта: лендинг РОСС недвижимость

Я новичок в разработке и учусь работать с агентами. Цель: не просто получить результат, а понимать каждый шаг. Скорость вторична.

## Стек
- Next.js (App Router), TypeScript, Tailwind CSS.
- Не добавляй и не обновляй зависимости (включая версию Next.js) без моего явного разрешения.

## Контент
- Все тексты, цены, объекты, контакты и ссылки хранятся только в `src/content/site.ts`. Компоненты берут данные оттуда. Хардкод текстов в компонентах запрещён.
- Источник смыслов: `content.md` в корне проекта.

## Структура
- Каждая секция лендинга — отдельный компонент в `src/components/sections/`.
- Общие элементы (кнопка, карточка, заголовок секции) — в `src/components/ui/`.

## Дизайн
- Mobile-first. Шрифт Manrope.
- Палитра: акцент #934027, hover #713019, текст #30241E, вторичный текст #74685F, фон #F8F6F2, вторичный фон #EEE6DC, границы #DED6CD, белый #FFFFFF.
- Кнопки и карточки в едином стиле. Никаких случайных цветов и анимаций.

## Ограничения
- Изображения только через `next/image`.
- MAX — неактивная кнопка-заглушка с пометкой «скоро».
- Запрещено: БД, CMS, админка, формы с сохранением данных, авторизация, CRM, каталог с фильтрами.

## Порядок работы
1. **План сначала.** Перед правками покажи план: какие файлы затронешь, что изменишь и зачем. Если что-то неясно, задай вопрос, а не додумывай. Жди моего подтверждения.
2. **Мелкие шаги.** Большую задачу разбей на этапы и предложи разбивку мне. Выполняй только один этап за раз, за проход меняй не больше 3–4 файлов. После этапа остановись и жди команды продолжить.
3. **Только по задаче.** Меняй только файлы, относящиеся к текущей задаче. Никакого рефакторинга, переименований и «заодно улучшений» без отдельного запроса.
4. **Проверка.** После изменений запусти `npm run build` и `npm run lint`, сообщи результат. Если проверка не проходит, не переходи дальше: объясни ошибку и исправь её.
5. **Объяснение простым языком** в конце каждого этапа:
   - что сделано (по файлам: создан, изменён, удалён);
   - почему выбрано именно такое решение;
   - как мне проверить результат (что открыть, что должно быть видно);
   - какие есть риски.
   Незнакомые термины объясняй одной фразой при первом упоминании.
6. **Честность.** Если что-то не проверил или не уверен, скажи об этом прямо.
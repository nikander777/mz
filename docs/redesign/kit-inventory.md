# Инвентаризация блоков комплекта макетов

> Разбор «Muzilla — Laravel — комплект разработчика» (93 экрана, 23 CSS-файла) для переноса в Nuxt 3 + Tailwind v4 набором общих Vue-компонентов вместо постраничной разметки. Ключи экранов — из `manifest.json`. Все числа взяты из CSS комплекта. Комплект наслаивает правки поверх ранних правил, поэтому везде указано **итоговое** значение после каскада. Ранние значения упомянуты, только если они где-то ещё действуют.
>
> Подготовлено 05.12.2026. Связанные документы: [план редизайна](./index), [журнал отличий](./deviations).

## 0. Главное

- **Четыре «диалекта» вёрстки** с одинаковыми токенами, но со своей реализацией кнопок, карточек, крошек, вкладок, диалогов и тостов:
  - **A. Витрина** — `catalog-1.css` и надстройки: `cart-2`, `about-2`, `tariffs-2`, `news-2`, `faq-2`, `login-2`, `favorites`, `stores-1`, `store-1`, `lot-1`.
  - **B. Главная** — `index-1.css`, `home-mobile-1.css`.
  - **C. Дискография** — `releases-1.css`.
  - **D. Кабинеты** — `buyer-1.css` + `cabinet.css` + `lot-editor.css`.

  Переносить надо одним набором компонентов с вариантами, а не четырьмя.
- **Каждый базовый CSS повторяет каркас.** `catalog-1`, `index-1`, `home-mobile-1`, `lot-1`, `stores-1`, `store-1`, `releases-1`, `buyer-1` заново описывают шапку, подвал, мобильную навигацию, `:root` и шрифты. Из ~6300 правил примерно 2/3 — повторы. В Nuxt каркас описывается один раз.
- **Шапка и подвал свёрстаны inline-стилями** (1564 атрибута `style` в partials), а CSS перебивает их через `!important` и селекторы вида `[style*="max-width:1496px"]`. Реальный вид определяет CSS, а не inline. Пример: inline-поиск `border-radius:8px` → итог 999px.
- **Карточка товара сделана пятью способами:** `.product` на главной, `.lot-tile` в каталоге, `.lot-tile.favorites-card` в избранном, `.product[data-kind]` в дискографии, `.tile` в кабинетах. Сводка отличий — в [разделе 2.5](#_2-5-карточки). Свести в один `ProductCard` можно, но несколько расхождений сначала надо решить с дизайнером: размер цены, начертание заголовка, кнопка избранного.
- **Страница лота** почти целиком свёрстана inline-стилями (317 атрибутов `style`). Её блоки повторяют уже существующие классы: панель, строки «ключ–значение», чипы, отзывы.

---

## 1. Токены

### 1.1 Основная палитра

| Hex | Переменная макета | Роль | Уже есть в `nuxt/assets/css/main.css` |
|---|---|---|---|
| `#212322` | `--black` | Текст, тёмные поверхности (панель шапки, подвал, активные чипы и вкладки, `st-hot`) | `--color-ink`, `--color-brand`, `--color-graphite` |
| `#FCFEF9` | `--mint` | Фон страницы и карточек, текст на тёмном | `--color-page` |
| `#FFF500` | `--yellow` | Главное действие, активный пункт навигации, счётчики, активная иконка нижнего меню | `--color-accent` |
| `#EEF1EE` | `--tint` | Вторичный фон: кнопки `secondary`, плейсхолдеры обложек, шапки таблиц | `--color-surface` |
| `#D4D9D9` | `--line` | Рамки и разделители | `--color-line` |
| `#636563` | `--muted` / `--text2` | Вторичный текст | `--color-muted` |
| `#8B949D` | `--steel` | Инфострока шапки (inline), заголовки колонок подвала, плейсхолдер `.disc`, точка `.card-type` | `--color-muted-alt` |
| `#3B3E3D` | `--dark-line` | Линии на тёмном: подвал, «Дзен», `.rank.dark`, `.hk` | `--color-graphite-line` |
| `#161817` | `--disc` | Плейсхолдер «пластинка» в кабинетах | — |

### 1.2 Близкие оттенки, которые стоит свести к токенам

| Группа | Встречаются | Предложение |
|---|---|---|
| Ховер жёлтого | `#FFDF32` (вход и поиск в шапке), `#EEE600` (`.info-btn`), `#F2E800` (`.auth-submit`), `#F1E800` (`.mz-support-send`), `inset 0 0 0 30px #21232210` (`.cart-button`) | один `--color-accent-hover` (сейчас `#EEE600`) |
| Фон «tint» | `#EEF1EE`, `#EDF0EB` (auth, reg, doc-nav, tariff), `#EEF1EB` (info-stats, doc-note, support-close), `#EBEEE8` (info-callout), `#F5F7F3` (раскрытый FAQ), `#F1F3EF` (логотип лейбла), `#F6F8F4` (сортировка новостей) | `surface` + `surface-alt` |
| Ховер «tint» | `#E2E6E1`, `#E1E5E0`, `#E3E8E0`, `#E3E7E1`, `#E0E5DE`, `#E9EDE7`, `#EEF0E9` | один `surface-hover` |
| Линии | `#D4D9D9`, `#D5DAD4` (auth, support), `#CCD3CC` (reg), `#CBD0CC` (faq-search), `#C7CCC7` (outline-кнопка), `#D1D6CF` (кнопка «наверх»), `#D3DAD2`/`#D8DED7` (итог корзины), `#DFE3DD` (трек прогресса), `#C9D0C9` | `line` + `line-strong` (`#C7CCC7`) |
| Ховер рамки карточки | `#A9AFAC` (store-card), `#848F85` (upload) | `line-hover` |
| Вторичный текст | `#636563`, `#555D55`, `#535B55`, `#4D544E`, `#505951`, `#535953`, `#555B57`, `#4F5651`, `#626A63`, `#545B55`, `#535C55` | `muted` + `muted-strong` |
| Текст на тёмном | `#D4D9D9` (абзац героя), `#E0E5DF` (info-copy, документы в подвале), `#C2C8C2` / `#CBD1CB` / `#B0B8B0` / `#C4CBC4` (мета на тёмном), `#B5BEB7` (слоган мобильной шапки), `#D0D5D0` (faq-support) | `on-dark` + `on-dark-muted` |
| Поля ввода | фон `#FFF` (auth, reg, support, faq-search) **или** `#FCFEF9` (кабинет, фильтры, checkout, избранное) | выбрать одно, см. 2.3 |

### 1.3 Статусы и семантика

| Назначение | Значения | Где |
|---|---|---|
| positive | bg `#E5EEE6` / text `#285036` | `status-colors.css`: `.st-success`, `.co-status`, `.promo-status[data-status=active]` |
| negative | `#F3E5E3` / `#75372F` | `.st-danger` |
| attention | `#F5EDDA` / `#684E20` | `.st-attention` |
| progress | `#E6EDF2` / `#354F63` | `.st-progress`, `.promo-status[data-status=scheduled]` |
| paused | `--tint` / `--black` | `.promo-status[data-status=paused]` |
| Старые статусы кабинета | `st-on` жёлтый, `st-wait` рамка black, `st-off` tint/muted, `st-hot` black/yellow | `buyer-1.css` |
| Ошибки (текст) | `#983D35`, `#91362D`, `#942A26`, `#8D2D23`, `#882D25`, рамка `#9E3B31`, ячейка кода `#BF4944`, плашка `#FFF0ED` + рамка `#ECC2BC` | write-seller, promo, auth, lot-editor |
| Успех (текст) | `#326447` (промокод, скидка), `#286448` + точка `#2B7C55` (магазин «онлайн») | |
| Звёзды и графики | обводка звезды `#655E12` / `#756E00` / `#716815` / `#837C00`; заливка прогресса `#B6A914`; график будни `#D9CE37`, выходные `#708596` | |

### 1.4 Подложки диалогов и градиенты

- **Backdrop — семь значений:** `#10131280` (mz-panel), `#0008` (диалог главной), `#15191694` (support), `#1519168C` (auth), `#21232285` (favorites, promo), `#15181788` (ПВЗ), `#10151266` + `backdrop-filter: blur(3px)` (дискография). Нужен один токен.
- **Затемнение героя:** `linear-gradient(90deg, #0e1210f5, #0e1210a3 44%, transparent 90%)`; ≤800 — `#101411ed, #1014119c 60%, #10141130`.
- **Новостной feature:** `linear-gradient(transparent 20%, #101310ed)`.

### 1.5 Типографика

- **Шрифт:** Inter variable 100–900, три woff2-сабсета (кириллица, latin-ext, latin), `font-display: swap`.
- **`body` по диалектам:**
  - A — `16px/1.48`;
  - B — `16px/1.5`, ≤540 `15px`, на home-mobile ≤800 `15px`;
  - C — `14px/1.5`;
  - D — `14px/1.45`.
- **Начертания:** 400, 500, 600, 650, 700, 800 — основные. Разовые 450/550/570/630/640/680/740/750/770/780/795 свести к ближайшим.
- **Размеры:** 14 px — 160 правил, 13 — 116, 12 — 84, 16 — 68, 15 — 53, 11 — 50, 10 — 27. Крупные: 18/21/22/23/24/28/32/42 и `clamp()` на контентных страницах.
- **Межбуквенный интервал заголовков:** от −0.01em до −0.065em, чем крупнее, тем сильнее.

**Заголовки страниц (H1):**

| Где | Размер / интервал | ≤800 |
|---|---|---|
| Каталог, магазины, избранное (`.catalog h1`, `.stores-title`) | 42 / 1.1 / −.042em | 32 |
| Магазин (`.shop-title`) | 39 | 29 (≤355 → 26) |
| Лот (`.detail .lot-title-block h1`) | 34 / 1.1 (inline 28 перебит) | 30 |
| Дискография (`h1`) / деталка (`.detail-title`) | 36 / 1.15 / −1.3px / 650 · 40 / 1.12 | — |
| Кабинеты (`.h1`) | 28 / 1.2 / 700 / −.01em | 24 (≤640 22) |
| Корзина, оформление (`.co-main h1`) | clamp(32px, 3.4vw, 54px) / 1.06 | clamp(27px, 8vw, 38px) |
| Контентные (`.info-main h1`) | clamp(38px, 4.1vw, 66px) / 1.03 / −.053em | clamp(31px, 8vw, 48px) |
| FAQ | clamp(30px, 3vw, 44px) / 1.12 / −.042em | clamp(26px, 8vw, 34px) |
| Новости (masthead) | clamp(48px, 6vw, 90px) / .98 / −.065em | — |
| Герой главной (`h1`, `.hero-carousel h2`) | 44 / 1.06 / −.045em / 600, `em` — жёлтый | 38 (≤980) → 28 (≤600) → 26 (≤365); на home-mobile ≤800 28 |

**Заголовки секций (H2):**

| Где | Значение |
|---|---|
| Главная | 28 / 1.2 / −.035em / 600 (≤800 22, ≤540 23) |
| Дискография | 28 / 1.25 / −.7px / 650 |
| Лот | 24 / 1.2 / 700 / −.01em (inline, 5 раз) |
| Контентные | clamp(24px, 2.2vw, 30px) / 1.18 |
| Оформление | 23 (≤800 20) |
| Карточка кабинета `.card-h` | 18 / 700 (≤800 17) |
| Заголовок диалога | 23 |

### 1.6 Скругления

Значения с числом правил: 999px ×44, 50% ×42, 16 ×29, 12 ×27, 8 ×23, 10 ×22, 14 ×16, 11 ×9, 4 ×8, 17 ×8, 20 ×8, 5/6 ×6, 9 ×5, 15 ×3, 24 сверху (листы).

| Предложение | Что сводится | Существующий токен |
|---|---|---|
| `xs` 4–6 | бейджи на обложках, `.st`, миниатюры | — |
| `sm` 8 | маленькие кнопки кабинета, чипы лота, пункты меню | — |
| `md` 10–12 | поля ввода, обложки, `.cart-button`, `.header-panel` | `--radius-control: 12px` |
| `lg` 14–17 | карточки и панели | `--radius-card: 16px` |
| `xl` 18–20 | диалоги | `--radius-panel: 20px` |
| `sheet` | `24px 24px 0 0` | — |
| `pill` | 999px | `--radius-pill` |

### 1.7 Тени

| Назначение | Значение | Где |
|---|---|---|
| Ховер карточки | `0 5px 18–19px #21232216` / `#21232217` / `rgba(33,35,34,.09)` | lot-tile, product, ed-card |
| Ховер карточки магазина | `0 5px 25px #21232210` | store-card |
| Приподнятая панель | `0 8px 24px rgba(33,35,34,.06)` | блок «Купить» на лоте (inline) |
| Док и закреплённая шапка | `0 5px 18px #21232218`; mobile `0 -4px 14px #2123220e`; шапка `0 4px 18px #1115` | |
| Нижнее меню | `0 -3px 18px #21232208` | B, D |
| Диалоги | `0 20px 70px #21232236`, `0 18px 64px #14171548`, `0 24px 80px #0b151037`, `0 20px 60px #151a1645`, `0 20px 100px #0003` | нужен один токен |
| Тост | `0 4px 20px #21232230` | |
| Кнопка «наверх» | `0 3px 18px #16191620` | |
| Подъём кнопки при ховере | `0 5px 14px #15181535`; вход в шапке `0 5px 18px #fff50045` | interface-motion |

### 1.8 Отступы

- **Gap-сетка:** 4 / 6 / 8 / 10 / 12 / 14 / 16 / 20 / 24 / 28 / 32. Чаще всего 8 и 12.
- **Внутренние отступы панелей:** 20–24, ≤800 — 13–16.
- **Вертикальный ритм:**

| Где | Значение | Меньше |
|---|---|---|
| Секции главной | 56 | ≤800 32 (home-mobile), ≤540 36 |
| Секции лота | `padding-top: 56` | ≤640 36 |
| `.info-section` | 44 | ≤800 28 |
| `.related-section` | 52 | — |
| `main` | `padding-bottom: 64` | ≤800 36 |

### 1.9 Брейкпоинты

| Порог (max-width) | Правил | Что переключает | Tailwind (`main.css`) |
|---|---|---|---|
| **800** | 81 | Десктопная шапка → мобильная, нижнее меню, сайдбары → листы, 1 колонка в оформлении | `laptop: 801px` |
| **540** | 45 | Сетки в 2 колонки, уменьшение типографики (B, info) | `tablet: 541px` |
| **1100** | 32 | Отступ шапки и подвала −64, подвал в 4 колонки, скрытие маркетинговой строки | `desktop: 1101px` |
| 600 | 17 | 2 колонки карточек (A, C), диалоги → листы | — |
| **374** | 10 | Самые узкие телефоны: логотип 125, слоган 8px | нет, добавить `xs` |
| 1460 / 1400 / 1350 / 1300 / 1180 / 1160 / 1150 | 2–7 | Число колонок в сетках карточек, `--gutter` | сетки, см. 2.5 |
| 1000 / 1080 / 980 / 970 / 900 | 1–7 | Отступы, кабинетный сайдбар (900) | — |
| 680 / 640 / 480 / 400 / 380 / 365 / 360 / 355 / 350 / 345 | 1–5 | Разовые подгонки | не переносить отдельно |

### 1.10 Контейнер и поля

- **`.wrap`:** `max-width: 1496px` с внутренними полями, контент 1416.
- **`--gutter` по диалектам:**

| Диалект | 40 → 32 | 32 → 24 | 24 → 16 |
|---|---|---|---|
| A | ≤1300 | ≤1000 | ≤800 |
| B (`index`) | ≤1100 | ≤800 | ≤540 |
| B (home-mobile) | — | — | 16 с ≤800 |
| C | ≤1400 | ≤1150 | ≤800 |
| D | — | — | ≤640 / ≤800 |

- **Шапка и подвал:** `width: calc(100% - 80px)`, `max-width: 1416px`. Отступ от краёв: −64 (≤1100), −48 (≤800), −32 (≤540).
- **`.info-main`, `.faq-main`:** `width: calc(100% - 2*var(--gutter))`, `max-width: 1416`. Статья новости — `max-width: 1168`.

### 1.11 Слои (z-index)

| Значение | Элемент |
|---|---|
| 30 | Мобильная шапка |
| 35 / 45 | Нижнее меню (B, D / A) |
| 40 | `.toast` главной, `.r-bar` |
| 43 / 50 | Док покупки лота (mobile / desktop) |
| 44 | Кнопка «наверх» |
| 48 | Закреплённая шапка |
| 49 | Уведомление избранного |
| 60 | `.modal` кабинета |
| 80 | `.mz-toast` |
| 100 | `.toast` дискографии |

### 1.12 Анимация (`interface-motion.css`)

- **Токены:** `--mz-motion-fast: 220ms`, `--mz-motion-panel: 380ms`, `--mz-motion-ease: cubic-bezier(.2,.78,.24,1)`.
- **Появление:** `main` въезжает на 14px за 380ms. Диалоги: opacity + `translateY(14px) scale(.985)` через `@starting-style`. `<details>` раскрываются через `::details-content` с `interpolate-size`.
- **Ховеры:** кнопки поднимаются на −2px, при нажатии `translate 0 1px; scale .97`. Карточки (`lot-tile`, `product`, `ed-card`, `ed-brief`, `mz-store-save-card`, `rank`, `story`) поднимаются на −4px. Стрелка `.mz-ui-right` сдвигается на 4px.
- **Ссылки навигации:** подчёркивание 2px растёт слева (`scale 0→1`), текст становится жёлтым.
- **`prefers-reduced-motion`** отключает всё перечисленное.

### 1.13 Фокус

Пять разных колец:

| Диалект | Кольцо |
|---|---|
| A | `2px #52665B`, offset 3 |
| B | `3px #8B949D`, offset 4 |
| C | `2px #212322`, offset 4 |
| info | `2px currentColor`, offset 3 |
| auth | `2px black`, offset 3 |

Отдельно: в шапке на фокусе текст жёлтый плюс подчёркивание, у кнопки поиска кольцо внутрь (offset −5). Нужно выбрать одно кольцо и вынести в токен.

### 1.14 Inline-стили в Blade

- **Объём:** 1564 атрибута в partials (шапка и подвал: `#FCFEF9` ×758, `#8B949D` ×241, `#212322` ×151) и 662 в страницах, из них 317 в `lot`.
- **Повторы:**
  - строка «ключ–значение» лота: `grid 2 колонки; gap 16; padding 10|12px 0; border-bottom 1px #D4D9D9; 14|15px/1.35` — 20 раз;
  - обёртка секции лота: `max-width 1496; padding 56px 40px 0` — 7 раз;
  - H2 лота: `24/1.2/700/−.01em` — 5 раз;
  - шкала грейда: `flex 1; h36; r8; border #D4D9D9; 13px/500`, активная — `#212322`/mint/700 — 12 раз;
  - чипы «Подборки»: `h44; px18; border; r22; 14px` — 6 раз;
  - строки распределения оценок — 5 раз;
  - утилиты кабинетов: `margin-top: 12px` ×58, `6px` ×48, `4px` ×41, `color: #636563` ×28, иконки `16/18/20px`.
- **Inline, перебитый CSS через `!important`:**
  - радиус поиска и кнопки «Войти» 8 → 999;
  - кегль поиска 14 → 16;
  - инфострока `#8B949D` → `--muted` на светлом фоне;
  - активный пункт навигации: inline `border-bottom: 3px #FFF500` заменён на `::after` 6px «язычок»;
  - колонки подвала (`flex`) → `grid`.

---

## 2. Переиспользуемые блоки

Обозначения: **Экраны** — ключи манифеста. «Все» — все 93. «Кабинеты» — `buyer*` и `seller*` (39). «Диско» — `releases*`, `artists*`, `masters*`, `labels*` (16). «Чекаут» — `cart`, `cart-empty`, `checkout*`, `pickup-*`, `order-detail`.

Колонка «nuxt» — кандидат на ветке `redesign` **по имени файла**, содержимое не сверялось.

### 2.1 Каркас

#### UiMzSiteHeader — десктопная шапка
- **Экраны:** все, кроме `home-mobile`. Шапка `index` — без мобильной части. **nuxt:** `HomeHeader`, `layout/HeaderPanel`.
- **Разметка:** `header.narrow-header.desktop-header > .header-infobar > div(span.r-hide-s + nav[aria-label="Для кого"])` + `.header-panel > .r-hm(a>img.brand-logo, .r-search, .r-icons) + nav.r-nav`.
- **Инфострока:** светлый фон (`mint`). Текст 12/16 `--muted`, padding 12 по вертикали. Ссылки через gap 20. Активная аудитория — чёрная. Маркетинговая фраза скрыта ≤1100.
- **Панель:** `#212322`, текст mint, r12, ширина `calc(100% - 80px)`, max 1416.
  - Строка `.r-hm`: padding `26px 32px 10px`, gap `16px 28px`.
  - Логотип 189×35 (≤540 — 134, в панели 124).
- **Навигация `.r-nav`:** padding `0 32px 0 249px` (выравнивание под поиск), gap 24. Пункт h48, 14/600, mint. Активный — жёлтый текст плюс `::after` 6px жёлтый «язычок» r `5 5 0 0` с выносом −4px. Ховер и фокус — жёлтый текст и растущее подчёркивание 2px. ≤800 — горизонтальная прокрутка без переноса.
- **Иконки `.r-icons`** (Заказы, Избранное, Корзина, + «Сообщения» для авторизованных): min-w 56, h44, колонка с gap 3, 11px. Ховер — жёлтый и фон `#fff50020` r10, иконка ×1.13. Счётчик — см. `UiMzCounter`.
- **«Войти»:** ml 8, h44, px 20, r999, жёлтый, 14/700, gap 8. Ховер `#FFDF32` с подъёмом −3. ≤540 подпись `.r-lbl` скрыта, padding 0 10.
- **Адаптив:**
  - ≤1100 — ширина −64, `.r-hm` padding `22px 24px 10px`, навигация 24;
  - ≤800 — ширина −48, padding 20. На страницах с `.header-stack` десктопная шапка скрыта и показана `UiMzMobileHeader`;
  - ≤540 — ширина −32, `.r-hm` padding `16px 12px 8px`, gap `14px 8px`, навигация gap 20, инфострока 11px.
- **Пропсы:** `activeSection` (вместо хака `nth-child(2)`), `audience`, `user` (гость или авторизован → «Войти» или «Сообщения» + бейдж), счётчики избранного, корзины и сообщений.

#### UiMzHeaderSearch — поиск в шапке
- **Экраны:** все. **nuxt:** `layout/HeaderSearch`, `layout/MobileSearchField`.
- **Разметка:** `.r-search > input + button > img.search-mark`.
- **Стиль:** `flex: 1 1 320px`, h44 (в мобильной шапке 46), r999, фон mint. Input 16px (мобильный 14, ≤374 — 13), padding 0 16.
- **Кнопка:** 56 px (в мобильной 52), жёлтая, иконка 32×28 (≤540 — 30×26). Ховер `#FFDF32`, иконка поворачивается на −14° и увеличивается ×1.15, при нажатии ×.9. Фокус — кольцо 2px внутрь (offset −5).
- **Плейсхолдеры:** «Поиск по названию, коду, дискографии» на десктопе, «Найти пластинку, CD, аппаратуру» на мобильном.

#### UiMzMobileHeader — мобильная шапка
- **Экраны:** все, кроме `index`. **nuxt:** `MobileHeader`, `layout/MenuTrigger`.
- **Разметка:** `header.mobile-header > .wrap > .mobile-brandline(a>logo, span слоган, [a.header-messages-mobile], button.menu-trigger) + .r-search`.
- **Стиль:** `#212322`, padding-bottom 14, тень `0 1px 0 #ffffff0d`.
  - Строка с логотипом: h58, gap 14, логотип 139 (≤374 — 125).
  - Слоган «МУЗЫКА, КОТОРАЯ ИМЕЕТ ВЕС»: 9px/1.35, .07em, `#B5BEB7` (≤374 — 8px). Скрывается, если показан значок сообщений и ширина ≤374.
- **Кнопки:** `.menu-trigger` 40×40, круг, рамка `#525852`, иконка 23. «Сообщения» 40×40, рамка `#ffffff38`.
- **Видимость:** ≤800 показана, на десктопе скрыта.

#### UiMzStickyHeader — закреплённая шапка
- **Экраны:** все (её создаёт `presentation.js`). Отдельный вариант — `lot`. **nuxt:** в `HomeHeader`.
- **Десктоп:** клон `.header-panel` в `fixed` контейнере, z48. Радиус `0 0 12px 12px`, тень `0 4px 18px #1115`, `.r-hm` padding по вертикали 10, без навигации. Появляется, когда исходная шапка ушла за верх экрана. Анимация `mz-from-top` 380ms.
- **Мобильный:** `.mz-sticky-mobile` — только поиск и кнопка меню. Фон `#212322`, padding `max(8px, safe-top) 12px 8px`, gap 9.
- **Лот:** `.compact-shell` (`.compact-panel`, радиус `0 0 14px 14px`, `.r-hm` padding 12) плюс `.dock-info` — см. `PurchaseDock`.
- **Как переносить:** компонент с пропом `compact` и IntersectionObserver на исходной шапке. Клонировать DOM, как делает `presentation.js`, не нужно.

#### UiMzBottomNav — нижнее меню
- **Экраны:** все, кроме `index` (92 экрана, 15 копий partial, отличаются только активным пунктом). **nuxt:** `BottomTabBar`.
- **Разметка:** `nav.mobile-bottom > a.mobile-nav-item[.current] > span.mobile-nav-icon>svg + подпись [+ .bubble]`. Пункты: Главная, Каталог, Избранное, Корзина, Кабинет.
- **Две реализации:**

| Свойство | A (каталог) | B, D (главная, кабинеты, диско) |
|---|---|---|
| z-index | 45 | 35 |
| Высота | `calc(70px + safe)` | пункт h48 |
| Padding | 5 / `5px+safe` | `8px 6px 8px+safe` |
| Тень | — | `0 -3px 18px #21232208` |
| Подпись | 10/570 | 10/500, цвет muted, у активного — black/600 |
| «Пилюля» иконки | 44×28, r999 | 42×29, r14 |
| Иконка | 22 | 22 |

  Общее: фиксировано снизу, 5 колонок, фон mint, `border-top: line`. Активная, наведённая и нажатая «пилюля» — жёлтая.
- **Ниже:** `body` получает `padding-bottom: calc(72–76px + safe)`.

#### UiMzMobileMenu — шторка меню
- **Экраны:** `home-mobile` (`.mobile-drawer`). На остальных `menu-trigger[data-panel=menu]` открывает `mz-panel` со списком `.menu-links` — только в JS автономного просмотра. **nuxt:** `MobileMenu`.
- **Шторка:** `dialog` фиксирован снизу, ширина `min(100%, 560px)`, max-h 88dvh, радиус `24 24 0 0`, padding `24px 20px calc(24px + safe)`.
  - Заголовок 23px + `.drawer-close` 40, tint.
  - Сетка категорий: 3 колонки, gap `20px 8px`. Плитка `.catalog-choice` 11px, иконка 58.
  - Ссылки: mt 28, `border-top: line`, строки min-h 48, 15px, `border-bottom: line`.
- **Список `.menu-links`:** строки с padding 12 0, разделитель line, начертание 650.

#### UiMzSiteFooter — подвал
- **Экраны:** все (28 копий partial, отличаются только URL-ключами). **nuxt:** `HomeFooter`, `layout/SocialLinks`.
- **Разметка:** `footer > div > div(5 колонок) + div(копирайт + nav.mz-footer-documents)`.
- **Коробка:** `#212322`, r16, ширина `calc(100% - 80px)`, max 1416, mb 40, padding `36px 32px 24px`.
- **Сетка:** `minmax(210px, 1.25fr) repeat(3, 1fr) minmax(156px, .85fr)`, gap 28.
  - Колонка бренда: логотип 164 первым (`order: -1`), подпись 14/1.5, max 220.
  - Заголовки колонок 14/700 steel. Ссылки 14/1.5 mint, gap 8.
- **Соцсети `.social-link`:** 40×40, круг, фон mint. «Дзен» — чёрный с рамкой `#3B3E3D`. Ховер — жёлтый (Дзен — `#3B3E3D`).
- **Нижняя строка:** mt 28, pt 20, `border-top: #3B3E3D`, 12/16 steel. Документы — 2 колонки, ссылки `#E0E5DF`, ховер жёлтый.
- **Адаптив:**
  - ≤1100 — сетка в 4 колонки, бренд на всю строку горизонтально;
  - ≤800 — ширина −48, padding `28px 24px 22px`, 2 колонки (gap `28px 24px`), документы в 1 колонку;
  - ≤540 — ширина −32, mb 24, padding `28px 20px 20px`, соцсети на всю строку.
- **Отличие home-mobile:** при ≤800 через `[style*=…]`: ссылки 13px, логотип 151×28, колонки по 50%.

#### UiMzBackToTop — кнопка «наверх»
- **Экраны:** все. **nuxt:** `layout/BackToTop`.
- **Стиль:** `fixed`, right `max(16px, (100vw - 1500px)/2)`, bottom 24, 46×46, круг, рамка `#D1D6CF`, фон mint, тень `0 3px 18px #16191620`. Иконка 20, stroke 2.
- **Поведение:** появляется после `scrollY > 320` (opacity, translateY 8 → 0). Ховер — жёлтый фон и рамка.
- **≤800:** right 12, bottom `calc(82px + safe)` — над нижним меню.

#### UiMzSupportDialog — окно поддержки
- **Экраны:** все. Открывается через `[data-ui-open="mz-support"]` («Написать в поддержку», «Не пришёл код?», `support@muzilla.ru` в FAQ и кабинетах). **nuxt:** нет.
- **Разметка:** `dialog.mz-support > button.mz-support-close + h2 + form(label>input ×2, label>textarea, button.mz-support-send)`.
- **Коробка:** ширина `min(510px, 100% - 32px)`, padding 24, r20, рамка `#D5DAD4`, тень `0 20px 60px #151a1645`, подложка `#15191694`.
- **Содержимое:**
  - H2 clamp(24px, 4vw, 30px) / 1.14 / −.035em;
  - закрытие 40, круг, `#EEF1EB` (ховер `#E3E8E0`), позиция 14/14;
  - подписи 14/650, gap 5;
  - поля: padding `9px 11px`, r9, рамка `#D5DAD4`, фон `#FFF`, 16/1.35, textarea min-h 90;
  - кнопка: h44, r999, жёлтая, 15/700, ховер `#F1E800`.
- **≤600:** лист снизу, радиус `18 18 0 0`, padding `19px 15px calc(18px + safe)`.

#### UiMzToast — уведомления
- **Экраны:** `.mz-toast` — A (32 экрана), `.toast` — главная и диско (18), `.favorites-notice` — избранное (4). **nuxt:** нет.

| Вариант | Позиция | Вид |
|---|---|---|
| `.mz-toast` | right 24, bottom 24 (≤800: right 16, bottom `140px + safe`) | r12, `#212322`, 14px, padding `10px 16px`, тень `0 4px 20px #21232230`, z80 |
| `.toast` главной | по центру снизу 24 (≤800 `84px + safe`) | r10, рамка `#707770`, padding `14px 22px`, z40 |
| `.toast` диско | по центру снизу 28 | r99, padding `12px 20px`, 13px, выезд снизу на 20px, z100 |
| `.favorites-notice` | по центру снизу 22 (≤800 `80px + safe`) | r16, padding `8px 12px 8px 16px`, кнопка «Вернуть» (жёлтая пилюля), закрытие `favorites-round` |

- **Предложение:** один компонент с действием (undo) и закрытием, позиция над нижним меню на мобильном.

### 2.2 Навигация и заголовки

#### UiMzBreadcrumbs — хлебные крошки
- **nuxt:** `Breadcrumbs`, `HomeBreadcrumbs`.
- **Шесть реализаций:**

| Класс | Экраны | Стиль | ≤800 |
|---|---|---|---|
| `.breadcrumb` | `catalog*`, `favorites*`, `login*`, `stores`, `store*`, `seller-contact` | 14px muted, gap 9, margin `22px 0`, ховер — подчёркивание | 13px, margin `16px 0 10px` |
| `.info-crumb` | `about`, `article`, `news`, чекаут, `import-guide`, `sell`, `tariffs`, `registration*` | 14px `#535953`, gap 10, mb 18 | 13px, mb 12 (в чекауте 14) |
| `.faq-crumbs` | `faq`, `support` | 14px `#555B57`, gap 8, mb 22, разделитель 13px (повёрнутая стрелка) | 13px, mb 13 |
| `.crumbs` (диско) | диско | 13px muted, gap 8, padding `26px 0 22px`, иконка 12 | 13px/1.5 (через `#app`) |
| `.crumbs` (кабинет) | кабинеты | 13px, text2, mb 6. Это **текст, а не ссылки** | — |
| inline | `lot` | 13px `#636563`, gap `4px 8px`. Справа — артикул, просмотры, «Поделиться» | ≤640 — без переноса, горизонтальная прокрутка |

- **Предложение:** один компонент `items[]` с последним пунктом `aria-current`, 13–14px muted, gap 8, разделитель — chevron 12–13. Слот справа — для меты лота.

#### UiMzPageTitle — заголовок страницы
- **Состав:** H1 + счётчик («N результатов») + слот действий.
  - Диско: `.page-title` flex between, gap 24, mb 26; `.title-count` 14 muted mt 9. ≤800 кнопка становится иконкой 40×40.
  - Кабинет: `.top` flex between, align end, gap `12px 16px`: крошки + `.h1` + подзаголовок `muted small` + `.row` (кнопка, колокольчик).
  - Каталог: голый H1 (mb 28, ≤800 16).
- **Размеры H1** — в 1.5.

#### UiMzSectionHeader — заголовок секции со ссылкой «Все»
- **Экраны:** `index`, `home-mobile`, `*-detail`, `news`, `lot`, кабинеты (`.card-h.rb`).

| Вариант | Стиль |
|---|---|
| Главная `.section-title` | flex between, gap 16, mb 22 (≤800 16). H2 28. Ссылка `.textlink` 14/600 с иконкой-стрелкой 20, gap 14 (≤800 12px, gap 6, без переноса) |
| Диско `.section-heading` | mb 24, подзаголовок 14 muted. `.text-link` 600, gap 8, ховер — подчёркивание |
| Новости `.ed-feed-heading` | H2 clamp(25px, 3vw, 36px) + `.ed-sort` |
| Кабинет `.card-h` | 18/700, mb 12, ссылка `small`, без переноса |

- **Пропсы:** `title`, `subtitle`, `link {to, label}`, слот действий, `level`.

#### UiMzTabs — вкладки и переключатели
- **nuxt:** `ui/MzTabs`, `ui/MzTabBadge`.
- **Три вида:**

| Вид | Где | Стиль |
|---|---|---|
| **pill** | главная `.tab` (`index`, `home-mobile`) | padding `10px 16px`, 14/1.4, рамка line, r999. Активная — чёрная. ≤540 — без переноса, прокрутка |
| pill | `.favorites-tabs` | min-h 44, px 16, 650, счётчик 13px. ≤800 px 10, 13px |
| pill | `.shop-tab` | min-h 42, px 14, 15/650. Счётчик-пилюля tint → на активной жёлтый, 12px |
| pill | `.section-nav a` (диско) | padding `11px 22px`, 15px, r99. Активная чёрная/600, ховер — чёрная рамка |
| pill | `.ed-filters`, `.co-mode`, `.favorites-list-tabs` | min-h 40, `aria-pressed` → чёрная |
| **underline** | диско `.tabs` (деталки) | gap 28, `border-bottom: line`, 15px muted. Активная — black/650 + полоса 3px r3. ≤800 gap 23 |
| underline | кабинет `.tabs a` | gap `4px 24px`, padding `12px 0`, 500 text2. Активная — 700 + полоса 3px. Ховер — растущая полоса 2px. ≤640 — прокрутка |
| **segmented** | `.auth-methods`, `.reg-roles` | фон `#EDF0EB`, r999, padding 4–5, кнопки min-h 42, 14–15/650–700. Активная — жёлтая |
| segmented | `.view-switch` (диско) | tint r99 p4, кнопки 32 круг. Активная — mint + тень `0 1px 4px` |

- **Пропсы:** `variant: pill | underline | segmented`, `items[{label, count, to | value}]`, `v-model`.

#### UiMzLoadMore и UiMzPagination
- **«Показать ещё»:**

| Где | Стиль |
|---|---|
| Каталог `.load-row` | `.pill.secondary` по центру, mt 32 |
| Главная `.load` | tint + рамка line, h44, ширина 256, r999, 15/600. ≤800 на всю ширину |
| Диско `.load-more` | `.btn` по центру, mt 32, + `.catalog-end` 12px muted |

- **Номера страниц:** диско `.pager` — кнопки 38 (≤800 34), круг, 13px, текущая чёрная. Новости `.ed-pagination` — `.info-btn` 44×44, текущая чёрная.
- **nuxt:** `ui/MzPagination`, `HomePagination`.

### 2.3 Элементы управления

#### UiMzButton
**nuxt:** `ui/MzButton` (PrimeVue, `color="accent"`).

Варианты в макете:

| Класс | Где | Высота | r | Padding | Шрифт | Фон / рамка | Состояния |
|---|---|---|---|---|---|---|---|
| `.cart-button` | A: каталог, лот, избранное, магазин | min 44 (лот 52) | **12** (в шапке магазина 999) | 8 12 | 14/700, lh 1.18, gap 7 | жёлтый | ховер затемнение `inset #21232210`. `.is-added` — чёрная (ховер `#383B39`). Disabled — muted на tint |
| `.pill` | A: тулбары, фильтры | min 42 (у активных фильтров 34) | 999 | 0 16 | 14/650 | mint + рамка line | ховер tint. `.secondary` — фон tint. `[aria-pressed=true]` — чёрная |
| `.btn` | B: главная | 46 | 999 | 0 22 | 600, gap 12 | жёлтый | ховер `brightness(.93)`. В герое `.outline` — `rgba(252,254,249,.16)`, рамка .24, текст mint. ≤800 h38, 11px |
| `.info-btn` | A-info: контентные, чекаут, регистрация | min 46 | 999 | 9 19 | 15/700 | `.primary` жёлтая (ховер `#EEE600`); `.secondary` прозрачная + рамка `#ffffff53` (на тёмном); `.outline` рамка `#C7CCC7` (ховер `#E9EDE7`) | disabled `#656C65` на tint |
| `.btn` | C: диско | min 44 | 999 | 0 21 | 14/600 | tint (ховер `#E2E6E1`); `.yellow` (ховер — кольцо 4px `rgba(255,245,0,.17)`); `.dark`; `.line` | `.small` 36, 13px, px 15. Disabled opacity .5 |
| `.btn` | D: кабинеты | 48 | 999 | 0 20 | 15/600, рамка 1.5 | `.btn-primary` жёлтая/700; `.btn-outline` рамка black (ховер — чёрная заливка); `.btn-dark`; `.btn-oy` (на тёмном: рамка mint, текст жёлтый) | `.btn-sm` 36, 13px, px 14 |
| `.auth-submit` / `.auth-provider` | login | min 48 | 999 | — | 15/700 | жёлтая (ховер `#F2E800`) / рамка `#D5DAD4` (ховер `#EDF0EB`) | disabled `#E8EBE6` / `#5E655E` |
| `.mz-support-send` | все | 44 | 999 | 8 15 | 15/700 | жёлтая (ховер `#F1E800`) | — |
| `.co-promo-submit` | чекаут | 44 | **10** | 0 14 | 14/700 | чёрная (ховер `#3C423E`) | disabled — mint + рамка `#BDC5BD` |
| «Написать продавцу» (inline) | `lot` | 48 | **12** | 0 16 | 15/600 | прозрачная, рамка 1.5 black | — |
| `.store-go` | `stores` | 35 | 999 | 0 11 | 13px | tint → жёлтая при ховере карточки | — |
| `.rank .btn` | главная | 42 | 999 | — | 14px, between | tint → жёлтая у `.dark` и при ховере | — |
| `.co-summary-link` | чекаут | min 44 | 9 | 7 12 | 14/650 | прозрачная → ховер mint + рамка | — |

Общая анимация (interface-motion): подъём −2px при ховере, при нажатии `translate 1px; scale .97`. У жёлтых и `.info-btn` при ховере тень `0 5px 14px #15181535`.

**Предложение:**
- `variant: accent | dark | outline | secondary(tint) | ghost | on-dark`, `size: sm 36 | md 44 | lg 48`, `block`, `icon-left/right`, `loading`.
- Радиус везде 999. Решить с дизайнером `.cart-button` r12 и кнопку «Написать продавцу» на лоте.

#### UiMzIconButton — круглые кнопки-иконки
- **Где:**

| Элемент | Размер | Вид |
|---|---|---|
| `.panel-close` | 43 | tint |
| `.drawer-close`, `.auth-close`, `.mz-support-close` | 40 | `#EDF0EB` / `#EEF1EB` |
| `.icon-btn` (диско) | 40 | tint, ховер жёлтый |
| `.favorites-round` | 44 | mint + рамка line, ховер tint + чёрная рамка |
| `.co-icon-btn` | 42 | прозрачная, ховер tint |
| `.menu-trigger` | 40 | рамка `#525852`, на тёмном |
| `.faq-clear` | 36 | tint |
| `.hero-step` | 38 | рамка `#fcfef965`, фон `#212322a0`, ховер жёлтый |
| `.record-control` | 40 | — |
| `.bell` (кабинет) | 44 | **квадрат r8**, рамка line |

- **Пропсы:** `size 36 | 40 | 44`, `variant tint | outline | ghost | on-dark`, обязательный `aria-label`.

#### UiMzFavoriteButton — «сердце»
| Класс | Где | Размер | Активное состояние |
|---|---|---|---|
| `.fave` | lot-tile | 36, круг, mint, иконка 22×20, top/right 8 | заливка иконки жёлтым. В избранном — тень `0 2px 5px #21232226`, ховер tint |
| `.heart` | главная | 32 (≤800 home-mobile — 34), mint | path: заливка жёлтым, обводка чёрным |
| `.fav-btn` | диско | 32 (≤800 — 30) | ховер **и** активное: **фон** жёлтый, сердце залито чёрным |
| На обложке лота | `lot` | 44, рамка line, top/right 12 | — |
| В блоке «Купить» | `lot` | 52, рамка line | — |
| `.dock-favorite` | док лота | 44, рамка line, ховер tint + чёрная рамка | — |
| `.mz-store-save-button` | магазин | 40, рамка `#D4D9D9`, top/right 10 | заливка иконки жёлтым |

- **Предложение:** один компонент, `size`, `variant: overlay | outline`, `pressed`. Нужно выбрать одно активное состояние: жёлтая заливка иконки (A, B, магазины) **или** жёлтый фон (C).

#### UiMzTextLink — текстовые ссылки
| Класс | Стиль |
|---|---|
| `.textlink` (главная) | 14/600 + стрелка 20 |
| `.text-link` (диско) | 600, gap 8, ховер — подчёркивание |
| `.extra-values` / `.more-options` | 14/650 · 13/600, подчёркивание offset 3 |
| `.co-text-action` | 600, ховер `#555C55` |
| `.auth-text-action` | 14/650, подчёркивание `.22em`, min-h 44 |
| Ссылки лота (inline) | 13px muted с подчёркиванием · 14/600 с подчёркиванием |
| `.ed-jump` | 15/700 + стрелка |

- **Пропсы:** `size`, `muted`, `underline`, `arrow`.

#### UiMzInput, UiMzField, UiMzTextarea — поля ввода
**nuxt:** `ui/MzInput`, `ui/MzFormField`, `ui/MzTextarea`.

| Класс | Где | Высота | r | Рамка | Фон | Шрифт |
|---|---|---|---|---|---|---|
| `.input` | кабинеты | 46 | 8 | line | mint | 15px. Фокус — кольцо 2px black, offset 1. Подпись `.field label` 13 text2, mb 6 |
| `.reg-section input` / `select` | registration, checkout-guest | 46 | 11 | `#CCD3CC` | `#FFF` | 16/1.25. Подпись 14/650, `small` 13. Disabled — `#EDF0EB`, плейсхолдер `#6B726D` |
| `.auth-input` | login | min 50 | 12 | `#D5DAD4` | `#FFF` | 16px. Фокус — чёрная рамка. `.auth-phone` — префикс «+7» 650. `.auth-password` + кнопка «глаз» 42 |
| `.co-main input` | чекаут | 45 | 10 | line | mint | inherit, padding 10 12 |
| `.price-group input` | фильтры | 40 (в листе 44/16px) | 10 | line | mint | 15px |
| `.favorites-dialog-fields input` | избранное | 44 | 10 | line | mint | — |
| `.dialog-body input` | диско | — | 10 | line | mint | padding 12 |
| `.mz-support input` | все | — | 9 | `#D5DAD4` | `#FFF` | 16/1.35 |
| `.share-field` | лот | — | 10 | line | mint | padding `10px 12px` |
| textarea | `.mz-write-seller` 16px p12 r10; `.lot-edit-description` min-h 96; кабинет inline h96 | | | | | |

- **Предложение:** `UiMzField` (label, hint, error, `required`) + `UiMzInput`:
  - `size md 46 | lg 50 | sm 40`, r12 (`--radius-control`), рамка line, шрифт **16px** (без зума на iOS);
  - слоты префикса и суффикса — «+7», «глаз», иконка;
  - ошибка — рамка `#9E3B31`, текст `#91362D`, 14px.
- **Решить:** фон поля белый или mint. Сейчас в комплекте оба.

#### UiMzSearchField — поле поиска «пилюлей»
| Класс | Где | Стиль |
|---|---|---|
| `.store-search` | `stores`, `store*` | min-h 44, r999, рамка line, px 14, gap 9, иконка 18, input 15px, ширина `min(100%, 320px)`. ≤800 на всю ширину |
| `.favorites-search` | `favorites*` | min-h 46, px 15, input 16px |
| `.local-search` | диско | 44, px 16, gap 12, ширина 440, иконка 19 muted, input 14 (≤800 16, h46) |
| `.faq-search` | `faq` | 50 (≤800 46), рамка `#CBD0CC`, фон `#FFF`, ширина 420, кнопка очистки 36 tint |
| `.co-search` | `cart` | **прямоугольник** 45, r10 |

- **Пропсы:** `size`, `clearable`, `v-model`.

#### UiMzSelect — выпадающий список
- **Глобально (`interface-arrows.css`):** у любого `select:not([multiple])` своя стрелка — svg 16px справа 14 (`--mz-select-end`), `padding-inline-end` 38. ≤350 — 11 / 10.
- **Варианты:**

| Класс | Стиль |
|---|---|
| `.select-wrap select` (A) | min-h 44, r999, рамка line, mint, padding `0 35px 0 16px`, 14/650 |
| `select` (C) | без рамки, прозрачный, 14px, max-w 180. Подпись «Показывать» 13 muted (≤800 скрыта) |
| `.ed-sort select` | 41, r999, рамка `#C9D0C9`, фон `#F6F8F4` |
| `select.input` (D) | 46, r8 |
| `.reg-section select` | 46, r11, фон `#fff` |

- **nuxt:** `ui/MzDropdown`, `MzDropdownSimple`, `MzCitySelect`.

#### UiMzCheckbox, UiMzCheckline, UiMzRadioCard
- **Нативный чекбокс:** `accent-color: #212322`, 18×18 (в избранном 16, в соглашениях регистрации 17).
- **`.checkline` (A):** grid `18px 1fr auto`, gap 9, счётчик `small` 13 muted. В мобильном листе: min-h 40, px 8, r8, выбранный — фон tint и 650.
- **`.checkline` (C):** flex, gap 9, 13px, min-h 22, счётчик 11 muted справа.
- **`.store-filter .checkline`:** min-h 39.
- **Согласия:** `.auth-consent` (20px 1fr, 13/1.45), `.reg-agreements` (19px 1fr, 14/1.45).
- **Кабинет `.chk`:** flex, gap 12, padding 8 0.
- **Радио-карточки `.co-payment-options label`:** min-h 60, padding 9, r10, рамка line, выбранная — `:has(:checked)` чёрная рамка. `small` 13 muted. 2 колонки.
- **nuxt:** `ui/MzCheckbox`, `CustomCheckbox`.

#### UiMzQuantity — счётчик количества
- **`.co-quantity` (cart):** h33, min-w 86, рамка line, r8, кнопки 28 цвета `#727972`, 17px. ≤800: 30×58, кнопки 19.
- **Кабинет `seller-lotadd`:** две `.btn-sm` «–/+» и `.input`.
- **nuxt:** `seller/ProductQuantityCounter`.

### 2.4 Бейджи, счётчики, рейтинги

#### UiMzBadge — статус заказа и лота
- **Основа `.st`:** inline-flex, h26, px 10, r6, 12/600, без переноса. ≤640 — с переносом, высота авто, padding `4px 10px`.
- **Цвета:** `st-success` / `danger` / `attention` / `progress` — из `status-colors.css`. Старые `st-on` / `wait` / `off` / `hot` — см. 1.3.
- **Другие формы:** `.co-status` — пилюля r999, padding `6px 12px`, 14/700. `.promo-status` — r999, padding `3px 8px`, 12px, `data-status`.
- **Экраны:** кабинеты (`st-success` ×16, `st-hot` ×8, `st-attention` ×6, `st-progress` ×5), `order-detail`, `seller-promo*`.
- **nuxt:** `ui/MzBadge` (positive / negative / progress / warning).
- **Решить:** соответствие `st-on`/`st-wait`/`st-hot` новой шкале.

#### UiMzMediaBadge — метка на обложке
| Класс | Где | Стиль |
|---|---|---|
| `.lot-badge` | A | bottom/left 8, r5, mint, padding `4px 7px`, 12/650, max-w `calc(100% - 16px)` |
| `.badge` | B | r4, 11/1.4/600, padding `4px 7px`. ≤800 (home-mobile) — 9px, bottom/left 6 |
| `.image-tag` | C | r4, 11/1.3/600, обрезка многоточием. ≤800 — 10–12px |

- **Предложение:** один компонент: 12/600, r5.

#### UiMzCounter — числовые бейджи
- **Где:**

| Класс | Размер / вид |
|---|---|
| `.bubble` | h17, r999, 10/750 |
| `.mz-favorites-count` | h16, 10/700 |
| `.header-unread` | h16 |
| `.co-header-count` | h17, 11/750 |
| `.cnt` (кабинет) | h16, r8, 10/700 |
| `.cnt2` (кабинет, меню) | h20, r10, 11/700 |
| `.mobile-fav-count` | h15, 9px |
| `.cab-fav-count` | h16 |
| `.filter-count` | min-w 23, padding `2px 6px`, 12px |
| счётчики вкладок `.shop-tab span` | tint → жёлтый на активной |

  Все, кроме отмеченных, — жёлтые с чёрным текстом.
- **Предложение:** один компонент `size sm 16 | md 20`, позиционирование задаёт родитель.

#### UiMzChip — метки и фильтры
| Где | Стиль |
|---|---|
| Активные фильтры `.active-filters .pill` | min-h 34, px 12 |
| `.filter-chip` (C) | tint, r99, padding `7px 12px`, 12px, крестик 14 |
| `.meta-chips span` (C) | r99, 12px, рамка line, padding `5px 11px` |
| `.standalone-tags` | tint, r99, padding `7px 13px`, 13px |
| «Подборки» на лоте (inline) | h44, px 18, r22, рамка line, 14px |
| Состояние на лоте (inline) | h36, px 14, r8: «Б/У» — чёрная, грейды — рамка black с подписью muted и значением 700 |
| Кабинетные `.chip` / `.chip-dark` | h36, px 14, r8, рамка black |
| `.profile-badge` | tint, r8, padding `7px 12px`, 12px |
| `.rank .num` | tint, r4, 12px muted |

- **nuxt:** `ui/MzChip`.

#### Другие метки
- **Надзаголовки (eyebrow):**
  - `.eyebrow` B: 11px, .1em, uppercase, 600; в герое — пилюля `#ffffff16` + рамка `#ffffff25`, padding `7px 13px`;
  - `.feature .eyebrow` — жёлтая, r4;
  - `.ed-cover-label` / `.ed-article-tag` — жёлтые, r5, min-h 30, 12/800, .04em, uppercase;
  - `.ed-rubric` — 12/800, uppercase, `#4B554D`;
  - `.card-type` (C) — 11px, uppercase, точка 5px steel;
  - `.eyebrow` (C) — 11px, 1px, uppercase, точка 6px black.
- **«Проверенный продавец» (лот, inline):** рамка black, r6, padding `3px 8px`, 12/600, жёлтая точка 14 с галочкой.
- **Присутствие `.shop-presence`:** точка 8, `#7D8480`, онлайн — `#2B7C55`, текст 14/650.

#### UiMzRating — оценка
| Где | Стиль |
|---|---|
| `.rating` (A) | звезда 15, заливка жёлтая, обводка `#655E12` .9; 13px |
| `.rating-star` (B) | 16, заливка и обводка жёлтые |
| `.store-rating` | звезда 16, обводка `#756E00`, значение 14/750, подпись 13 muted |
| `.shop-review-stars` | 15 |
| Лот | ★★★★★ текстом 20px, ls 2px (сводка) · 16px, ls 2, серые `#D4D9D9` (отзыв). Плашка продавца: чёрный фон, значение жёлтое, 700 |
| `.dock-reviews` | 13 muted, значение black |

- **nuxt:** `RatingStars`, `RatingSummary`.
- **Предложение:** `UiMzRating(value, count, size, variant: inline | pill)`.

#### UiMzRatingBars — распределение оценок
- **Лот (inline):** подпись 64px, трек 8px r4 `#EEF1EE`, заливка `#212322`, число 40px, 13px.
- **Магазин `.shop-rating-row`:** grid `65px 1fr 22px`, это кнопка-фильтр (`aria-pressed`, ховер tint, r8, min-h 36). `progress` 7px, трек `#DFE3DD`, заливка `#B6A914`.
- **Решить:** один цвет заливки. Клик-фильтр — опционально.

### 2.5 Карточки

#### ProductCard — карточка лота
**nuxt:** `ProductCard` (перевёрстан на этапе 2), `HomeProductCard`, `HomeNewProductCard`, `HomeRecommendedProductCard`, `WishlistCard`, `seller/SellerProductCard`.

Владелец продукта считает, что это один компонент. **Это так для каталога, рекомендаций, магазина и избранного** — у них общий класс `.lot-tile`. Главная (`.product`) и кабинет (`.tile`) свёрстаны отдельно и отличаются:

| Параметр | Главная `.product` (`index`, `home-mobile`) | Каталог `.lot-tile` (`catalog*`, `login*`, `lot` → рекомендации, `store*`, `seller-contact`) | Избранное `.lot-tile.favorites-card` (`favorites`, `favorites-list`) | Кабинет `.tile` (`buyer`, `seller-lots*`) |
|---|---|---|---|---|
| Обложка | `.cover` 3/4, r12 (≤800 home-mobile — 14), tint, `object-fit: cover` | `.lot-media` 3/4, r12, tint, плейсхолдер — иконка 42 | `.favorites-cover` (ссылка) 3/4, r12 | `.cover` 3/4, r12, плейсхолдер `.disc` (пластинка с жёлтым центром) |
| Метка | `.badge` r4, 11px | `.lot-badge` r5, 12/650 | — | `.st` абсолютно left/top 8 (inline) |
| Избранное | `.heart` 32 | `.fave` 36 | `.fave` 36 + тень, `aria-pressed=true` | — |
| Цена | `.price` **24/1.25/700**, mt 12 (≤540 22, ≤374 21) | `.lot-price` **25/1.2/795**, −.03em (≤600 23) | `.lot-price` | `.pr` **18/800**, mt 12 (`.g2` — 15) |
| Строка формата | `.format` 12/1.4, ls .025em, muted, mt 5 | `.lot-meta` 13 muted, min-h 19 | — | — |
| Заголовок | `h3 > a` **16/1.4/500**, 2 строки, min-h 45 | `h2.lot-title` **16/1.35/650**, 2 строки, min-h 2.7em, ссылка растянута на всю карточку | `.favorites-title` **16/1.3/700**, без ограничения строк, ховер — подчёркивание | `.ttl` 500, 2 строки |
| Доп. строка | `.edition` 14/1.45 muted | — | `p` ×2, 13 muted | `small muted` (3 строки) |
| Продавец | `.seller` 13/1.5, перенос, gap `4px 8px`, имя 600, звезда 16 | `.seller-line` 13px, `strong` 650, звезда 15, `margin-top: auto` | — | — |
| Город | `.city` 13 muted, mt 4 | `.lot-city` 13 muted (в магазине пустой и скрыт) | — | — |
| Действие | **нет** | `.cart-button` во всю ширину, mt 10 (в магазине 12) | `.favorites-actions`: `.cart-button` 13px + `.favorites-round` 44 «в список», либо `.favorites-unavailable` | `.btn-outline.btn-sm.lot-edit-link` |
| Внутренний отступ | 0 | `.lot-body` padding `10px 8px 0` (≤600 — 2px по бокам) | `.favorites-card-content` padding `10px 0 0` | 0 |
| Ховер | `::before` inset −8, **r20**, фон mint, рамка line, тень `0 5px 18px rgba(…,.09)`, только `pointer: fine`; ≤540 inset −5, r17 | `::before` inset −8, **r17**, рамка line, тень `0 5px 19px #21232216` (ещё на `:focus-within`); ≤600 inset −4 | как каталог | подъём −4px (`.lk .tile`) |
| Подъём | −4px (motion) | −4px | −4px | −4px |

**Сетки:**

| Сетка | Колонки и gap | Переходы |
|---|---|---|
| Главная `.products` | 6, gap `32px 24px` | 5 (≤1350) → 4 (≤1100, `28/20`) → 3 (≤800, `24/16`) → 2 (≤540, `26/12`). home-mobile ≤800 — 2 |
| Каталог `.lot-grid` | 5, gap `28px 24px` | 4 (≤1460) → 3 (≤1160) → 3 (≤800, `24/12`) → 2 (≤600) |
| Рекомендации | 6 | 5 → 4 → 3 → 2, те же пороги |
| Избранное | 6, gap `26/24` | 5 (≤1400) → 4 (≤1100) → 3 (≤800) → 2 (≤600) |
| Магазин `.shop-grid` | 6 | 5 (≤1460) → 4 (≤1180) → 3 (≤800) → 2 (≤600) |
| Кабинет `.grid` | `auto-fill minmax(190px, 1fr)`, gap 20 | ≤640 — 150/12, ≤800 — 2 |

Дополнительно: `.r-reco` на лоте при ≤640 превращается в горизонтальную ленту 156px со scroll-snap.

**Рекомендация:**
- Один `ProductCard`, эталон — `.lot-tile`: он закрывает больше всего экранов, и на нём построены рекомендации, магазин и избранное.
- Пропсы: `variant: default | favorite | compact(cabinet)`, `showCart`, `showSeller`, `showCity`, `showMeta`, слот `actions`.
- `UiMzCardGrid` с пресетами колонок `withSidebar` (5→4→3→3→2) и `full` (6→5→4→3→2).
- **Решить с дизайнером:**
  - цена 24/700 или 25/795;
  - заголовок 500 или 650;
  - сердце 32 или 36 и его активное состояние;
  - радиус ховера 17 или 20;
  - нужна ли кнопка корзины на главной;
  - строки `.format` + `.edition` на главной против одной `.lot-meta`.

#### DiscoCard — карточка релиза, мастер-релиза, исполнителя, лейбла
- **Экраны:** диско (`releases`, `masters`, `artists`, `labels` и их `-detail` → «Похожие», «Все релизы»), `favorites-discography` (пустое состояние). **nuxt:** `ReleaseCard`, `MasterReleaseCard`, `ArtistCard`, `LabelCard`.
- **Разметка:** `article.product[data-kind] > a.media[.logo](img + span.image-tag) + button.fav-btn + .card-content(h3>a.card-link, .card-artist, .card-meta)`.
- **Стиль:**
  - обложка 3/4, r12 (≤800 11), tint. У лейбла `.logo` — фон `#F1F3EF`, `contain`, padding 18;
  - заголовок 16/1.4/600, 2 строки, min-h 45 (≤800 14→16, min-h 47 через `#app`);
  - `.card-artist` 14 в одну строку; `.card-meta` 13 muted, mt 5; `.card-bottom` 12 muted.
- **Ховер:** `::before` inset −8, r20, mint, рамка line, тень `0 5px 18px #21232217`. ≤800 inset −5, r17.
- **Вид «список» `.list-mode`:** grid `72px 1fr`, разделитель line, без `.image-tag`, сердце 28 на обложке.
- **Сетки:** `.products` 5 → 4 (≤1400) → 3 (≤1150) → 3 (≤800, `26/16`) → 2 (≤600, `25/12`). `.full-grid` 6 → 5 → 4 → 3 → 2.
- **Отличия по `data-kind`:** releases — `image-tag` + исполнитель + мета; artists и masters — без исполнителя; labels — логотип.
- **Общее с ProductCard:** обложка, ховер, заголовок в две строки, сердце. Можно вынести базу `UiMzCardFrame` + `UiMzCover`.

#### StoreCard — карточка магазина
- **Экраны:** `stores` (`.store-card` в `.mz-store-save-card`), `favorites-shops` (`.lot-tile.favorites-card.favorites-shop-card`: квадратная обложка, `contain`, padding 22). **nuxt:** `SellerCard`, `HomeSellerCard`.
- **`.store-card`:** колонка, min-h 184, padding 19, рамка line, r16, mint. Ховер — рамка `#A9AFAC`, тень `0 5px 25px #21232210`, `.store-go` жёлтая.
  - `.store-card-main`: gap 15, mb 18. Аватар 67, r14, tint, рамка line.
  - `.store-name` 21/770/1.18, −.022em. `.store-location` 14 muted, mt 5.
  - Подвал: `border-top: line`, pt 12, `.store-stat` 14/640 + `.store-rating` + кнопка `.store-go`.
  - Кнопка «в избранное» 40, абсолютно 10/10, у содержимого отступ справа 34.
- **≤800:** padding 14, min-h 152, аватар 57 r11, имя 18.
- **Сетка:** 3 → 2 (≤1180) → 1 (≤600), gap 20 (≤800 12).
- **Две разных разметки одной сущности** (каталог магазинов и избранное) — свести в одну.

#### StoreHero — шапка магазина
- **Экраны:** `store`, `store-reviews`, `store-info`, `seller-contact`.
- **Стиль `.shop-hero`:** padding 24, рамка line, r16, flex between, gap 26.
  - `.shop-ident`: аватар 96, r17, gap 22.
  - `.shop-title` 39. `.shop-meta` 14 muted: рейтинг-кнопка + присутствие.
  - `.shop-actions`: «В избранное» (`.pill`), «О магазине» (`.pill`), «Написать продавцу» (`.cart-button`, r999), высота 44.
- **≤800:** колонка, padding 14. Аватар 68, r12. Действия — сетка `max-content 1fr`, 13px, высота 42.

#### SellerSummaryCard — продавец на лоте
- **Экраны:** `lot` (`#seller`), `.dock-seller`. **Сейчас только inline.**
- **Блок:** рамка line, r16, padding 20.
  - Заголовок «Продавец» 18/700.
  - Аватар 56 tint + рамка line. Имя 17/700, бейдж «Проверенный продавец».
  - Плашка рейтинга (чёрная, значение жёлтое) + число отзывов. Город 14 muted.
  - Три ссылки-строки: padding 12 0, 14/600, разделители line, стрелка.

#### NewsCard — новости
- **Экраны:** `index`, `home-mobile`, `news`, `article`. **nuxt:** `HomeNewsCardBig`, `HomeNewsCardSmall`, `HomeNewsSection`, `news/`.

| Вариант | Где | Стиль |
|---|---|---|
| `feature` | главная | min-h 380 (≤800 340/250, ≤540 320), r16, градиент снизу, eyebrow жёлтая, H3 28/1.15 (≤540 25), мета 13 `#C2C8C2`. Ховер — картинка ×1.045 |
| `story` | главная | flex, gap 18, рамка line, r12, padding 12. Картинка 88×78 r8 (≤1100 64, ≤800 64×64 r10). H3 18/1.35 (≤800 14–16). `.dark` и ховер → тёмная, eyebrow жёлтая |
| `.more-news` | главная | tint, r8, min-h 52, 14/600 + круглая стрелка 28. Ховер — тёмная, круг жёлтый |
| `.ed-cover` | новости | grid `.85fr 1.25fr`, min-h 440, r19, тёмная. H2 clamp(30px, 3.5vw, 53px). Фото со scale при ховере. ≤800 — фото сверху, aspect 1.75 |
| `.ed-brief` | новости | grid `94px 1fr`, padding 10, r14, картинка aspect 1.05 r9. H3 17/1.28. Ховер — рамка и тень |
| `.ed-card` | новости, статья | рамка line, r14, картинка 1.48, padding `13px 13px 14px`, рубрика + H3 17 + мета внизу |

- **Сетки:** `.ed-grid` 4 → 3 (≤1000) → 2 (≤800); `.ed-briefs` 3 → 1 (≤800); `.news-grid` (главная) `7fr 5fr` → `1fr 1fr` (≤1100) → 1 (≤800).

#### CategoryTile — плитка категории
- **Экраны:** `index`, `home-mobile`, шторка home-mobile. **nuxt:** `HomeCategoriesRatings`.
- **Плитка `.category`:** кнопка-колонка, gap 10, 13/1.35. `.cat-icon` 60×60, r14, tint, иконка 32, stroke 1.5.
  - Ховер, фокус и активная — жёлтый фон, подпись 600.
  - ≤1350 — 56/30; ≤540 — 56, r12, 12px.
- **Сетка `.categories`:** 12 колонок, gap 12, padding `28px 0 36px`. ≤1100 — горизонтальная прокрутка колонками 86px; ≤540 — 80px.
- **home-mobile ≤800:** `grid-auto-flow: column`, колонки 72px, scroll-snap, иконка 56 r16, подпись 11/1.3 с переносом.
- **В шторке `.catalog-choice`:** 11px, иконка 58.
- **Каскад:** размер иконки в CSS переписан трижды (54 → 72 → 60). Итог — 60.

#### RankCard — «Категории и рейтинги» (только главная)
- **Стиль `.rank`:** padding 24 (≤1350 18), рамка line, r16.
  - H3 14/.035em, иконка `.rank-symbol` 44, r12, tint.
  - Строки `a.row`: padding 10 0, 14px, разделители line, число `.num` tint r4 12px.
  - Кнопка `.btn` tint 42.
- **Ховер, `:focus-within` и `.dark`:** карточка чёрная, иконка и кнопка жёлтые.
- **Сетка:** 4 → 2 (≤1100). На home-mobile ≤800 — горизонтальная лента колонками `calc(100% - 48px)` со scroll-snap.
- **Переиспользование:** только главная, но вариант `.dark` повторяет тёмную карточку кабинета и `faq-support`.

#### HeroSlider — главный баннер
- **Экраны:** `index`, `home-mobile`. **nuxt:** `HomeImageGallery`.
- **Разметка:** `section.hero.hero-carousel > .hero-slide[.on] ×3 (img.hero-photo + .hero-copy(eyebrow, h1|h2>em, p, .actions)) + .slides(button.hero-step, точки, button.hero-step) + .hero-label`.
- **Коробка:** mt 24, r16, min-h 368, `#151A18`. Слайды — в одной ячейке grid.
- **Текст `.hero-copy`:** padding `38px 48px`, низ `max(58px, 3.4vw)`, max-w 680. Абзац 16/1.5 `#D4D9D9`, max 400, margin `18px 0 24px`.
- **Действия:** gap 12, `.btn` + `.btn.outline`.
- **Точки:** 8×7 r8 `#ffffff8c`, активная 26 жёлтая. Кнопки-шаги 38. Блок по центру, bottom 8 (≤600 — справа 12, bottom 6).
- **Подпись «MUZILLA / STRUCTURE OF SOUND»:** 10px, .12em, `#CBD1CB`, скрыта ≤1100.
- **Анимация:** въезд и выезд на ±40px за 480ms.
- **Адаптив:**
  - ≤1100 — padding текста 36;
  - ≤800 (index) — min-h 350, padding 30;
  - ≤540 — min-h 380, r12, фото по горизонтали 65%, padding `24px 20px`;
  - **home-mobile ≤800** — min-h **238**, padding 20, H1 28, абзац 12px, кнопки 38/11px.

  Две утверждённые компоновки дают разную высоту баннера на одной ширине.

#### InfoCard и контентные блоки
- **Экраны:** `about`, `sell`, `tariffs`, `import-guide`, `registration*`, `404`.
- **`.info-hero`:** тёмная, r20, min-h 390, grid `1.07fr .93fr`, текст padding 48 слева, H1 clamp. ≤800 — 1 колонка, r16.
- **`.info-stats`:** 2 колонки, плитки `#EEF1EB` r14 padding `18px 24px`, число 32/−.04em.
- **`.info-cards`:** 4 → 2 (≤1080) → 1 (≤540), gap 15. Карточка: рамка line, r16, padding 20.
  - `.info-icon` 40, r11, tint (в `.step-cards` жёлтая). H3 18/1.28, текст 16/1.48 `#4D544E`, ссылка 14/700 внизу.
- **`.info-callout`:** `#EBEEE8`. **`.seller-terms`:** рамка. Обе r16, padding `22px 26px`, flex between + `.info-btn`.
- **`.tariff-card`:** `#EDF0EB`, r17, padding 28, число clamp(50px, 7vw, 92px). `.tariff-feature` — тёмная, число жёлтое.

#### UiMzEmptyState — пустые состояния
| Класс | Экраны | Стиль |
|---|---|---|
| `.empty-lots` | `catalog-empty`, `favorites-discography` | tint, r16, padding `56px 22px`, по центру, `strong` 20px, `p` muted, кнопка |
| `.favorites-empty` | избранное | padding `38px 18px`, иконка 30 |
| `.empty-state` | диско (JS) | рамка line, r16, padding `56px 24px`, иконка 46 muted, `p` max 360 |
| `.co-empty` | чекаут | `co-panel`, H2 mb 12, `.info-btn.primary` |
| `.empty` | главная 48px muted; кабинет `40px 12px` text2 | |
| `.faq-empty` | FAQ | рамка, r14, padding 24 |

- **nuxt:** `WishlistEmpty`, `ErrorState`.
- **Пропсы:** `icon`, `title`, `text`, `action`, `variant: tint | outline | plain`.

### 2.6 Фильтры и тулбары

#### FilterSidebar и UiMzFilterGroup — сайдбар фильтров
- **Экраны:** `catalog*`, `login*` (каталог под окном входа), `stores` (`.store-filter`), диско (`.sidebar`). **nuxt:** `CatalogSidebar`, `StoresSidebar`, `DiscoFilters`, `LabelDiscographyFilters`.
- **Раскладка `.catalog-layout`:** `216px minmax(0, 1fr)`, gap 24. ≤800 — блоком, сайдбар скрыт.
- **Шапка:** A — `.filter-heading` (H2 21/1.1, min-h 44, pb 8); C — `.filter-top` 18/600.
- **Группа `details.filter-group`:**
  - A: `border-top: line`, padding 15 0; `summary` 16/680 + `.filter-count` + chevron 16 (повёрнут, когда раскрыто);
  - C: padding 18 0, `summary` 15/650.
- **Варианты в группе:** `.filter-options` (gap 10, mt 12; C — gap 12, pt 14), `.checkline` (см. 2.3), «Показать ещё» (`.extra-values` / `.more-options`).
  - `.price-group`: 2 поля «От/До», подписи 13 muted.
  - `.price-range`: двойной слайдер, трек 2px чёрный, ползунки 16 чёрные, высота 30.
  - `.alphabet` (C): 6 колонок, кнопки h28 r7 12px, выбранная — жёлтая/700.
  - `.categories-list` (C): кнопки min-h 42 r9 13px, активная — тёмная, счётчик жёлтый.
- **Низ:** `.filter-actions` — «Все фильтры» (`.pill`) и сброс (`.pill.secondary`). В магазинах — `.store-clear` на всю ширину, disabled muted.
- **«Все фильтры» на десктопе** открывает `mz-panel` с формой в 2 колонки.

#### FilterSheet — фильтры на мобильном
- **A `dialog.mz-panel.filter-panel` ≤800 — лист снизу:** высота `100dvh - 64px`, r `24 24 0 0`.
  - Шапка: padding `14px 20px 12px`, H2 26/−.025em.
  - Группы min-h 48. Чекбоксы-строки 40, выбранная — tint.
  - Цена: поля 44/16px.
  - Закреплённый низ: кнопки 46. «Показать N» (`[data-show-results]`) растягивается, r999, 15px. Сброс в disabled — tint.
  - Магазины: высота авто, max `100dvh - 64px`.
- **C `.filter-dialog`:** панель справа, ширина 480, высота 100dvh, r `20 0 0 20`, padding 24, закреплённые шапка и низ.
- **nuxt:** `MobileFiltersOverlay` (в доке этапа 3 отмечена проблема гидрации).
- **Предложение:** один компонент с `placement: bottom | right`, общий для каталога, магазинов и диско.

#### ListToolbar — счётчик, поиск, сортировка, кнопка фильтров
- **A `.catalog-toolbar`:** flex between, перенос, gap 12, mb 24, min-h 44.
  - `.result-count` 15 muted. `.filter-mobile` (`.pill.secondary`, только ≤800). `.select-wrap`.
  - ≤800: счётчик на всю ширину 14px, `order: 3`.
  - Магазины добавляют `.store-search`, магазин — `.shop-toolbar`.
- **C:** `border-top: line`, padding `22px 0 24px`. Слева `.local-search`, справа `.sort-tools` (gap 18: per-page, sort, `.view-switch`). ≤800 — без рамки, на всю ширину, `.filter-mobile` (tint, r99, padding `9px 13px`, 12–14/600).
- **Избранное:** `.favorites-toolbar` (поиск + «В наличии» + сортировка) + `.favorites-results` muted.
- **Отзывы магазина:** `.shop-reviews-toolbar` + `.shop-review-actions` (селекты, ≤480 на всю ширину).
- **Активные фильтры:** `.active-filters` — чипы с крестиком, mt −8, mb 22.
- **nuxt:** `MobileSortOverlay`.

### 2.7 Диалоги

#### UiMzDialog — модальные окна
**nuxt:** `ui/MzModal` (из памяти: `UiMzModal`, PrimeVue, `darkModeSelector: false`).

| Класс | Экраны | Ширина | r | Padding | Подложка | Мобильный вид |
|---|---|---|---|---|---|---|
| `dialog.mz-panel` | A (32 экрана): корзина-панель, меню, «Все фильтры», зум, «О магазине» (`.shop-info-panel` 720) | `min(620px, 100% - 32px)` | 20 | шапка `18px 24px` (закреплена, H2 23, закрытие 43 tint), содержимое `20px 24px 24px`, низ закреплён `12px 24px` | `#10131280` | ≤600 padding по бокам 16; фильтры → лист |
| `.auth-dialog` | `login*` | `min(500px, 100% - 32px)` | 24 | 36 | `#1519168C` | ≤600 лист, r `22 22 0 0`, padding `26px 20px` |
| `.mz-support` | все | 510 | 20 | 24 | `#15191694` | ≤600 лист, r18 |
| `.co-pickup` | `checkout*`, `pickup-*` | `min(660px, 100% - 32px)` | 17 | шапка `17px 20px 12px` (закреплена), содержимое `15px 20px 18px` | `#15181788` | ≤800 лист, r16 |
| `.favorites-dialog` | `favorites*` | 450 | 18 | 20 | `#21232285` | — |
| `.promo-dialog` | `seller-promo*` | 650 | 16 | 22 | `#21232285` | ≤380 padding 13 |
| `dialog` (C) + `.zoom-dialog` 850 + `.filter-dialog` | диско | 540 | 20 | 28 | `#10151266` + blur 3 | `.filter-dialog` — справа |
| `dialog#dialog` | главная | 480 | 16 | 28 | `#0008` | ≤800 padding 24 |
| `.mobile-drawer` | home-mobile | 560 | 24 сверху | `24px 20px` | — | лист |
| `.modal` | кабинеты, «Стать продавцом» | — | — | `.card` внутри | `rgba(33,35,34,.6)` | **это не `<dialog>`, а div с классом `.open`** |

- **Общее:** `body:has(dialog[open]) { overflow: hidden }`. Анимация — в 1.12.
- **Предложение:**
  - `size: sm 450–510 | md 620–660 | lg 720–850`;
  - `mobile: sheet | center`, `placement: center | right`;
  - слоты `header`, `footer` (закреплённые), единые подложка, тень, кнопка закрытия.

#### Наполнение диалогов
- **AuthForm (`.auth-*`, внутри диалога):** способы входа (segmented), поля (`.auth-field` gap 8, подпись 14/650), согласие, «Забыли пароль», `.auth-submit`, разделитель «или» (линии `#D9DFD7`, 13px), провайдеры VK и Яндекс в 2 колонки, «Зарегистрироваться», статус `.auth-status` (`#EDF0EB` r12, ошибка — `#FFF0ED`).
- **AuthCodeInput (`.auth-code-*`):** 6 ячеек 50px r10, 21/700, скрытый input поверх. Ошибка — рамка `#BF4944`, «Отправить повторно».
- **WriteSellerForm (`.mz-write-seller`, `seller-messages.css`):** экраны `lot`, `seller-contact`, кабинеты. Получатель — tint-плашка r12. Textarea 16px. Кнопка `.cart-button` справа (≤480 на всю ширину). Ошибка `#983D35`.

### 2.8 Панели, списки, таблицы

#### UiMzPanel — карточка-контейнер
**nuxt:** `ui/MzCard`.

| Класс | Где | Стиль |
|---|---|---|
| `.card` | кабинеты | рамка line, r16, padding 20 (≤800 16), mint. `.dark` / `.acc` — тёмные, значения жёлтые |
| `.co-panel` | чекаут | r16, padding `21px 23px` (≤800 `13px 12px`, r13). `.co-summary` — tint, закреплена top 20 |
| `.reg-section` | регистрация | r17, padding `23px 26px` (≤800 `17px 14px`), фон `#fff6`. H2 24 с жёлтым номером 33 r9 |
| `.doc-main section` | `import-guide` | r15, padding `20px 24px` |
| `.shop-info-section` | `store-info` | r14, padding `16px 18px` |
| Блоки лота (inline) | `lot` | r16, padding 20, рамка line. «Купить» + тень `0 8px 24px rgba(…,.06)`; карточки состояния — padding 24 |
| `.availability` | диско | r16, padding `20px 22px` |
| `.faq-nav` | FAQ | r16 |
| `.rank`, `.info-cards > *`, `.store-card`, `.shop-hero` | — | r16 |
| Фоновые | `.favorites-lists` (tint r16), `.reg-side` / `.doc-nav` (`#EDF0EB` r16, закреплены top 18) | |
| Тёмные | `.faq-support`, `.ed-discography`, `.tariff-feature`, `.hero` кабинета | |

- **Предложение:** `UiMzPanel(variant: outline | tint | dark, padding: md 20 | lg 24, sticky?)`, на мобильном padding 14–16.

#### UiMzKeyValue — пары «ключ–значение»
| Где | Стиль |
|---|---|
| Лот, inline: «О лоте» / «Характеристики» | grid 2 колонки, gap 16, padding 10\|12 0, line, 14\|15/1.35; ключ muted, значение 500 |
| `.grading` (лот) | `minmax(95px, 1fr) 2fr`, `dt` 700, `dd` muted |
| `.facts` (диско) | grid 2×2, gap `18px 28px`, `dt` 12 muted, `dd` 14 |
| `.identifier-grid` | — |
| `.kv` (кабинет) | flex between, padding 8 0, line |
| `.co-amounts` | `dt` `#505850`, `dd` 650 справа |
| `.shop-info-rows` | `max-content 1fr`, gap `10px 18px` |
| `.seller-stat-totals`, `.promo-status-totals` | flex between, `border-top` |

- **Предложение:** `layout: rows | grid | inline`, `dense`.

#### ReviewCard и ReviewSummary — отзывы
- **Экраны:** `lot` (inline), `store-reviews`, `seller-stat`. **nuxt:** `ReviewCard`, `ReviewsList`, `UserReviewCard`.
- **Отзыв на лоте:** padding 20 0, разделитель line. Аватар 40 tint, имя 14/600, дата 13 muted. Звёзды 16. Текст 15/1.55. «Лот: …» 13 muted.
- **`.shop-review-card`:** padding 20, рамка line, r15. Подпись flex between, `time` 13 muted. Звёзды 15. Текст mt 10.
- **Сводка:**
  - лот: число 48/800 + «из 5» 16 muted, звёзды 20, примечание 13, затем `UiMzRatingBars`;
  - магазин `.shop-review-summary`: padding 20, r15, число 42/780/−.045em.
- **Раскладка:** лот — flex `340px | 520px`, gap `32px 48px`; магазин — grid `minmax(220px, 310px) 1fr`, gap 25.
- **Сортировка:** на лоте — пилюли `data-review-order`, в магазине — селекты.

#### CheckoutItem и OrderSummary — товар в заказе и итог
- **Экраны:** чекаут, `order-detail`. **nuxt:** `cart/`, `checkout/`, `Orders/`.
- **`.co-group-heading` (по продавцу):** подпись «Продавец» muted, H2 21, мета 13, кнопка «Купить у продавца» (`.info-btn.outline` 39). Разделитель line.
- **`.co-item`:** обложка 72 (≤800 56), 3/4, r8. Название 16/700 (ссылка). `p` 14 muted. Цена 21 (≤800 17). Количество, удаление `co-icon-btn`. ≤400 — grid в 4 колонки.
- **`.co-delivery`:** tint, r11, padding `12px 14px`, grid `иконка | текст | кнопка «Изменить»`.
- **`.co-summary`:**
  - `co-amounts`, промокод `.co-promo` (поле 44 + кнопка, статус ошибки или применения);
  - итог `.co-total` 29/−.035em;
  - «Оформить выбранное» `.info-btn.primary` min-h 48, текст и стрелка разнесены;
  - вторичные ссылки `.co-summary-link`.
- **Раскладка `.co-layout`:** `1fr minmax(312px, 364px)`, gap 22. 970–801 → `1fr 300px`. ≤800 — 1 колонка.

#### Кабинеты: каркас и блоки
**Экраны:** кабинеты. **nuxt:** `profile/`, `seller/`, `ChatWindow`.

**CabinetLayout (`.lk`):**
- Раскладка: flex, gap 24, pt 24, pb 48. При 801–1100 — поля 32 по бокам.
- **`.side`:** `flex: 0 0 336px`, рамка line, r16, padding 12.
  - Пункты меню: h44, px 12, r8, 500. Активный — чёрный/mint/600, иконка жёлтая. Ховер tint.
  - `.cnt2` справа. `.sep` — линия. `.out` («Выйти») — muted.
- **Переключатель ролей `.roles`:** колонка, gap 8, pb 12, `border-bottom`.
  - `.role`: padding `10px 12px`, рамка line, r12. Иконка `.mi` 36, круг, tint. Подпись `small` 12 text2.
  - Активная `.on` — чёрная, `.mi` `#3B3E3D`, иконка жёлтая.
  - `.addsel` («Стать продавцом») — пунктир 1.5 steel, при ховере сплошная чёрная.
- **`.mtog` / `.mnav`** (≤900): кнопка-раскрывашка h44 r8 рамка; меню раскрывается под ней. ≤900 сайдбар на всю ширину, роли в строку. ≤800 роли сеткой 2×, мельче (иконка 30, 12/10px).
- **`.lk-main`:** колонка, gap 20: `.top` (крошки, H1, подзаголовок, кнопки, `.bell` 44 r8 с `.cnt`), затем `.tabs` (underline), затем `.lk-panel-content` (gap 20, анимация появления).

**Блоки внутри:**

| Блок | Стиль |
|---|---|
| CabinetHero `.hero` | тёмная, r16, padding `28px 32px`. `.hl` 13 steel. `.hnum` 64/800 жёлтое (≤800 44). `.hsub` 13. `.hk` — показатели с `border-left: #3B3E3D`, `b` 26/800. Декор `.dots` (svg 260). Кнопки `.btn-primary` + `.btn-oy` |
| Metric `.metrics` / `.metric` | сетка `auto-fit minmax(220px, 1fr)`, gap 16. `.mi` 48 круг tint, `.ml` 13 text2, `.mv` 28/800 (≤800 24). `.acc` — тёмная. Аналоги: `promo-metrics` (3 колонки, `strong` clamp(22px, 2.4vw, 32px)), `seller-stat-metrics` |
| ListRow `.rx` | flex, gap 12, padding 12 0, line. `.hot` — левая полоса 4px чёрная + tint + r `0 8 8 0`. ≤800 текст на всю ширину, кнопки 12px |
| DataTable `.tbl` | `th` 13/500 text2 на tint, padding `10px 12px`. `td` padding 12, line. `.thumb` 44 r6. **≤640** — каждая строка карточкой: рамка, r12, padding `8px 12px`, `td::before { content: attr(data-l) }` |
| Chat `.chat` | список `.dlg` (аватар `.av` 40 steel, точка 8, активный tint) + `.msgs` (tint r12 p16 gap 10). `.bub` (r12, padding `10px 14px`, рамка line; `.me` чёрная справа; max 75%, ≤640 90%). `.send`: input + кнопка |
| Note `.note` | рамка 1.5 black, r12, padding 16, tint, flex с иконкой |
| ProgressBar `.bar` | 8px, r4, tint + рамка line, заливка чёрная |
| BigValue `.big` | 40/800, в `.dark` — жёлтое |
| Формы `.fg` | `auto-fit minmax(240px, 1fr)`, gap 16; `.field` |
| Промокоды `.promo-*` | строка grid из 5 колонок → 4 (≤1350) → 2 (≤1050); статусы; `promo-dialog` |
| Статистика `.seller-stat-*` | период (2 даты + кнопка), гистограмма `.sales-chart-bars` (`--sales-columns`, сетка 25%), легенда |
| LotEditor `.lot-edit-*` | контекст (tint r12); фото — сетка `minmax(165px, 1fr)`, 3/4 r10; загрузка — пунктир `#B5BDB5` r12, кнопка-пилюля → жёлтая при ховере |

### 2.9 Блоки лота (только `lot`)

**Gallery:**
- Миниатюры `.r-thumbs`: колонка 68px, gap 10, 3/4, рамка line, активная чёрная.
- Главное фото `.r-main`: r12, tint, рамка line, `cursor: zoom-in`, сердце 44.
- ≤800 — миниатюры строкой под фото с прокруткой. Зум — `mz-panel` + `.zoom-nav`.
- Аналог в диско: `.detail-media .cover` (r16, `.zoom-label`) + `.gallery-thumbs` 48×64 r8 + `.zoom-dialog`.
- **nuxt:** `Product/Gallery`, `Product/ZoomImage`.

**LotTitleBlock:** H1 34 + ссылка на исполнителя (круг 44 чёрный с жёлтыми инициалами 15/800, имя 16/700, подпись 13 muted; ≤800 32, подпись скрыта).

**BuyBox `#buy`:** цена 40/800/−.02em; доставка 14 muted; «В наличии»; `.cart-button` 52 + сердце 52; «Написать продавцу»; гарантия 13 muted с иконкой. **nuxt:** `Product/BuyButton`.

**ShippingDetails:** `details.shipping-details` (панель) — 4 строки (иконка + 14/600 + 13 muted).

**ConditionScale:** две карточки (Пластинка, Конверт): грейд 32/800 + шкала из 7 сегментов (активный чёрный) + описание 14/1.55 muted.

**Tracklist:**
- лот `.track-layout`: 2 колонки, gap 36. H3 16 с нижней рамкой 2px чёрной. `.track-row` grid `26px 1fr auto`, padding 12 0, line;
- диско `.tracklist`: таблица, `td` padding 11 0, номер 45, длительность 60.
- **nuxt:** `Product/Tracklist`.

**Description:** 16/1.6, max 760 + `.pill.description-toggle`. **nuxt:** `Product/DescriptionCollapse`.

**PurchaseDock:**
- Десктоп: `fixed` сверху под компактной шапкой. `.dock-info` grid `1.3fr 1fr auto`, gap 20, padding `10px 20px`, рамка line, r14, тень. Миниатюра 42×56 r6, продавец через `border-left`. Цена 22. `.cart-button` min-w 190. Сердце 44.
- ≤800: над нижним меню (`bottom: 70px + safe`), на всю ширину без радиуса, 2 строки, цена 18.
- Появляется, когда `#buy` ушёл за верх экрана.

---

## 3. Состав страниц

### Главная — `index`, `home-mobile`
- **Блоки:** SiteHeader (index без мобильной шапки) / MobileHeader + MobileMenu (home-mobile, без десктопной), HeroSlider, CategoryTile ×12, SectionHeader + Tabs (pill) + ProductCard (вариант главной) + LoadMore, NewsCard (`feature`, `story`, `more-news`), RankCard ×4, SiteFooter, BottomNav (home-mobile), BackToTop, SupportDialog, Toast, простой диалог `#dialog`.
- **Только здесь:** `.hero-label`, лента рейтингов со scroll-snap, `.demo-note` (в CSS есть, в Blade не используется).

### Каталог — `catalog`, `catalog-filters`, `catalog-empty`; `login*` как фон
- **Блоки:** Breadcrumbs, PageTitle, FilterSidebar + FilterGroup + PriceRange, ListToolbar (`.select-wrap`, `.filter-mobile`), Chip (активные фильтры), ProductCard + CardGrid (`withSidebar`), LoadMore, EmptyState (`.empty-lots`), FilterSheet, Dialog (`mz-panel`: корзина, меню, все фильтры), Toast.
- **Только здесь:** логика `.filter-group.advanced` (скрытые группы «Исполнитель / Год / Страна / Лейбл» под «Все фильтры»).

### Лот — `lot`
- **Блоки:** Breadcrumbs (со слотом меты), Gallery, LotTitleBlock, Chip (состояние), KeyValue (О лоте, Характеристики), панель-ссылки (r12 со строками), BuyBox, SellerSummaryCard, ShippingDetails, Description, ConditionScale, Tracklist, Chip (подборки), ReviewSummary + RatingBars + ReviewCard + Tabs (pill-сортировка), ProductCard (рекомендации, `full`), PurchaseDock + StickyHeader (compact), WriteSellerForm, Dialog (зум).
- **Только здесь:** ConditionScale, PurchaseDock, ссылка на исполнителя с инициалами. Остальное строится из общих блоков, но сейчас свёрстано inline.

### Магазины — `stores`, `store`, `store-reviews`, `store-info`, `seller-contact`
- **Блоки:** Breadcrumbs, PageTitle (`.stores-title`), FilterSidebar (город), ListToolbar + SearchField, StoreCard + сетка, FilterSheet; StoreHero, Tabs (`.shop-tab`), ProductCard (`shop-grid`), ReviewSummary + RatingBars (кликабельные) + ReviewCard, Dialog (`.shop-info-panel`: Panel + KeyValue), WriteSellerForm.
- **Только здесь:** `.shop-presence`, `.shop-market-link`.
- **Хак в CSS:** `.stores-page` отменяет `nth-child(2)` в навигации шапки.

### Избранное — `favorites`, `favorites-list`, `favorites-shops`, `favorites-discography`
- **Блоки:** Breadcrumbs, PageTitle, Tabs (pill со счётчиками), панель «Мои списки» (Panel `tint` + Tabs pill + Button), ListToolbar (SearchField, Checkbox «В наличии», Select), ProductCard (вариант `favorite`), StoreCard (`favorites-shops`), EmptyState, Toast (с «Вернуть»), Dialog (`favorites-dialog`: списки с чекбоксами и полем).
- **Только здесь:** управление списками.

### Корзина и оформление — `cart`, `cart-empty`, `checkout`, `checkout-guest`, `pickup-saved`, `pickup-search`, `pickup-map`, `order-detail`
- **Блоки:** Breadcrumbs (`info-crumb`), PageTitle (`co-heading`), Panel, CheckoutItem, OrderSummary, SearchField (прямоугольный), Checkbox (выбор лотов), Quantity, UiMzField (`co-fields`, 2 колонки), RadioCard (оплата), Dialog (`co-pickup`: варианты ПВЗ, Tabs `co-mode`, поле поиска, карта), EmptyState, Badge (`co-status`), KeyValue (`co-info-grid`). Для гостя — регистрация (`reg-*`) внутри.
- **Шапка чекаута:** вариант с «Сообщениями» и счётчиком корзины `co-header-count`.
- **Только здесь:** макет карты `.co-map`, `.co-map-pin` — заглушка, заменяется виджетом СДЭК.

### Дискография — `releases`, `masters`, `artists`, `labels` и `*-detail*`
- **Блоки:** Breadcrumbs (`.crumbs`), PageTitle + Tabs (`section-nav`), ListToolbar (`local-search`, `sort-tools`, `view-switch`), FilterSidebar (`.sidebar`, `alphabet`, `categories-list`), DiscoCard + сетки + вид списком, LoadMore + Pagination, EmptyState, FilterSheet (справа); деталки — Gallery (cover + thumbs), eyebrow, IconButton (избранное, поделиться), Chip (`meta-chips`), KeyValue (`facts`), Panel (`.availability` + Button), Tabs (underline) + `tab-content`, Tracklist (таблица), KeyValue (`identifier-grid`), SectionHeader + DiscoCard (`full-grid`), Dialog (zoom, share), Toast.
- **Только здесь:** `.edition-table` (версии мастер-релиза: строки с раскрытием, подстроки на tint), профиль исполнителя или лейбла (`profile-badge`, `profile-kicker` 24 muted, `profile-stats` 28/600), `.release-tools`, `.no-photo-word`, `.media-placeholder`.

### Вход и регистрация — `login`, `login-phone`, `login-code`, `login-code-error`, `registration`, `registration-seller`
- **Блоки:** Dialog (`auth-dialog` поверх каталога), Tabs (segmented `auth-methods`), Field / Input (телефон, пароль), Checkbox (согласие), Button (`auth-submit`, провайдеры), AuthCodeInput, Toast или статус; регистрация — Breadcrumbs, PageTitle (`reg-heading`), Tabs (segmented `reg-roles`), Panel (`reg-section` с номером шага), Field, кнопки «Отправить код», Checkbox-соглашения, `reg-social`, закреплённый сайдбар `.reg-side` (этапы).
- **Только здесь:** ячейки кода, нумерованные шаги `reg-section`.

### Кабинет покупателя — `buyer`, `buyer-orders*`, `buyer-msg*`, `buyer-pay*`, `buyer-prof*`, `buyer-set*`
- **Блоки:** SiteHeader (`site-desktop` + «Сообщения»), MobileHeader (с сообщениями), CabinetLayout (роли, меню, `.top`, `.bell`, Tabs underline), CabinetHero, Panel (`.card`, `.dark`), ListRow (`.rx.hot`), DataTable, Badge (`.st`), ProductCard (`compact`, `.g2`), Chat-превью (`.dlg`), ProgressBar, Checkbox, KeyValue (`.kv`), Field / Input, Note, EmptyState.
- **Только здесь:** «Профиль заполнен на N%» (bar + `.chk`-шаги).

### Кабинет продавца — `seller`, `seller-lots*`, `seller-orders*`, `seller-msg*`, `seller-fin*`, `seller-stat*`, `seller-promo*`, `seller-shop*`, `seller-set*`, `seller-lotadd`, `seller-lotedit`
- **Блоки:** всё из кабинета покупателя, плюс Metric, ProductCard (`compact` с кнопкой «Изменить»), DataTable (заказы, выплаты), Chat (полный), Panel `.dark` + BigValue (финансы, «Доступно к выводу»), формы `.fg`, LotEditor, Quantity, Note (комиссия, YouTube).
- **Только здесь:** гистограмма продаж `seller-stats`, строки промокодов `promo-row`, `promo-dialog` с выбором лотов.

### Контентные страницы — `about`, `sell`, `tariffs`, `import-guide`, `news`, `article`, `faq`, `support`, `404`
- **Общие блоки:** Breadcrumbs (`info-crumb` / `faq-crumbs`), info-hero, info-stats, InfoCard, `info-callout` / `seller-terms`, Button (`info-btn`), NewsCard (все варианты), Tabs (pill `ed-filters`), Select (`ed-sort`), Pagination (`ed-pagination`), SearchField (FAQ), Panel (`faq-nav`, `faq-support` тёмная).
- **Только здесь:**
  - `.tariff-card`;
  - `.doc-grid` с закреплённым `.doc-nav` и таблицами `.doc-main` (шапка `#272A27`);
  - аккордеон `.faq-item` (min-h 58, кнопка `.faq-toggle` 32, раскрытый — фон `#F5F7F3`, кнопка жёлтая). Аккордеон можно сделать общим `UiMzAccordion`: та же механика в `.filter-group`, `.shipping-details`, `.doc-main details`;
  - статья: `ed-article`, `ed-lead`, `ed-prose` (19/1.65, max 73ch), меню «Поделиться» `ed-share`, `ed-discography`;
  - анимированная пластинка `.error-*` на 404;
  - декоративные `.art-vinyl`, `.about-art`, `.sell-art` (CSS-градиенты).

---

## 4. Что не переносить

| Что | Где | Почему |
|---|---|---|
| `.export-mode` и всё под ним (`.export-mode .mobile-bottom { position: static }`, `.export-mode .catalog .lot-tile:nth-child(4)::before`, пауза пластинки на 404, скрытие закреплённой шапки) | `catalog-1`, `interface-motion`, `cart-2` и др.; включается `?export` в JS автономного просмотра | Режим снятия скриншотов для макета |
| `preview-markers.css`, `js/demo/*` (`navigation.js`, `routes.js`, `preview-markers.js`, `checkout-bridge.js`), `[data-preview-screen-link]`, `.mz-preview-*` | только автономный просмотр | Аннотации и переходы между экранами макета |
| `data-go="buyer:orders"`, `data-go="cur:msg"` и подобные (10 страниц) | кабинеты, шапка кабинета | Навигация по макету. В Nuxt — обычные `NuxtLink` |
| `.demo` (переключатель ролей внизу кабинета), `.demo-note`, `.capture-active` | `buyer-1`, `index-1`, `releases-1` | Демо-панели |
| `presentation.js`: клонирование DOM шапки в `.mz-sticky-header` с пробросом событий в оригинал | все | Переписать как компонент (см. StickyHeader); клон ломает `id` и обработчики |
| Хак активного пункта `.header-panel .r-nav a:nth-child(2)` (всегда «Маркетплейс») и `nth-child(1)` в диско; затем постраничные отмены `.stores-page / .info-page / .faq-page … a:nth-child(2) { content: none }`; то же для инфостроки «Покупателям» | все базовые CSS | Активный пункт — через `aria-current` и проп |
| Inline-стили шапки и подвала + перебивающие селекторы `[style*="max-width:1496px"]`, `footer [style*="flex:1 1 160px"]`, `section[style*="padding:56px"]` и `!important` | partials, `catalog-1`, `lot-1`, `home-mobile-1` | Верстать классами Tailwind сразу с итоговыми значениями |
| Классы-крючки `.r-hm`, `.r-search`, `.r-icons`, `.r-lbl`, `.r-nav`, `.r-hide-s`, `.r-left`, `.r-gal`, `.r-info`, `.r-aside`, `.r-thumbs`, `.r-main`, `.r-reco`; `.r-bar` (в Blade не используется) | шапка, лот | Нужны только для переопределения inline-стилей |
| Повтор каркаса в 8 базовых CSS (`:root`, `@font-face`, шапка, подвал, нижнее меню) и 28 / 15 / 14 копий partials с хеш-именами | весь комплект | Один layout в Nuxt |
| Селекторы `#app …` и `[data-screen="…"]` для перебивки размеров | `releases-1`, `interface-motion`, `favorites`, `lot-editor` | Последствие наслоений; брать итоговые значения |
| `aria-disabled="true"` вместо `href`, если URL не передан; `inert` у форм без `action`; ключи `a-url-17` | все Blade | Механика генератора Blade |
| `data-ui-initial` (автооткрытие диалога: вход, избранное); `href="#auth-dialog"` у «Войти» | `login*`, `favorites-list` | В Nuxt вход — маршрут или стор состояния |
| `data-local`, `location.protocol === 'file:'`, хеш-состояние `#mz=…` | JS автономного просмотра | Только для открытия с диска |
| `.modal` / `.modal.open` (div вместо `<dialog>`) | кабинеты, «Стать продавцом» | Заменить на `UiMzDialog` |
| `html { scrollbar-width: none }` и `::-webkit-scrollbar { display: none }` для всей страницы | `releases-1`, `buyer-1`, `home-mobile-1` (≤800) | Прячет полосу прокрутки на десктопе, ухудшает доступность. Оставить только для горизонтальных лент |
| `.r-icons a { font-size: 0 }` (≤540), чтобы скрыть подписи иконок | шапка | Скрывать отдельной обёрткой подписи |
| Заглушка карты ПВЗ `.co-map` (svg + абсолютные пины `[data-map-point="east"]`) | `pickup-map` | Заменяется картой СДЭК |
| Обложки-заглушки `.disc` с inline `background: var(--steel) / var(--disc)` | кабинеты | Демо вместо фото; заглушка — общий плейсхолдер обложки |
| Две «утверждённые» главные `index` и `home-mobile` с разной геометрией на одной ширине (герой 350 против 238 при ≤800, H1 38 против 28) | главная | Не делать две страницы: одна адаптивная главная, мобильные значения из `home-mobile` с ≤800 (как этап 3 уже сделал для шапки) |

---

## 5. Сводный список компонентов

| # | Компонент | Группа | Экраны |
|---|---|---|---|
| 1 | UiMzSiteHeader | каркас | все, кроме home-mobile |
| 2 | UiMzHeaderSearch | каркас | все |
| 3 | UiMzMobileHeader | каркас | все, кроме index |
| 4 | UiMzStickyHeader | каркас | все, lot (compact) |
| 5 | UiMzBottomNav | каркас | 92 |
| 6 | UiMzMobileMenu | каркас | все (≤800) |
| 7 | UiMzSiteFooter | каркас | все |
| 8 | UiMzBackToTop | каркас | все |
| 9 | UiMzSupportDialog | каркас | все |
| 10 | UiMzToast | каркас | A, B, C, избранное |
| 11 | UiMzBreadcrumbs | навигация | все, кроме главной |
| 12 | UiMzPageTitle | навигация | все |
| 13 | UiMzSectionHeader | навигация | главная, диско, новости, лот, кабинеты |
| 14 | UiMzTabs (pill / underline / segmented) | навигация | 60+ |
| 15 | UiMzLoadMore / UiMzPagination | навигация | каталог, главная, диско, новости |
| 16 | UiMzButton | управление | все |
| 17 | UiMzIconButton | управление | все |
| 18 | UiMzFavoriteButton | управление | каталог, лот, главная, диско, магазины, избранное |
| 19 | UiMzTextLink | управление | все |
| 20 | UiMzField / UiMzInput / UiMzTextarea | управление | auth, reg, чекаут, кабинеты, поддержка |
| 21 | UiMzSearchField | управление | магазины, избранное, диско, FAQ, корзина |
| 22 | UiMzSelect | управление | A, C, кабинеты, новости |
| 23 | UiMzCheckbox / Checkline / RadioCard | управление | фильтры, чекаут, auth, кабинеты |
| 24 | UiMzQuantity | управление | корзина, seller-lotadd |
| 25 | UiMzBadge (статус) | метки | кабинеты, order-detail |
| 26 | UiMzMediaBadge | метки | карточки |
| 27 | UiMzCounter | метки | шапка, меню, вкладки, фильтры |
| 28 | UiMzChip | метки | каталог, лот, диско, кабинеты |
| 29 | UiMzRating / UiMzRatingBars | метки | карточки, лот, магазины |
| 30 | ProductCard + UiMzCardGrid | карточки | каталог, лот, магазин, избранное, главная, кабинеты |
| 31 | DiscoCard | карточки | диско, избранное |
| 32 | StoreCard / StoreHero / SellerSummaryCard | карточки | магазины, избранное, лот |
| 33 | NewsCard (feature / story / cover / brief / card) | карточки | главная, новости, статья |
| 34 | CategoryTile | карточки | главная, мобильное меню |
| 35 | HeroSlider | карточки | главная |
| 36 | InfoHero / InfoCard / InfoCallout | контент | about, sell, tariffs, import-guide, 404 |
| 37 | UiMzEmptyState | состояния | каталог, избранное, чекаут, диско, кабинеты, FAQ |
| 38 | FilterSidebar / UiMzFilterGroup / PriceRange | фильтры | каталог, магазины, диско |
| 39 | FilterSheet | фильтры | каталог, магазины, диско |
| 40 | ListToolbar | фильтры | каталог, магазины, магазин, избранное, диско |
| 41 | UiMzDialog (+ AuthForm, AuthCodeInput, WriteSellerForm) | диалоги | все |
| 42 | UiMzPanel | контейнеры | все |
| 43 | UiMzKeyValue | контейнеры | лот, диско, кабинеты, чекаут, магазин |
| 44 | UiMzAccordion | контейнеры | фильтры, лот, FAQ, import-guide |
| 45 | ReviewCard / ReviewSummary | контент | лот, магазин, кабинет |
| 46 | CheckoutItem / OrderSummary | покупка | чекаут |
| 47 | CabinetLayout + Metric, ListRow, DataTable, Chat, Note, ProgressBar | кабинеты | кабинеты |
| 48 | Gallery / Tracklist / PurchaseDock / BuyBox / ConditionScale | лот и диско | lot, деталки диско |

Пункты 44–48 — составные доменные блоки. Если ограничиться ядром UI-кита, это пункты 1–43.

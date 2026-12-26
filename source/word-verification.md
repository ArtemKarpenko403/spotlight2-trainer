# Сверка слов тренажёра Spotlight 2 с учебником

**Дата:** 26.12.2026
**Учебник:** Spotlight 2 (Express Publishing, 2008; Evans & Dooley)
**Цель:** проверить, что все слова тренажёра действительно встречаются в Spotlight 2, и удалить слова, которых в учебнике нет.

## Источники сверки
1. **Word List учебника** (страницы 53–56) — чистый OCR: `source\textbook-wordlist-ocr-clean.txt` (активная лексика, авторитетный источник).
2. **Типованный словарь Инфоурок** (Богданова В.Е., DOCX) — `source\textbook-wordlist.json` (162 слова, 10 модулей, URL картинок). Использован как основной справочник (чище сканов PDF).
3. **Полный OCR книги** (юниты/диалоги/песни/упражнения) — `C:\Temp\opencode\pdf-work\sb2_part2.md` (свидетельство для слов из диалогов).
4. Скрипты сверки: `crosscheck.js`, `crosscheck2.js` (C:\Temp\opencode\pdf-work\).

## Критерий «слово в учебнике»
Слово считается в учебнике, если оно входит в активную лексику Word List **или** явно встречается в диалогах/песнях/упражнениях юнитов Spotlight 2.

## Удалённые слова (10) — нет в Spotlight 2 вовсе
Из модуля «At school» (модуль распущен целиком):
- `school`, `book`, `pen`, `pencil`, `ruler`, `bag`, `desk`, `teacher`, `pupil` — этих слов нет ни в Word List, ни в диалогах Spotlight 2 (это лексика других учебников/классов).

Из модуля Food:
- `chocolate cake` — нет в Word List и в тексте книги (в словаре есть просто `chocolate`, но как отдельное слово «chocolate cake» в учебнике не встречается).

Итог: 103 → 93 слова, 8 → 7 модулей. Цвета (red, yellow, blue, green, white, black) перенесены в модуль My family.

## Оставленные слова, которых нет в Word List, но есть в учебнике
| Слово | Где в учебнике |
|-------|----------------|
| `cat`, `dog` | диалоги (повторение Spotlight 1, юниты Spotlight 2) |
| `house`, `kitchen` | диалоги юнитов |
| `honey` | упражнение (sb2_part2.md, строка 2231) — исходное предположение пользователя «хоней нет» не подтвердилось |
| `meat`, `fruit` | Word List разделов Town Mouse / Spotlight on Russia |
| `nanny` | диалоги (My family) |

Решение пользователя (26.12.2026): эти слова остаются в тренажёре.

## Картинки слов (source\images\)
- Источник: типованный словарь Инфоурок (URL-прокси `cdn.infourok.ru/imgproxy/...`).
- Скачано **78 картинок** (webp), 0 ошибок. Манифест: `source\images-manifest.json` (en → файл).
- Точные совпадения: 68 слов. Нечёткие (форма/фраза учебника): `burgers→burger`, `biscuits→biscuit`, `sandwiches→sandwich`, `candles→candle`, `eggs→egg`, `holiday→holidays`; погодные `sunny/raining/windy/cold` → фразы учебника «it's sunny!», «it's raining!», «it's windy!», «it's cold!».
- **15 слов без картинки** (эмодзи в тренажёре): hello, goodbye, hi, bye, nanny, black, home, floor, hall, wall, stairs, food, meat, fruit, boat.
- В тренажёре поле `img` привязано к 78 словам; генератор «слово ↔ картинка» показывает учебную картинку, где она есть, иначе эмодзи.

## Вердикт
Все 93 слов тренажёра подтверждены как содержимое Spotlight 2 (Word List или явные упоминания в диалогах/упражнениях). 10 слов удалены как не pertaining к учебнику. Регрессии в `verify-spot.js` фиксируют этот состав (7 модулей, 93 слова, отсутствие удалённых слов, наличие cat/dog/house/kitchen/honey).
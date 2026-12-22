# Dune: Spice Wars — українська локалізація

Неофіційний переклад українською. Не пов'язаний із Shiro Games чи Funcom.

![гра](https://img.shields.io/badge/гра-Steam-blue) ![переклад](https://img.shields.io/badge/переклад-51%25-orange) ![редактура](https://img.shields.io/badge/редактура-51%25-blue) ![версія](https://img.shields.io/badge/версія_гри-2.2.8-lightgrey)

[Dune: Spice Wars у Steam](https://store.steampowered.com/app/1605220/Dune_Spice_Wars/)

## Стан перекладу

Перекладено **9 714 з 18 972 рядків (51%)**, відредаговано вручну **9 714 (51%)**. До збірки потрапляють лише відредаговані рядки, решту гра показує англійською.

| Розділ | Переклад | Редактура |
|---|---|---|
| Інтерфейс: меню, підказки, Ландсраад, ринок ДАПТ, шпигунство, дипломатія, торгівля, «Завоювання», налаштування | готово | готово |
| Ресурси: назви, усі відмінки, описи | готово | готово |
| Фракції: назви, відмінки, описи | готово | готово |
| Бойові одиниці: назви з усіма відмінками й множиною | готово, описи — ні | готово |
| Будівлі, споруди, регіони, території: назви з усіма відмінками, описи, бонуси | готово | готово |
| Шрифти: літери Ї, Є, Ґ у всіх 8 шрифтах гри | готово | — |
| Риси, здібності, розробки, спорядження | далі в черзі | — |
| Навчання, місії, події, репліки персонажів | — | — |

Переклад іде з англійського оригіналу.

## Встановлення

1. Завантажте архів зі сторінки [Releases](../../releases) і розпакуйте його.
2. Скопіюйте `res.compressed1.pak` у папку гри, туди, де лежить `res.compressed.pak`. У Steam: ПКМ на грі → Керувати → Переглянути локальні файли.
3. У налаштуваннях гри оберіть мову «Français» (чому саме її — нижче).

Запускати нічого не треба. Кожна збірка зроблена для версії гри, указаної в її описі; після оновлення гри змінені рядки показуються англійською, доки не вийде нова збірка.

## Видалення

Видаліть `res.compressed1.pak` з папки гри й поверніть мову в налаштуваннях. Оригінальні файли гри не змінюються ні за встановлення, ні за видалення. Перевірка цілісності в Steam цей файл не прибирає — його треба видалити самому.

Якщо ви збирали патч самостійно: `py tools/build.py --uninstall`.

## Чому слот французької

Список мов вкомпільований у код гри (`hlboot.dat`), і гра показує лише мови з цього списку. Додати окремий пункт «Українська» можна тільки патчем виконуваного коду, а англійська взагалі не завантажує файлів перекладу. Тому переклад займає слот французької мови: код гри не робить для неї жодних винятків, а стилі інтерфейсу дають їй ширші кнопки й панелі під довший текст. У меню вибору мови він підписаний «Français». Решта мов гри не використовуються й не змінюються.

## Відомі обмеження

- Переклад ще в роботі: до збірки потрапляють лише відредаговані рядки, решта — англійською.
- Назви, які гра не вміє відмінювати (риси, дипломатичні статуси, території), у реченнях стоять у лапках або в називному відмінку.
- Патч змінює лише тексти й шрифти на вашому комп'ютері. У мережевій грі окремо не перевірявся.
- Після оновлення гри нові чи змінені англійські рядки показуються англійською, доки їх не перекладуть: інструменти помічають такі рядки самі.

## Як це влаштовано

Гра зроблена на рушії Heaps (HashLink). Усе нижче з'ясовано розбором її файлів і байткоду.

**Патч одним файлом.** Ресурси лежать у `res.compressed.pak`. Після нього гра шукає `res.compressed1.pak`, `res.compressed2.pak`… і файли з тими самими шляхами бере з них. Тому переклад — один файл поруч з оригіналом, який нічого в ньому не змінює.

**Тексти.** Інтерфейс — у `texts.xml`, усе інше — у базі `data.cdb` (CastleDB). Переклади лежать у `lang/texts_<мова>.xml` і `lang/export_<мова>.xml`.

**Еталонний англійський.** Для кожного рядка гра звіряє англійський текст, з якого його перекладали (`lang/old/export_<мова>_old.xml`), з поточним англійським — і мовчки відкидає переклад, якщо вони розійшлися. Тому збирання кладе в патч власний еталон, згенерований з вашої копії гри, а кожен рядок перекладу зберігає відбиток англійського оригіналу: застарілий переклад не потрапить у гру.

**Відмінки.** Гра підставляє назви в текст посиланнями на кшталт `[Spice]` із суфіксом відмінка. Для кожної назви в перекладі є 12 форм — шість відмінків в однині й множині — плюс окрема множина:

| Суфікс | Форма | Приклад |
|---|---|---|
| — | назва | Прянощі |
| `g` | родовий | прянощів |
| `d` | давальний | прянощам |
| `a` | знахідний | прянощі |
| `i` | орудний | прянощами |
| `pr` | місцевий | прянощах |
| `l`, `lc` | називний з малої | прянощі |
| `p`, `s` | множина | Прянощі |

Додане `p` чи `s` робить відмінок множинним: `gp` — родовий множини.

**Шрифти.** Гра використовує 8 шрифтів: шість багатоканальних полів відстаней (MSDF) і два растрові з тінню. Кирилиця в них є, але бракує `Ї ї Є є Ґ ґ`. Збирання дописує ці літери з наявних гліфів того ж шрифту:

| Літера | З чого |
|---|---|
| `ї` | латинська `ï` |
| `Ї` | `І` + дві крапки з `Ï` |
| `Є`, `є` | дзеркальні `Э`, `э` з відступами як у `С` (у курсиві — з відновленим нахилом) |
| `Ґ`, `ґ` | `Г`, `г` + вертикальний штрих завтовшки зі стовбур літери |

Тінь растрових шрифтів перемальовується за моделлю, підібраною за наявними літерами (похибка менше 1%). Нові гліфи дописуються смугою під атласом, тож жодна стара літера не зсувається.

**Що лежить у збірці.** Переклад, 8 шрифтів гри з доданими літерами і англійський текст перекладених рядків — еталон, без якого гра відкидає переклад. Шрифти поширюються на умовах SIL Open Font License 1.1 ([licenses/OFL.txt](licenses/OFL.txt)), англійський текст належить власникам гри. Сам репозиторій містить лише інструменти: ними таку саму збірку можна зробити з власної копії гри.

## Термінологія

Канон — український переклад «Дюни» Френка Герберта: **прянощі, січ, ДАПТ, Атріди, Бене Ґессерит, Гільдія Лоцманів, гупало, транспортувальник, Ландсраад**. Терміни, яких у книзі немає, утворено за її зразком: **пласкрит, Картаґ, Дім Верніусів**.

Глосарій ведеться разом із перекладом і до репозиторію не входить.

## Структура

| Шлях | Що це |
|---|---|
| `translation/` (не в репозиторії) | переклад (ключ, відбиток англійського оригіналу, український текст) і глосарій; зберігаються окремо |
| `tools/build.py` | збирає патч (тексти + шрифти) і встановлює чи видаляє його |
| `tools/check.py` | перевіряє переклад |
| `tools/extract.py` | витягає англійський текст гри в `local/` для роботи |
| `tools/merge.py` | вливає нову порцію перекладу |
| `tools/prima.py` | перетворює вивантаження з Prima (CSV) на порцію для `merge.py`: `py tools/prima.py <файл.csv> > порція.tsv` |
| `tools/review.py` | вивантажує переклад у таблицю Excel для редагування й забирає правки назад |
| `tools/proof.py`, `tools/proof.html` | веде таблицю ручної редактури (`translation/proofreading.csv`): правки й позначки; `--web` показує її в браузері по рядку |
| `tools/status.py` | рахує поступ перекладу й редактури та оновлює значки в цьому README |
| `tools/fonts.py`, `tools/bfnt.py`, `tools/preview.py` | шрифти: додавання літер, формат BFNT, попередній перегляд |
| `tools/d4x.py` | спільна бібліотека: формат PAK, мовні XML, обхід `data.cdb` |
| `licenses/OFL.txt` | ліцензія шрифтів, які потрапляють у збірку |

Папка `local/` (не в репозиторії) містить текст самої гри — для роботи, не для поширення.

## Як долучитися

Хочете долучитися до проєкту — пишіть нам: Telegram [t.me/VocalGames](https://t.me/VocalGames), пошта [vocalgames.contact@gmail.com](mailto:vocalgames.contact@gmail.com).

Зауваження до перекладу — через Issues: назва рядка або скриншот і як має бути.

Робочі файли перекладу не публікуються, доступ до них — за домовленістю. Надіслані правки входять до перекладу на умовах [LICENSE](LICENSE).

З доступом до робочих файлів:

```
py tools/extract.py                     витягти тексти гри в local/source/
py tools/merge.py <порція.tsv>          влити свої рядки в translation/
py tools/check.py -v                    перевірити й побачити поступ
py tools/build.py --install             зібрати й подивитися в грі
py tools/review.py <назва> <префікс>    таблиця для редагування (і --import для правок)
py tools/proof.py --web                 редактура в браузері: → прийняти, ← відхилити, ↓ коментар
```

Порція — текстовий файл: ключ, табуляція, переклад. Назву з усіма відмінками задає один рядок:

```
export:unit/A_Trooper/texts.name=forms	піхотинець; піхотинця; піхотинцеві; піхотинця; піхотинцем; піхотинцеві | піхотинці; піхотинців; піхотинцям; піхотинців; піхотинцями; піхотинцях
```

`check.py` не пропустить у гру рядок, у якому зникли змінні `::value::`, зламані теги `<good>`, невідомий суфікс після посилання чи символ, якого немає в шрифтах гри.

Стиль: звертання «ви» з малої; апостроф — звичайний `'` (типографського `’` у шрифтах гри немає); замість `№` — `#`; назва посеред речення — завжди з суфіксом відмінка (`[Spice]g`), а не голим `[Spice]`, інакше вона вийде з великої літери.

## Ліцензії

Код — MIT. Переклад і глосарій — усі права захищено: збірку можна завантажити з [Releases](../../releases) і встановити на власну копію гри; розміщення деінде (сайти, лаунчери, каталоги, збірки), використання як основи для інших перекладів і комерційне використання — лише з письмової згоди автора. Запит — через Issues. Деталі — у [LICENSE](LICENSE).

Шрифти у збірці — SIL Open Font License 1.1 ([licenses/OFL.txt](licenses/OFL.txt)). Англійський текст перекладених рядків у збірці належить власникам гри.

Гра має бути придбана: збірка — лише патч до неї. Репозиторій не містить жодного файлу гри.

Dune: Spice Wars © Shiro Games, видавець Funcom. Dune © Herbert Properties LLC.

---

# Dune: Spice Wars — Ukrainian localisation

An unofficial Ukrainian translation. Not affiliated with Shiro Games or Funcom.

**Status:** 9,714 of 18,972 strings translated (51%), 9,714 edited by hand (51%). Releases ship edited lines only; everything else shows in English.

Translated so far: the whole UI, resources, factions, unit names with every grammatical case, buildings, structures, regions and territories, and the fonts (Ї, Є, Ґ added to all 8 game fonts). Traits, abilities, developments and equipment come next.

## Installing

1. Download the archive from the [Releases](../../releases) page and unpack it.
2. Copy `res.compressed1.pak` into the game folder, next to `res.compressed.pak`. In Steam: right-click the game → Manage → Browse local files.
3. In the game options, pick the language "Français" (see below why).

Nothing needs to be run. Each build is made for the game version named in its description; after a game update, changed lines show in English until a new build is out.

To remove it, delete `res.compressed1.pak` from the game folder and switch the language back (Steam's integrity check leaves the file in place). If you built the patch yourself: `py tools/build.py --uninstall`.

## Why the French slot

The language list is compiled into the game code (`hlboot.dat`); a new entry would need a bytecode patch, and English loads no translation files at all. The translation therefore occupies the French slot: the code has no special cases for French, and the UI styles give it wider buttons and panels for longer text. The language picker labels it "Français". No other language of the game is used or changed.

## How it works

- **One patch file.** After `res.compressed.pak` the game mounts `res.compressed1.pak`, `res.compressed2.pak`…, whose files override the original paths. The translation is that one file; nothing original is touched.
- **Reference English.** For each line the game compares the English it was translated from (`lang/old/export_<lang>_old.xml`) with the current English, and silently drops the line if they differ. The build writes its own reference from your copy. Every translated line stores a fingerprint of its English source, so stale translations never ship.
- **Grammatical cases.** Names are inserted through links such as `[Spice]g`. The suffix picks one of 12 declension forms the translation provides for every name.
- **Fonts.** The 8 UI fonts (six multi-channel signed distance fields, two shadowed bitmaps) lack `Ї ї Є є Ґ ґ`. The build derives them from glyphs the same font already has (`ï`; `І` with the dots of `Ï`; a mirrored `Э`; `Г` plus an upturn). New glyphs go into a strip appended under the atlas.
- **What a build contains.** The translation, the 8 game fonts with the added letters, and the English of the translated lines (the reference without which the game drops a translation). The fonts are distributed under the SIL Open Font License 1.1 ([licenses/OFL.txt](licenses/OFL.txt)); the English text belongs to the game's owners. The repository itself holds the tools only, which make the same build from your own copy.

Terminology follows the Ukrainian translation of Frank Herbert's *Dune*.

## Getting involved

Want to help? Contact us: Telegram [t.me/VocalGames](https://t.me/VocalGames), email [vocalgames.contact@gmail.com](mailto:vocalgames.contact@gmail.com).

## Licences

Code: MIT. Translation and glossary: all rights reserved. Download a build from [Releases](../../releases) and install it on your own copy; hosting it anywhere else (websites, launchers, catalogues, collections), using it as the basis for another translation, or any commercial use needs the author's written permission. Ask via Issues. See [LICENSE](LICENSE). Fonts in a build: SIL Open Font License 1.1 ([licenses/OFL.txt](licenses/OFL.txt)); the English text in a build belongs to the game's owners. You need to own the game: a build is only a patch for it. This repository contains no game files.

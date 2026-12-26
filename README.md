# Kay • Path of Exile 2

Три фильтра с одной озвучкой для ПК. У Divine Orb остался знакомый свист. При переходе между версиями переустанавливать звуки не нужно.

**[Скачать звуки Kay для подписки](https://github.com/labaznov/poe2-kay-filters/releases/latest/download/Kay-Sounds.zip)** · [Все три фильтра со звуками для ручной установки](https://github.com/labaznov/poe2-kay-filters/releases/latest/download/Kay-Filters.zip)

## Какой фильтр выбрать

| Фильтр | Когда включать | Что видно на земле |
| --- | --- | --- |
| **[Kay 1 Start](https://pathofexile2.com/ru/item-filter/Y4j02rfR)** | Акты и первые карты T1–T5 | Редкие вещи всех классов, подходящие по уровню фласки, предметы с гнёздами в кампании, мелкая валюта и осколки. |
| **[Kay 2 Mid](https://pathofexile2.com/ru/item-filter/jd4P71fJ)** | T6–T15, пока собираешь экипировку | Отбор Скайбы с репликами Kay. Видны одиночные экзы, синие самоцветы и больше баз. Например, на T15 видны неопознанные редкие Warbow от тира 2 и Gemini Bow от тира 4. |
| **[Kay 3 Endgame](https://pathofexile2.com/ru/item-filter/Pja8aacL)** | Быстрый фарм T15+ | Строгий Chayula Trade Kay. Скрыты одиночные экзы, синие самоцветы, фласки под крафт и стаки Verisium до 15 штук. Сохранены дорогие базы и отметки для корапта. |

Тир вещи и тир карты считаются отдельно. Переходи на Endgame, когда перестанешь поднимать предметы из Mid. Фильтры не проверяют цены на трейде. Если на одной базе выпадают разные уники, сигнал под корапт стоит воспринимать как подсказку.

## Новые уники в версии 1.0.1

Во всех трёх фильтрах добавлены 17 уникальных баз. Цвета и звуки выбраны по оценкам poe2pricer для Conquerors of Wraeclast на 26 декабря 2026 года. Пороги зафиксированы в фильтре.

| Ориентир | Метка и звук | Какие уники искать |
| --- | --- | --- |
| От 1 div | Красный текст на белом, свист Divine | The Gnashing Sash, Hateforge, Death Articulated, Rathpith Globe |
| От 100 ex до 1 div | Золотая рамка и Jealous | Irongrasp, Crown of Eyes, The Bringer of Rain |
| От 30 до 100 ex | Коричневая метка и Shiny | Doomfletch, Greymake, Uhtred's Chalice, Mjölner, Andvarius, The Searing Touch, Zalatl's Ire, Nascent Hope, Hand of Wisdom and Action, Thrillsteel |

На Wide Belt, Moulded Mitts, Knight Armour, Torment Club, Gold Ring и Spiral Wraps встречаются разные уники. Проверяй название перед покупкой в Ритуале. Например, у дешёвого пояса на Wide Belt будет тот же свист, что и у The Gnashing Sash.

Если папка Kay уже установлена, заново скачивать звуки для этой версии не нужно.

## Установка звуков по подписке

1. Нажми на название фильтра в таблице, войди в аккаунт PoE 2 и нажми **Подписаться / Follow**. Если фильтр уже есть в твоём аккаунте, переходи к следующему шагу.
2. Скачай [Kay-Sounds.zip](https://github.com/labaznov/poe2-kay-filters/releases/latest/download/Kay-Sounds.zip). Подписка загружает правила фильтра, а звуки нужно установить отдельно.
3. В игре открой настройки и нажми кнопку с папкой рядом со списком фильтров предметов. В Windows обычно открывается `Документы\My Games\Path of Exile 2`. Если «Документы» находятся в OneDrive, используй именно папку, которую открыла игра.
4. Открой ZIP и перетащи **папку Kay целиком** в эту папку игры. Если Windows предлагает распаковать архив в новую папку `Kay-Sounds`, перенеси из неё папку `Kay` на уровень выше.
5. Вернись в игру, выбери нужный Kay, нажми **↻** для обновления и сохрани настройки. Если подписка ещё не появилась в списке, перезапусти клиент.

Проверь, что у тебя получился такой путь к одному из файлов.

```text
Документы\My Games\Path of Exile 2\Kay\Shiny.mp3
```

Если слышны только стандартные сигналы, проверь, нет ли лишнего уровня `Kay\Kay` или `Kay-Sounds\Kay`. Убедись, что в настройках звука включены оповещения фильтра. Для проверки можно выбросить из инвентаря в безопасном месте камень пути T15 — прозвучит «Omedetou». Свист Divine Orb работает и без MP3.

## Ручная установка без подписки

Скачай [Kay-Filters.zip](https://github.com/labaznov/poe2-kay-filters/releases/latest/download/Kay-Filters.zip). Перенеси три файла `.filter` и папку `Kay` в папку фильтров из шага 3. Обнови список и выбери одну версию. При ручной установке следующие версии тоже придётся скачивать самостоятельно.

```text
Path of Exile 2\
├── Kay 1 Start.filter
├── Kay 2 Mid.filter
├── Kay 3 Endgame.filter
└── Kay\
    ├── Shiny.mp3
    ├── Omedetou.mp3
    └── … ещё 40 файлов
```

## Источники

- Основные правила и оформление взяты из [NeverSink для PoE 2](https://github.com/NeverSinkDev/NeverSink-Filter-for-PoE2). [Лицензия MIT на исходные правила](LICENSE-NeverSink.txt).
- Start и Endgame основаны на Unstoppable Start и доработках Chayula Trade Kay. В Mid использован снимок [endgamus Скайбы](https://www.pathofexile.com/item-filter/MNqaRoC0) от 22 декабря 2026 года. Изменения в исходных фильтрах сюда автоматически не переносятся.
- Голосовые реплики взяты из [паков Kay Gaming](https://kaygaming.netlify.app/poe2voice). Отдельная реплика «You have to corrupt this!» озвучена с помощью Kokoro голосом af_heart. Лицензия исходных правил не распространяется на звуковые файлы.

Это пользовательская сборка сообщества.

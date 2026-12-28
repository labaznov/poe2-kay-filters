# Kay Endgame · Path of Exile 2

Два лутфильтра для фарма T15+ на ПК с общей озвучкой Kay Gaming. Выберите профиль на сайте игры и один раз установите [пак звуков](https://github.com/labaznov/poe2-kay-filters/releases/latest/download/Kay-Sounds.zip).

| Профиль для подписки | Когда выбрать |
| --- | --- |
| [Kay Endgame](https://pathofexile2.com/ru/item-filter/pdQR2XSQ) | Привычный Chayula Trade Kay. Показывает небольшие пачки валюты и материалов. |
| [Kay Endgame Strict](https://pathofexile2.com/ru/item-filter/4DoRmJhJ) | Для быстрого фарма. Реже отвлекает на мелочь и отмечает дополнительные дорогие эссенции, синие Time-Lost и две уникальные базы. |

## Что видно на T15

| Дроп | Endgame | Strict |
| --- | --- | --- |
| Exalted Orb | от 2 | от 3 |
| Золото | от 500 | от 1 000 |
| Verisium | от 15 | от 300 |
| Breach Splinter | от 2 | от 6 |
| Armourer's Scrap | от 2 | от 3 |
| Orb of Alchemy | от 2 | от 5 |
| Regal Orb | от 2 | от 6 |
| Lesser Jeweller's Orb, Greater Orb of Transmutation и Greater Orb of Augmentation | от 2 | скрыты |
| Обычные синие самоцветы | скрыты | скрыты |
| Синие Time-Lost | скрыты | видны |
| Неопознанные редкие самоцветы | видны | видны |
| Опознанные редкие самоцветы | видны | отбор по правилам [endgamus_stricter Скайбы](https://pathofexile2.com/ru/item-filter/3pngkaFX) |
| Уникальные Fine Bracers и Ultimate Life Flask | скрыты | золотая звезда и Jealous |
| Essence of Opulence и Essence of Abrasion | скрыты | видны по одной |

В Kay Endgame Strict 2.0.3 на T15+ видны все восемь типов неопознанных жёлтых самоцветов. Поднимите самоцвет, опознайте его и бросьте на землю. Фильтр проверит свойства по правилам Скайбы Stricter. Например, для обычного Ruby без осквернения нужны оба свойства Acrimonious и Haemorrhaging. Diamond, Time-Lost Diamond и дважды осквернённые самоцветы видны независимо от свойств. Для остальных Time-Lost действуют отдельные правила. Отбор уникальных самоцветов сохранён.

С версии 2.0.2 в обоих фильтрах на любой обычный Chaos Orb звучит «Chaaaaos!» — и на один, и на пачку. Сигналы Greater Chaos Orb и Perfect Chaos Orb сохранены. Если звуки уже установлены, достаточно обновить фильтр.

Divine Orb отмечен красным текстом на белом фоне и свистом. Экзы звучат от 6 штук. Карты T15 и T16, дорогие базы и строгий отбор экипировки сохранены. Фиолетовая звезда с репликой «You have to corrupt this!» отмечает десять уникальных баз под осквернение. После него фильтр проверяет наличие двух и более гнёзд. На одной базе могут выпадать разные уники.

Правила Strict включаются с уровня зоны 79. Для части дешёвой валюты, материалов и эссенций ориентир составляет 3 ex за одиночный предмет и 5 ex за пачку. У отдельных предметов свои пороги, указанные в таблице. Использован снимок цен poe.ninja через PoE2Pricer по лиге Conquerors of Wraeclast за 29 декабря 2026 года. В игре пороги фиксированы до обновления фильтра.

## Как установить звуки

1. Откройте нужный профиль по ссылке выше, войдите на сайт PoE 2 и подпишитесь.
2. Скачайте [Kay-Sounds.zip](https://github.com/labaznov/poe2-kay-filters/releases/latest/download/Kay-Sounds.zip) и распакуйте архив.
3. Откройте папку фильтров из настроек игры. В Windows она обычно находится в `Документы\My Games\Path of Exile 2`. Перенесите туда папку `Kay` целиком. Проверьте путь `Документы\My Games\Path of Exile 2\Kay\Shiny.mp3`. Внутри должна быть одна папка Kay с 42 файлами MP3.
4. В настройках игры выберите нужный фильтр и обновите его кнопкой со стрелкой. Если подписка ещё не появилась, перезапустите клиент.
5. Для проверки выбросьте в безопасном месте обычный путевой камень T15. Должно прозвучать «Omedetou». При смене профиля повторно устанавливать звуки не нужно.

## Ручная установка

[Скачайте оба фильтра со звуками](https://github.com/labaznov/poe2-kay-filters/releases/latest/download/Kay-Filters.zip). Перенесите оба файла `.filter` и папку `Kay` в папку фильтров. Выберите нужную версию в игре. Для обновления локальных копий скачивайте новый архив вручную.

```text
Path of Exile 2\
├── Kay Endgame.filter
├── Kay Endgame Strict.filter
└── Kay\
    ├── Shiny.mp3
    ├── Omedetou.mp3
    └── … ещё 40 файлов
```

## Источники и лицензии

- Правила и оформление основаны на [NeverSink для PoE 2](https://github.com/NeverSinkDev/NeverSink-Filter-for-PoE2), Unstoppable Start и Chayula Trade Kay. [Лицензия MIT на исходные правила](LICENSE-NeverSink.txt).
- Часть правил валюты и сигналов основана на [endgamus Скайбы](https://www.pathofexile.com/item-filter/MNqaRoC0). Изменения исходных фильтров автоматически не переносятся.
- Реплики из [паков Kay Gaming](https://kaygaming.netlify.app/poe2voice). Отдельная реплика «You have to corrupt this!» озвучена с помощью Kokoro голосом af_heart. Лицензия исходных правил не распространяется на звуковые файлы.

Пользовательская сборка сообщества.

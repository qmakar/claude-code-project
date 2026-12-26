# claude-code-project

## body-map

"Карта тела": сайт, где отмечаешь на силуэте, где и что чувствуется, и видишь, где обычно живёт напряжение. Есть справочник зон и ощущений, упражнения с пошаговым таймером и ритм-разминка под классику, народные мелодии или свой трек.

- `body-map/index.html`: сайт.
- `body-map/content.js`: все тексты (ощущения, зоны, упражнения).
- `body-map/body.json`: контуры силуэта.
- `body-map/face.js`: лицо с зонами (нарисовано для сайта).
- `body-map/rhythm.js`: упражнение под музыку (плитки, комплексы из разных частей тела, подсветка на фигуре).
- `body-map/music/`: треки CC0 с OpenGameArt.org, список авторов в `body-map/music/CREDITS.md`.
- `body-map/zones.md`: тексты для чтения и правок.

Запуск: открыть папку `body-map` через любой статический сервер, например `python3 -m http.server`.

Не является медицинским сервисом.

Силуэт: react-native-body-highlighter, © 2022 ELABBASSI Hicham, MIT (`body-map/LICENSE-body-svg.txt`).

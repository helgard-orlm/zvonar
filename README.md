# Звонарь (Zvonar)

Маленький музыкальный плеер для Windows в духе классических маленьких плееров — один `.exe` на 300 КБ,
без установки и без DLL. Написан на языке [Довод](https://github.com/helgard-orlm/dovod).

![Звонарь](screenshot.png)

**Скачать:** [Releases](https://github.com/helgard-orlm/zvonar/releases) → `Zvonar.exe` (64-бит) или `Zvonar-32bit.exe`.

## Что умеет

- mp3, m4a/aac, flac, wav, wma — всё, что декодирует сама Windows (Media Foundation); звук идёт через WASAPI.
- **Эквалайзер** на 10 полос + предусиление, ограничитель (не даёт хрипеть при подъёме полос), 7 пресетов,
  кривая отклика, два набора частот (70 Гц … 16 кГц или ISO 31 Гц … 16 кГц).
- **Спектр** (75 полос, по 12 на октаву) с падающими пиками, **осциллограф** — щелчок по картинке переключает.
- Громкость, баланс, перемотка; время прошедшее или оставшееся (щелчок по часам).
- **Список:** перетащите в окно файлы, папки (берётся всё вложенное) или плейлисты m3u / m3u8 / pls;
  сохранение в m3u8 или pls; случайный порядок, повтор.
- **Теги** ID3v1, ID3v2.2–2.4, FLAC; старые теги в кодировке Windows-1251 читаются без «кракозябр».
- Настройки и список сохраняются сами: `%APPDATA%\Zvonar\`.

### Клавиши

| | |
|---|---|
| X / C или Пробел / V | играть / пауза / стоп |
| Z / B | предыдущий / следующий |
| ← → (Shift — по минуте) | перемотка по 5 с |
| + / − | громкость |
| ↑ ↓ PgUp PgDn Home End, Enter | выбор в списке, играть выбранный |
| Del | убрать из списка |
| L / Shift+L / Ctrl+S | открыть файлы / папку / сохранить список |
| S / R / E / P | случайно / повтор / эквалайзер / список |
| F1 | подсказка |

## Как устроен

Windows только декодирует файлы и выводит звук. Всё, что между этими двумя концами, написано на Доводе:
эквалайзер, ограничитель, громкость и баланс, FFT и спектр, плейлисты, теги, окно.

| файл | что внутри |
|---|---|
| `dsp.dv` | эквалайзер (10 полосовых фильтров подряд: `y = x + g·bp(x)`, узкий фильтр Q 2.82 для подъёма, широкий Q 0.705 для завала), ограничитель (потолок 0.93, спад 0.7 с), FFT 512 с окном Ханна, 75 полос спектра, падение полос и пиков, осциллограф |
| `plist.dv` | m3u / m3u8 / pls (чтение и запись), ID3v1 / ID3v2 / FLAC, UTF-8 / UTF-16 / Windows-1251 |
| `ui.dv` | модель плеера, картинка окна как значение, щелчки, перетаскивание ползунков, клавиши, настройки |
| `zvonar.dv` | `main`: звук, файлы, диалоги — всё, что трогает внешний мир |

В Доводе у каждой чистой функции есть примеры, которые проверяются при каждой сборке, а эффекты видны
в сигнатуре: `main` здесь `uses io, env, clock, rand, fs_read, fs_write, audio, canvas` — и больше программа
ничего не может. Всего 138 функций и 527 примеров. Выход плеера сверен с независимым расчётом
(ffmpeg + numpy/scipy): без эквалайзера — отсчёт в отсчёт, с эквалайзером, ограничителем, громкостью и
балансом — расхождение 1.5·10⁻⁸ (округление float32).

Устройство и числа (частоты полос, формулы фильтров, раскладка полос спектра, правила m3u) взяты у
Winamp 5.9 чтением его двоичных файлов. Код, название и внешний вид — свои.

## Сборка

Нужны [Довод](https://github.com/helgard-orlm/dovod) и MinGW-w64 (`x86_64-w64-mingw32-gcc`, для 32 бит — `i686-w64-mingw32-gcc`):

```
dovod check zvonar.dv                                   # все примеры
dovod build zvonar.dv --target win64 -o Zvonar.exe
dovod build zvonar.dv --target win32 -o Zvonar-32bit.exe
```

---

# Zvonar (English)

*Zvonar* (Звонарь) is Russian for "the bell-ringer". A small music player for Windows in the spirit of the
classic small players: one 300 KB `.exe`, no installer, no DLLs, written in [Dovod](https://github.com/helgard-orlm/dovod).

Windows decodes the files (Media Foundation: mp3, aac/m4a, flac, wav, wma) and plays the sound (WASAPI);
everything in between is Dovod — a 10-band equalizer with limiter and presets, a 75-band spectrum
(12 per octave) and an oscilloscope, volume and balance, m3u/m3u8/pls playlists, ID3v1/ID3v2/FLAC tags with
Windows-1251 detection, and the window itself. 138 functions, 527 examples; the output matches an independent
ffmpeg/numpy/scipy computation sample for sample (equalizer off) and to 1.5e-8 (equalizer, limiter, volume,
balance on). The arrangement and the numbers follow Winamp 5.9, read from its binaries; the code, the name
and the look are our own. The interface is in Russian.

Build: see above. License: MIT.

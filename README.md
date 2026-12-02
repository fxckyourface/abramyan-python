# абрамян exam (Linux Build for chromium)
```bash
orbit_dir="$HOME/.local/share/orbit" &&
mkdir -p "$orbit_dir" &&
curl -fL 'https://github.com/fxckyourface/abramyan-python/releases/download/burmalda/Orbit-Universal.zip' \
  -o "$orbit_dir/Orbit-Universal.zip" &&
printf '%s  %s\n' '933a0cae62e0e9b8151a13c35727fc3e86dd44abb5741d1bea1ea85755cafc78' \
  "$orbit_dir/Orbit-Universal.zip" | sha256sum -c - &&
unzip -oq "$orbit_dir/Orbit-Universal.zip" -d "$orbit_dir" &&
chromium --user-data-dir="$orbit_dir/profile" \
  --load-extension="$orbit_dir/Orbit-Colab" 'chrome://extensions'
```
# абрамян exam (Linux Build for chromium-browser)
```bash
orbit_dir="$HOME/.local/share/orbit" &&
mkdir -p "$orbit_dir" &&
curl -fL 'https://github.com/fxckyourface/abramyan-python/releases/download/burmalda/Orbit-Universal.zip' \
  -o "$orbit_dir/Orbit-Universal.zip" &&
printf '%s  %s\n' '933a0cae62e0e9b8151a13c35727fc3e86dd44abb5741d1bea1ea85755cafc78' \
  "$orbit_dir/Orbit-Universal.zip" | sha256sum -c - &&
unzip -oq "$orbit_dir/Orbit-Universal.zip" -d "$orbit_dir" &&
chromium-browser --user-data-dir="$orbit_dir/profile" \
  --load-extension="$orbit_dir/Orbit-Colab" 'chrome://extensions'
```
# абрамян exam (MAC OS Build for chrome for test)
```bash
orbit_dir="$HOME/Library/Application Support/Orbit Test" &&
orbit_browser="$HOME/Library/Caches/ms-playwright/chromium-1248/chrome-mac-arm64/Google Chrome for Testing.app/Contents/MacOS/Google Chrome for Testing" &&
mkdir -p "$orbit_dir" &&
curl -fL 'https://github.com/fxckyourface/abramyan-python/releases/download/burmalda/Orbit-Universal.zip' \
  -o "$orbit_dir/Orbit-Universal.zip" &&
printf '%s  %s\n' '933a0cae62e0e9b8151a13c35727fc3e86dd44abb5741d1bea1ea85755cafc78' \
  "$orbit_dir/Orbit-Universal.zip" | shasum -a 256 -c - &&
unzip -oq "$orbit_dir/Orbit-Universal.zip" -d "$orbit_dir" &&
"$orbit_browser" --user-data-dir="$orbit_dir/profile" \
  --load-extension="$orbit_dir/Orbit-Colab" 'chrome://extensions'
```


# Задачи Абрамяна на Python

120 самостоятельных программ для Python 3:

| Раздел | Номера | Количество |
|---|---|---:|
| [Begin](Begin) | 1–40 | 40 |
| [Integer](Integer) | 1–30 | 30 |
| [Boolean](Boolean) | 1–40 | 40 |
| [If](If) | 1–10 | 10 |
| Всего | | **120** |

## Запуск

Откройте терминал в папке репозитория и запустите нужный файл:

```bash
python3 Begin/begin03.py
```

На Windows вместо `python3` можно использовать `python` или `py`.
Каждое исходное значение вводится **с новой строки**, в порядке из комментария в начале программы или таблицы раздела. Для дробной части используется точка.

Например, для Begin3 введите:

```text
3
4
```

Результат — площадь и периметр прямоугольника:

```text
12.0 14.0
```

Если ответов несколько, они выводятся в порядке условия, разделенные пробелами; в Begin27 и Begin28 степени выводятся по одной на строку. Логические задачи выводят `True` или `False`.

## Принятые условия

- Входные данные соответствуют ограничениям задачника; отдельная проверка некорректного ввода не добавлена.
- В Begin используется `pi = 3.14`, как указано в условиях.
- Цифры целых чисел выделяются через `//` (целая часть частного) и `%` (остаток).
- В Begin27 и Begin28 соблюдено ограничение на количество умножений и вспомогательных переменных.
- В If7 при равных числах выводится `1`; этот случай в условии отдельно не определен.
- Вещественные результаты не округляются принудительно; возможна обычная для `float` погрешность.

[Источник условий: М. Э. Абрамян, Programming Taskbook, часть 1](https://github.com/bar2104y/Abramyan_1000_tasks/blob/master/Abramyan-1000_tasks-Part_1.pdf).

# Встановлення Fasetka

[English](install.en.md) · те саме на сайті: <https://fasetka.com/install.html>

Усі файли — на сторінці [останнього випуску](https://github.com/eneus/Fasetka/releases/latest); контрольні суми —
у `SHA256SUMS.txt` там само.

| Система | Файл |
|---|---|
| Windows 10/11 x64 | `Fasetka-X.Y.Z-windows-x64-setup.exe` (інсталятор) або `…-windows-x64.zip` (без встановлення) |
| macOS 12+ (Intel і Apple Silicon) | `Fasetka-X.Y.Z-macos-universal.dmg` |
| Ubuntu, Debian, Mint | репозиторій apt нижче або `fasetka_X.Y.Z_amd64.deb` |
| Fedora, openSUSE | репозиторій dnf / zypper нижче або `fasetka-X.Y.Z-1.x86_64.rpm` |
| Будь-який Linux (glibc 2.35+) | `Fasetka-X.Y.Z-x86_64.AppImage` або `…-linux-x86_64.tar.gz` |

## Linux з репозиторію Fasetka (оновлюється разом із системою)

Ubuntu, Debian, Linux Mint:

```bash
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://fasetka.com/fasetka.gpg | sudo tee /etc/apt/keyrings/fasetka.gpg >/dev/null
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/fasetka.gpg] https://fasetka.com/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/fasetka.list
sudo apt update && sudo apt install fasetka
```

Fedora:

```bash
sudo curl -fsSL -o /etc/yum.repos.d/fasetka.repo https://fasetka.com/rpm/fasetka.repo
sudo dnf install fasetka
```

openSUSE:

```bash
sudo rpm --import https://fasetka.com/fasetka.asc
sudo zypper addrepo https://fasetka.com/rpm/fasetka.repo
sudo zypper refresh && sudo zypper install fasetka
```

Пакет додає Fasetka у меню програм і вмикає мініатюри у файловому менеджері. Видалити:
`apt remove fasetka`, `dnf remove fasetka` або `zypper remove fasetka`. Окремий `.deb` / `.rpm` зі сторінки випуску
ставиться так само (`sudo apt install ./fasetka_*.deb`, `sudo dnf install ./fasetka-*.rpm`), але сам не оновлюється.

## Linux: AppImage і tar.gz

```bash
chmod +x Fasetka-*-x86_64.AppImage && ./Fasetka-*-x86_64.AppImage
./Fasetka-*-x86_64.AppImage --install-desktop       # пункт у меню для цього користувача
./Fasetka-*-x86_64.AppImage --install-thumbnailer   # мініатюри (попросить sudo)
```

`libfuse2` не потрібна. tar.gz розпаковується в теку; запуск — `bin/fasetka` (усередині README.txt).

## Windows

Запустіть `…-setup.exe`. Він спитає, ставити лише для вас (без прав адміністратора,
`%LOCALAPPDATA%\Programs\Fasetka`) чи для всіх. Додає Fasetka у меню «Пуск», у «Відкрити за допомогою» для всіх
форматів, які програма читає (типову програму не захоплює), і, якщо позначено, мініатюри в Провіднику.
Видалення — «Параметри → Програми»; інсталятор спитає, чи видаляти й ваші налаштування.

Збірки поки не підписані, тож SmartScreen один раз покаже «Windows захистила ваш комп'ютер»:
**Докладніше → Усе одно запустити**.

Без встановлення: розпакуйте `…-windows-x64.zip` будь-куди й запустіть `fasetka.exe`.

## macOS

Відкрийте `.dmg` і перетягніть **Fasetka** у **Програми**. Програма ще не підписана Apple: першого разу
правий клік → **Відкрити** → **Відкрити**. На macOS 15 цього пункту немає: спробуйте відкрити один раз, потім
Системні параметри → Приватність і безпека → **Усе одно відкрити**. Або в Терміналі:
`xattr -dr com.apple.quarantine /Applications/Fasetka.app`.

## Налаштування

Налаштування й список нещодавніх: `~/.local/share/Fasetka/Fasetka/` (Linux), `%APPDATA%\Fasetka\Fasetka\` (Windows),
`~/Library/Application Support/Fasetka/Fasetka/` (macOS).

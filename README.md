# PLOPAL OS · Android 16 Gaming

[**Завантажити лаунчер для Windows x64**](https://github.com/Fort1k3FN/PLOPAL-UPDATE/raw/refs/heads/downloads/android16-gaming/PLOPAL-Launcher-Gaming.zip) · [Інструкція](guide.md) · [SHA-256](SHA256SUMS) · [Випуск ОС](https://github.com/Fort1k3FN/PLOPAL-UPDATE/releases/tag/plopal-os-android16-gaming-v1)

Для встановлення Gaming потрібні Windows x64, апаратна віртуалізація, Windows Hypervisor Platform (WHPX), інтернет та локальний диск NTFS. Лаунчер сам завантажує ОС з GitHub і SDK з Google. Вхід у GitHub, WSL та Build Center для цього не потрібні.

## Перше встановлення

1. Звір SHA-256 архіву з [контрольною сумою](SHA256SUMS). Закрий попередній PLOPAL через системний трей. Розпакуй усі файли ZIP в окрему папку, запусти **plopal.exe** й увійди в PLOPAL.
2. У розділі **Середовища** у верхньому рядку **Android 16 Gaming** натисни **Встановити Gaming**. Якщо вже бачиш **Запустити Gaming**, лаунчер знайшов готовий профіль.
3. Вибери місткість диска для ігор і даних. Можна вибрати **8, 16, 24, 32, 48 або 64 ГіБ**. Для цієї збірки залиш на диску NTFS обрану місткість і ще приблизно **12 ГіБ**. Для диска на 24 ГіБ підготуй **36 ГіБ вільного місця**. Підказка змінюється разом із вибором диска. Під час встановлення лаунчер перевірить фактичний розмір образу.
4. Переглянь і прийми умови Google Android SDK, якщо погоджуєшся. Вибери папку й дочекайся завершення завантаження та перевірки файлів. Натисни **Запустити Gaming**. Підготовка особистого диска під час першого запуску може зайняти кілька хвилин.

**Обсяг завантаження.** Лаунчер займає 9,8 МіБ, архів Gaming ще 958,4 МіБ. Android Emulator і Platform-Tools з Google потребують ще 443,3 МіБ трафіку. Файли розпакованої системи займають 3,69 ГіБ. Особистий диск Android створюється окремо.

![Середовища та кнопка Встановити Gaming](gaming-setup.png)

![Вибір диска для ігор і умови Android SDK](gaming-storage.png)

## Як перенести завантажений пакет на інший ПК

Для звичайного встановлення достатньо ZIP лаунчера. Щоб один раз завантажити образ для кількох ПК, збережи ці три файли разом у папку **Android16Gaming** поряд із папкою **runtime**. Залиш назви без змін. Відкрий **Середовища → Встановити Gaming**. Лаунчер перевірить файли і використає їх замість повторного завантаження ОС. Для SDK і входу в PLOPAL потрібен інтернет.

| Файл збірки gaming-20261220-000530-8a1bb53a | Обсяг |
|---|---:|
| [android16.json](https://github.com/Fort1k3FN/PLOPAL-UPDATE/releases/download/plopal-os-android16-gaming-v1/android16.json) | 556 байт |
| [android16-001.bin](https://github.com/Fort1k3FN/PLOPAL-UPDATE/releases/download/plopal-os-android16-gaming-v1/android16-001.bin) | 512 МіБ |
| [android16-002.bin](https://github.com/Fort1k3FN/PLOPAL-UPDATE/releases/download/plopal-os-android16-gaming-v1/android16-002.bin) | 446,4 МіБ |

[Контрольні суми файлів ОС](GAMING-SHA256SUMS) · [Сторінка випуску GitHub](https://github.com/Fort1k3FN/PLOPAL-UPDATE/releases/tag/plopal-os-android16-gaming-v1)

## Що входить у комплект

Це тестовий портативний лаунчер без цифрового підпису Authenticode. Gaming працює у власному вікні та має окремі дані від Lab і Android 12. Образ AOSP x86-64 підтримує застосунки ARM64 через Berberis. Сервіси Google, ігри, облікові записи та особисті файли у комплект не входять. Для тестів використовуй окремий акаунт і дотримуйся правил гри щодо емуляторів.

[Ліцензії Windows](WINDOWS_LIBRARIES.md) · [Ліцензія scrcpy](SCRCPY_LICENSE.md)

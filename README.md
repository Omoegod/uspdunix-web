# uspd-web

> Веб-конфигуратор УСПД для Linux **ARMv7**

[![Releases](https://img.shields.io/github/v/release/Omoegod/uspdunix-web?label=release&style=flat-square)](https://github.com/Omoegod/uspdunix-web/releases)
[![Platform](https://img.shields.io/badge/platform-linux%20armv7-blue?style=flat-square)](https://github.com/Omoegod/uspdunix-web)
[![Go](https://img.shields.io/badge/go-1.26-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev)

Публичный репозиторий с готовыми сборками **uspd-web** — веб-интерфейса для настройки УСПД и RouterRF (режим Expert, QuickStart, конфигурация RF).

Исходный код — в приватном репозитории разработчика. Здесь публикуются только **собранные артефакты** при выпуске новой версии (git-тег `vX.Y.Z`).

---

## Что внутри

| Артефакт | Описание |
|----------|----------|
| `uspd-web` | Исполняемый файл для Linux ARMv7 (`onDevice=true`) |
| `web/` | Статика и HTML-шаблоны |
| `uspd-web-update.sh` | Скрипт ручной установки из локального `.tar.gz` |
| **Releases** | Архив `uspd-web-X.Y.Z.tar.gz` (бинарник + `web/` + скрипт) |

Версия встроена в бинарник при сборке (из git-тега). В интерфейсе: **Expert → Обновление** (`/expert/update`).

---

## Требования

- Linux **ARMv7** (32-bit), Debian/Ubuntu на Orange Pi и аналогах
- Бинарник и каталог `web/` в **одной директории** (по умолчанию `/opt/uspd-web`)
- Доступ к УСПД и RouterRF по `127.0.0.1` (сборка для работы **на самом устройстве**)
- Для обновления через веб: исходящий HTTPS к `github.com` (скачивание через Go, **curl/wget на УСПД не нужны**)

---

## Первая установка

### Вариант A — с компьютера (scp)

На Mac/PC скачайте архив из [Releases](https://github.com/Omoegod/uspdunix-web/releases):

```bash
VERSION=1.0.87
curl -L -o uspd-web-${VERSION}.tar.gz \
  "https://github.com/Omoegod/uspdunix-web/releases/download/v${VERSION}/uspd-web-${VERSION}.tar.gz"

scp uspd-web-${VERSION}.tar.gz orangepi@<IP-УСПД>:/home/orangepi/
```

На УСПД:

```bash
mkdir -p /opt/uspd-web
tar -xzf /home/orangepi/uspd-web-${VERSION}.tar.gz -C /opt/uspd-web
chmod +x /opt/uspd-web/uspd-web
cd /opt/uspd-web
nohup ./uspd-web >> ./uspd.log 2>&1 &
```

### Вариант B — скрипт установки

Если архив уже на устройстве:

```bash
chmod +x uspd-web-update.sh
./uspd-web-update.sh /opt/uspd-web /home/orangepi/uspd-web-1.0.87.tar.gz
```

### Вариант C — клонирование репозитория

```bash
git clone https://github.com/Omoegod/uspdunix-web.git /opt/uspd-web
cd /opt/uspd-web
chmod +x uspd-web uspd-web-update.sh
nohup ./uspd-web >> ./uspd.log 2>&1 &
```

---

## Запуск

Веб-интерфейс:

```
http://<IP-устройства>:8080
```

Логин по умолчанию: `admin` / `-` (см. переменные окружения).

### Запуск без systemd (типично для УСПД)

```bash
cd /opt/uspd-web
nohup ./uspd-web >> ./uspd.log 2>&1 &
```

Остановка:

```bash
pkill -x uspd-web
```

### Запуск через systemd

На устройстве, из каталога с уже распакованным приложением:

```bash
sudo ./uspd-web-install-service.sh /opt/uspd-web
```

Скрипт ставит `/etc/systemd/system/uspd-web.service`, включает автозапуск и стартует сервис. Если процесс сам завершится, systemd поднимет его снова через 5 секунд. `systemctl stop uspd-web` останавливает сервис до явного `systemctl start`.

Лог: `journalctl -u uspd-web -f`. Дополнительные переменные — в `/etc/uspd-web.env` (файл создаётся один раз).

При наличии unit обновление перезапускает сервис через `systemctl restart`.

---

## Обновление через веб (рекомендуется)

1. Войти в Expert.
2. Открыть **Обновление** в боковом меню.
3. **Проверить** — сравнение текущей версии с последним релизом на GitHub.
4. **Установить обновление** — приложение:
   - скачивает `uspd-web-X.Y.Z.tar.gz` в домашний каталог пользователя (`~/`);
   - распаковывает файлы в каталог установки;
   - перезапускает процесс (`systemctl` или `nohup`).

Соединение может прерваться на 10–30 секунд — это нормально.

**Лог установки:** `~/uspd-web-update.log` (например `/home/orangepi/uspd-web-update.log`).

**Лог приложения:** `/opt/uspd-web/uspd.log`.

---

## Ручное обновление

Скачайте новый архив (с Mac через scp или из Releases) и выполните:

```bash
./uspd-web-update.sh /opt/uspd-web /home/orangepi/uspd-web-1.0.88.tar.gz
```

Скрипт:

1. распаковывает архив в каталог установки;
2. пробует `systemctl restart uspd-web`;
3. если unit не настроен — останавливает старый процесс и запускает `./uspd-web` через `nohup`.

Пароль sudo (только если каталог установки недоступен на запись):

```bash
export USPD_SUDO_PASSWORD='your_password'
./uspd-web-update.sh /opt/uspd-web /home/orangepi/uspd-web-1.0.88.tar.gz
```

---

## Переменные окружения

| Переменная | По умолчанию (onDevice) | Описание |
|------------|-------------------------|----------|
| `USPD_WEB_ADDR` | `:8080` | Адрес и порт веб-сервера |
| `USPD_DEVICE_ADDR` | `127.0.0.1:50005` | Адрес конфигуратора УСПД |
| `USPD_RF_HOST` | `127.0.0.1` | Хост RouterRF |
| `USPD_RF_PORT` | `10001` | Порт RouterRF |
| `USPD_WEB_USER` | - | Логин веб-интерфейса |
| `USPD_WEB_PASSWORD` | - | Пароль веб-интерфейса |
| `USPD_DEVICE_USER` | - | Логин к УСПД (фоновые запросы) |
| `USPD_DEVICE_PASSWORD` | - | Пароль к УСПД |
| `USPD_RELEASE_REPO` | `Omoegod/uspdunix-web` | GitHub-репозиторий релизов |
| `USPD_WEB_INSTALL_PATH` | `/opt/uspd-web` | Каталог установки |
| `USPD_WEB_BINARY` | `uspd-web` | Имя бинарника |
| `USPD_WEB_SERVICE` | `uspd-web` | Имя systemd unit |
| `USPD_SUDO_PASSWORD` | — | Пароль sudo для установки в `/opt` и systemctl |
| `USPD_WEB_VERSION` | — | Переопределение версии (обычно не нужно) |

Пример:

```bash
USPD_WEB_ADDR=:80 USPD_WEB_PASSWORD='secret' nohup ./uspd-web >> ./uspd.log 2>&1 &
```

---

## Версии релизов

Формат тега: **`vX.Y.Z`** (например `v1.0.87`, `v1.0.88`).

- `v1.0.8` и `v1.0.88` — разные версии (сравнение по числам).
- Версия задаётся **git-тегом** при сборке, не вручную в конфиге.

Актуальные релизы: [**Releases**](https://github.com/Omoegod/uspdunix-web/releases).

---

## Структура архива

```
uspd-web-1.0.87.tar.gz
├── uspd-web                      # бинарник (linux/armv7)
├── uspd-web-update.sh            # скрипт обновления
├── uspd-web-install-service.sh   # установка systemd-сервиса
└── web/
    ├── static/           # CSS, JavaScript
    └── templates/        # HTML-шаблоны
```

---

## Диагностика

| Симптом | Что проверить |
|---------|----------------|
| В вебе версия `dev` | Бинарник собран без тега; установите релиз из GitHub |
| Обновление скачалось, версия не изменилась | `cat ~/uspd-web-update.log`; перезапустите: `pkill -x uspd-web && cd /opt/uspd-web && nohup ./uspd-web >> ./uspd.log 2>&1 &` |
| `ERROR: tarball not found` | Архив удалён; скачайте снова или положите в `~/` |
| `systemctl ... not available, using nohup` | Нормально без systemd; смотрите `uspd.log` |
| `Killed` при установке | Нехватка RAM; проверьте `free -m`, посторонние процессы |

Проверка процесса:

```bash
ps aux | grep '[u]spd-web'
tail -20 /opt/uspd-web/uspd.log
cat ~/uspd-web-update.log
```

---

## Лицензия

Проприетарное ПО. Все права защищены.

# Чеклист: Web App в Azure

> Замініть `<ПРІЗВИЩЕ>` на своє прізвище латиницею, малими літерами (напр. `petrenko`).
> Ім'я застосунку має бути **глобально унікальним**, бо стане частиною URL: `<ПРІЗВИЩЕ>-card`.

Оберіть **один** застосунок: `card` (візитка), `game` (Flappy Bird), `weather` (погода).
Далі два способи розгортання. Виберіть один: **А** не потребує Git і команд, **Б** швидший, якщо ви вже працюєте з терміналом.

---

## Спосіб А. Портал + zip-архів

### А1. Створіть Web App
1. Відкрийте https://portal.azure.com, увійдіть університетською поштою.
2. Угорі в пошуку введіть **App Services** → **Create** → **Web App**.
3. Заповніть форму:

| Поле | Значення |
|---|---|
| Resource Group | **Create new**, напр. `<ПРІЗВИЩЕ>-rg` |
| Name | `<ПРІЗВИЩЕ>-card` (унікальне в усьому світі) |
| Publish | **Code** |
| Runtime stack | `card`, `game`: **Node 20 LTS** або **22 LTS**. `weather`: **Python 3.12** |
| Operating System | **Linux** |
| Region | регіон, дозволений вашою підпискою (див. таблицю помилок) |
| Pricing plan | **Free F1** |

4. **Review + create** → **Create**. Зачекайте 1-2 хвилини, натисніть **Go to resource**.
5. Якщо відкрити URL зараз, ви побачите технічну сторінку Microsoft. Це нормально: код ще не завантажено.

### А2. Підготуйте zip
Файли застосунку вже лежать у папці (`card/`, `game/` або `weather/`). Потрібен архів, де **у корені** є `package.json`, `server.js` і папка `public` (для Python: `app.py`, `requirements.txt`, `static`).

```
✅ правильно:                    ❌ неправильно:
game-deploy.zip                  game-deploy.zip
├── package.json                 └── game/
├── server.js                        ├── package.json
└── public/                          └── ...
    └── index.html
```

- Готові архіви: `card-deploy.zip`, `game-deploy.zip`, `weather-deploy.zip`.
- Власний архів: відкрийте папку застосунку, виділіть **вміст** (а не саму папку), ПКМ → *Надіслати → Стиснена папка* (Windows) або *Compress* (macOS).

### А3. Завантажте архів
1. У вашому Web App відкрийте **Deployment → Deployment Center**.
2. Оберіть **Manual deployment (Push)** і перетягніть zip у вікно.
3. Дочекайтесь трьох зелених кроків: **Upload → Build → Deploy** (1-3 хвилини).
4. Натисніть **Browse application** або відкрийте `https://<ім'я>.azurewebsites.net`.

---

## Спосіб Б. Cloud Shell + одна команда

1. На порталі натисніть іконку **Cloud Shell** (`>_`), оберіть **Bash**. Якщо просить сховище: «No storage account required».
2. Отримайте код:
```bash
git clone https://github.com/denis-sch/Univer.git
cd Univer/azure-workshop
```
3. Перейдіть у папку застосунку й розгорніть:

```bash
cd card      # або game
az webapp up --name <ПРІЗВИЩЕ>-card --runtime "NODE:20-lts" --sku F1 --location westeurope
```
```bash
cd weather
az webapp up --name <ПРІЗВИЩЕ>-weather --runtime "PYTHON:3.12" --sku F1 --location westeurope
```

Деплой триває 2-4 хвилини, в кінці команда покаже URL.

---

## Змініть і задеплойте знову

Редагуйте `public/index.html` (для погоди: `static/index.html`). Місця для правок позначені `✏️`.

- **Візитка:** кольори в `:root`, ім'я, роль, навички, контакти.
- **Гра:** `GRAVITY`, `GAP`, `SPEED`, `BIRD_COLOR` на початку скрипта.
- **Погода:** місто за замовчуванням в останньому рядку, `load('Львів')`.

Потім повторіть **ту саму дію**: новий zip через **New deployment** (спосіб А) або та сама команда `az webapp up ...` (спосіб Б). Оновіть сайт через **Ctrl+F5**, щоб не бачити кеш.

## Огляд у порталі
Resource groups → ваша група → Web App:
- **Overview:** URL, статус, Stop/Restart
- **Log stream:** логи наживо
- **Environment variables** (Settings): змінні середовища
- **Metrics:** запити, час відповіді

## Прибирання (обов'язково)
Resource groups → ваша група → **Delete resource group** (введіть її ім'я для підтвердження). Або в Cloud Shell:
```bash
az group list -o table
az group delete --name <ІМ'Я-ГРУПИ> --yes --no-wait
```

---

## Якщо щось не працює

| Симптом | Причина | Рішення |
|---|---|---|
| Build failed: `Couldn't detect a version for the platform 'nodejs'` | У zip немає `package.json` у корені: заархівовано лише `index.html` або всю папку цілком | Перепакуйте **вміст** папки застосунку (див. А2) або візьміть готовий `*-deploy.zip` |
| Python: Build failed, не знайдено платформу | У zip немає `requirements.txt` у корені | Те саме: `app.py` і `requirements.txt` мають лежати в корені архіву |
| Сайт показує технічну сторінку Microsoft | Код ще не завантажено або деплой не завершився | Дочекайтесь зеленого **Deploy**, оновіть сторінку |
| Сайт відкрився, але canvas у грі порожній | Старий кеш або стара версія гри | Завантажте актуальний `game-deploy.zip`, натисніть Ctrl+F5, перевірте консоль (F12) |
| Зміни не з'явилися на сайті | Кеш браузера або деплой не завершився | Ctrl+F5, перевірте статус у Deployment Center |
| `Website name already exists` | Ім'я зайняте | Додайте цифри або ініціали |
| Помилка регіону або квоти | Підписка дозволяє не всі регіони | Інший регіон: `polandcentral`, `swedencentral`, `northeurope` (у порталі зі списку, у CLI через `--location`) |
| Python: `Application Error` після перейменування файлів | Azure шукає `app.py` з об'єктом `app` | Поверніть назви або вкажіть команду запуску: `az webapp config set --name <ім'я> --startup-file "gunicorn --bind=0.0.0.0 <файл>:<об'єкт>"` |
| Сторінка погоди без графіка | Chart.js не завантажився з CDN | Перевірте доступ до `cdn.jsdelivr.net`, спробуйте іншу мережу |

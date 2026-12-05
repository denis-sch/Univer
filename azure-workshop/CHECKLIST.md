# Чеклист: Web App в Azure за 10 хвилин

> Замініть `<ПРІЗВИЩЕ>` на своє прізвище латиницею, малими літерами (напр. `petrenko`).
> Ім'я застосунку має бути **глобально унікальним**: `<ПРІЗВИЩЕ>-kn31-app`.

## 1. Вхід і Cloud Shell
1. Відкрийте https://portal.azure.com і увійдіть університетською поштою.
2. Натисніть іконку **Cloud Shell** (`>_`) угорі, оберіть **Bash**.
   (Якщо просить створити сховище: оберіть "No storage account required", підписку.)

## 2. Отримайте код
```bash
git clone https://github.com/<ВАШ-АКАУНТ>/azure-workshop.git
cd azure-workshop
```

## 3. Розгортання (оберіть ОДИН застосунок)

### Візитка (Node.js)
```bash
cd card
az webapp up --name <ПРІЗВИЩЕ>-card --runtime "NODE:20-lts" --sku F1 --location westeurope
```

### Flappy Bird (Node.js)
```bash
cd game
az webapp up --name <ПРІЗВИЩЕ>-game --runtime "NODE:20-lts" --sku F1 --location westeurope
```

### Погода (Python)
```bash
cd weather
az webapp up --name <ПРІЗВИЩЕ>-weather --runtime "PYTHON:3.12" --sku F1 --location westeurope
```
Для Python після деплою один раз вкажіть команду запуску:
```bash
az webapp config set --name <ПРІЗВИЩЕ>-weather --startup-file "gunicorn --bind=0.0.0.0 app:app"
```

Деплой триває 2-4 хвилини. В кінці команда покаже URL: `https://<ім'я>.azurewebsites.net`.

> Якщо регіон `westeurope` не дозволений вашою підпискою, спробуйте `polandcentral`, `swedencentral` або `northeurope`.

## 4. Змініть і задеплойте знову
Редагуйте файл прямо в Cloud Shell:
```bash
code .        # відкриє редактор у браузері
```
Потім з тієї ж папки повторіть **ту саму команду** `az webapp up ...`, зміни з'являться на сайті.

- Візитка: ім'я, роль, кольори у `public/index.html`
- Гра: `GRAVITY`, `GAP`, `SPEED`, `BIRD_EMOJI` у `public/index.html`
- Погода: місто за замовчуванням в останньому рядку `load('Львів')`

## 5. Огляд у порталі
Resource groups → ваша група → Web App:
- **Overview**: URL, статус, Stop/Restart
- **Log stream**: логи наживо
- **Configuration**: змінні середовища
- **Metrics**: запити, час відповіді

## 6. Прибирання (обов'язково)
```bash
az group list -o table
az group delete --name <ІМ'Я-ГРУПИ> --yes --no-wait
```

## Якщо щось не працює
| Проблема | Рішення |
|---|---|
| `Website name already exists` | Змініть ім'я, додайте цифри |
| Сайт показує сторінку Azure за замовчуванням | Зачекайте 1-2 хв і оновіть (Ctrl+F5) |
| Python: `Application Error` | Перевірте startup-команду з кроку 3 і Log stream |
| Помилка регіону / квоти | Інший `--location` |

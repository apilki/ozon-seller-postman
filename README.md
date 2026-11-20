# @apilki/ozon-seller — Postman Collection

**Запросов: 482 · Собрано: 2026-11-20**

Готовая [Postman Collection v2.1](postman/collection.json) для **OZON Seller API**:
все 482 операции официальной спецификации, по папкам-разделам. Собрана из
спецификации конвертером `openapi-to-postmanv2` и проверена на полноту
(число запросов = число операций в спецификации).

Перезаписывается пайплайном apilki при каждом изменении API OZON — руками не
редактируется.

## Как импортировать

1. Скачайте [`postman/collection.json`](postman/collection.json).
2. Postman → **Import** → выберите файл.
3. Заполните переменные коллекции: `clientId` и `apiKey` (личный кабинет OZON Seller →
   Настройки → API-ключи). Авторизация уже подставлена во все запросы, разово править
   482 запроса не нужно.
4. `baseUrl` менять не нужно, если вы работаете с боевым контуром.

## Связанное

- Типизированный клиент с тем же покрытием: [apilki/ozon-seller-typescript](https://github.com/apilki/ozon-seller-typescript)
- Официальная документация API: <https://docs.ozon.ru/api/seller/>

## Лицензия

MIT © apilki. Спецификация API принадлежит OZON.

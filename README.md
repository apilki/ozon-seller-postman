# @apilki/ozon-seller — Postman Collection

**Запросов: 482 · Собрано: 2026-11-20**

Готовая [Postman Collection v2.1](postman/collection.json) для **OZON Seller API**: 482 запроса — все операции официальной спецификации, по папкам-разделам.

Полнота проверяется при сборке: число запросов = число операций в спецификации,
иначе сборка падает. Коллекция перезаписывается пайплайном apilki при каждом
изменении API — руками не редактируется.

## Как импортировать

1. Скачайте [`postman/collection.json`](postman/collection.json).
2. Postman → **Import** → выберите файл.
3. Заполните переменные коллекции `clientId` и `apiKey` (личный кабинет OZON Seller →
   Настройки → API-ключи). Авторизация уже подставлена во все запросы — править 482
   запроса руками не нужно.

## Связанное

- Типизированный клиент с тем же покрытием: [apilki/ozon-seller-typescript](https://github.com/apilki/ozon-seller-typescript)
- Официальная документация API: <https://docs.ozon.ru/api/seller/>
- Сам артефакт: <https://github.com/apilki/ozon-seller-postman>

## Лицензия

MIT © apilki. Спецификация API принадлежит правообладателю.

# Задание 3. Архитектура PUSH-уведомлений

## 1. Контекст

В мобильное приложение интернет-магазина «Петрушка Зеленая» нужно добавить PUSH-уведомления.

Типы уведомлений:

1. заказ слишком долго лежит без действий в корзине;
2. товар в корзине стал недоступен;
3. заказ был отменен;
4. рекламные рассылки и другие маркетинговые уведомления.

Предполагается backend с микросервисной архитектурой.

## 2. Верхнеуровневая схема

Схема в SVG: [diagrams/push-architecture.svg](../diagrams/push-architecture.svg)

Исходник Mermaid: [diagrams/push-architecture.mmd](../diagrams/push-architecture.mmd)

```mermaid
flowchart LR
    mobile[Mobile App]
    bff[Mobile BFF / API Gateway]

    order[Order Service]
    cart[Cart Service]
    catalog[Catalog & Inventory Service]
    marketing[Marketing / Campaign Service]
    profile[User Profile & Preferences Service]
    device[Device Token Service]

    bus[(Message Broker\nKafka / RabbitMQ)]
    notification[Notification Orchestrator]
    template[Template Service]
    notifdb[(Notification DB)]
    scheduler[Scheduler / Retry Worker]
    provider[Push Provider Adapter\nAPNs / FCM / Huawei]
    external[External Push Providers]

    mobile --> bff
    bff --> cart
    bff --> order
    bff --> device

    order --> bus
    cart --> bus
    catalog --> bus
    marketing --> bus

    bus --> notification
    scheduler --> notification
    notification --> profile
    notification --> device
    notification --> template
    notification --> notifdb
    notification --> provider
    provider --> external
    external --> mobile
```

## 3. Основные компоненты

### 3.1. Mobile App

Отвечает за:

- запрос разрешения пользователя на PUSH-уведомления;
- получение push-токена от операционной системы;
- передачу токена на backend;
- обработку открытия уведомления;
- переход на нужный экран приложения по deep link.

### 3.2. Mobile BFF / API Gateway

Единая точка входа для мобильного приложения.

Функции:

- принимает запросы от приложения;
- проксирует регистрацию push-токенов;
- отдает настройки уведомлений;
- скрывает внутреннюю микросервисную структуру от мобильного клиента.

### 3.3. Device Token Service

Хранит push-токены устройств.

Пример данных:

- `user_id`;
- `device_id`;
- `platform`: `ios`, `android`, `huawei`;
- `push_token`;
- `app_version`;
- `locale`;
- `timezone`;
- `is_active`;
- дата последнего обновления токена.

Задачи:

- регистрировать и обновлять токены;
- деактивировать невалидные токены;
- возвращать список активных устройств пользователя для отправки PUSH.

### 3.4. User Profile & Preferences Service

Хранит профиль пользователя и настройки коммуникаций.

Примеры настроек:

- согласие на маркетинговые уведомления;
- согласие на сервисные уведомления;
- язык;
- часовой пояс;
- quiet hours, если они поддерживаются;
- предпочтительный канал коммуникации.

Сервисные уведомления, например отмена заказа, отправляются отдельно от маркетинговых рассылок. Рекламные рассылки учитывают согласие пользователя на маркетинг.

### 3.5. Order Service

Отвечает за заказы и генерирует события:

- `OrderCreated`;
- `OrderStatusChanged`;
- `OrderCancelled`;
- `OrderDeliveryDelayed`.

Для уведомления «заказ слишком долго лежит без действий» возможны два варианта:

1. если речь именно о заказе, который создан, но долго не обрабатывается, событие генерирует `Order Service`;
2. если речь о корзине, в которой пользователь долго не оформляет заказ, событие генерирует `Cart Service` или отдельный `Abandoned Cart Scheduler`.

В рамках архитектуры лучше разделить эти сценарии, потому что «заказ» и «корзина» — разные сущности.

### 3.6. Cart Service

Отвечает за корзину пользователя.

Может генерировать события:

- `CartCreated`;
- `CartUpdated`;
- `CartAbandoned`;
- `CartItemUnavailable`.

Событие `CartItemUnavailable` может появиться после получения изменения остатков или доступности товара от `Catalog & Inventory Service`.

### 3.7. Catalog & Inventory Service

Хранит информацию о товарах, ценах и остатках.

Генерирует события:

- `ProductBecameUnavailable`;
- `ProductBecameAvailable`;
- `ProductPriceChanged`;
- `StockChanged`.

Эти события нужны не только для PUSH, но и для актуализации корзин, каталога и витрин.

### 3.8. Marketing / Campaign Service

Отвечает за рекламные и промо-рассылки.

Функции:

- создание кампаний;
- сегментация пользователей;
- планирование времени отправки;
- генерация события `MarketingPushRequested`;
- учет согласия пользователя на маркетинговые коммуникации.

### 3.9. Message Broker

Подходит Kafka или RabbitMQ.

Назначение:

- развязать сервисы-источники событий и сервис отправки PUSH;
- обеспечить асинхронную обработку;
- выдерживать пики нагрузки;
- поддерживать повторную обработку при сбоях.

Примеры топиков/очередей:

- `order.events`;
- `cart.events`;
- `catalog.events`;
- `marketing.push.requests`;
- `notification.push.send`;
- `notification.push.retry`;
- `notification.push.dlq`.

### 3.10. Notification Orchestrator

Центральный сервис, который принимает события и решает, нужно ли отправлять уведомление.

Основные шаги:

1. получить событие из брокера;
2. проверить тип события;
3. проверить идемпотентность, чтобы не отправить дубль;
4. получить настройки пользователя;
5. проверить согласия, quiet hours и лимиты частоты отправки;
6. выбрать шаблон уведомления;
7. подставить данные в шаблон;
8. получить активные push-токены пользователя;
9. отправить уведомление через адаптер провайдера;
10. сохранить результат отправки в БД;
11. при временной ошибке отправить сообщение в retry-очередь;
12. при постоянной ошибке деактивировать токен или отправить событие в DLQ.

### 3.11. Template Service

Хранит шаблоны уведомлений.

Примеры шаблонов:

| Тип события | Заголовок | Текст |
|---|---|---|
| `OrderCancelled` | Заказ отменен | Заказ №{order_number} был отменен |
| `CartItemUnavailable` | Товар недоступен | {product_name} больше нельзя заказать. Проверьте корзину |
| `CartAbandoned` | Вы забыли товары в корзине | Завершите заказ, пока товары еще доступны |
| `MarketingPushRequested` | Акция дня | Скидки на товары из вашей корзины сегодня |

Шаблоны должны поддерживать локализацию и переменные.

### 3.12. Push Provider Adapter

Отвечает за интеграцию с внешними провайдерами:

- APNs для iOS;
- FCM для Android;
- Huawei Push Kit, если приложение поддерживает устройства без Google Services.

Адаптер скрывает различия между провайдерами и возвращает нормализованный статус отправки.

### 3.13. Notification DB

Хранит историю уведомлений и статусы.

Пример полей:

- `notification_id`;
- `event_id`;
- `user_id`;
- `type`;
- `title`;
- `body`;
- `status`: `created`, `sent`, `failed`, `skipped`, `delivered`, `opened`;
- `provider`;
- `created_at`;
- `sent_at`;
- `failure_reason`.

## 4. Процесс отправки PUSH

Схема в SVG: [diagrams/push-flow.svg](../diagrams/push-flow.svg)

Исходник Mermaid: [diagrams/push-flow.mmd](../diagrams/push-flow.mmd)

```mermaid
sequenceDiagram
    participant Source as Source Service
    participant Broker as Message Broker
    participant Notif as Notification Orchestrator
    participant Pref as Preferences Service
    participant Tokens as Device Token Service
    participant Tpl as Template Service
    participant Provider as Push Provider
    participant App as Mobile App

    Source->>Broker: Publish domain event
    Broker->>Notif: Consume event
    Notif->>Notif: Check idempotency and event type
    Notif->>Pref: Get user preferences
    Pref-->>Notif: Preferences and consents
    Notif->>Tpl: Get template
    Tpl-->>Notif: Localized template
    Notif->>Tokens: Get active device tokens
    Tokens-->>Notif: Device tokens
    Notif->>Provider: Send push
    Provider-->>Notif: Send result
    Provider-->>App: Push notification
    Notif->>Notif: Save status and metrics
```

## 5. Как отправляются разные типы уведомлений

### 5.1. Товар в корзине стал недоступен

1. `Catalog & Inventory Service` фиксирует изменение доступности товара.
2. Сервис публикует событие `ProductBecameUnavailable`.
3. `Cart Service` получает событие и находит активные корзины, где есть этот товар.
4. `Cart Service` публикует событие `CartItemUnavailable` для каждого пользователя или батчами.
5. `Notification Orchestrator` получает событие и отправляет сервисный PUSH.
6. При открытии уведомления приложение ведет пользователя в корзину.

Рекомендуемый deep link:

```text
petrushka://cart?reason=item_unavailable&product_id={product_id}
```

### 5.2. Заказ отменен

1. В `Order Service` заказ получает статус `cancelled`.
2. `Order Service` публикует событие `OrderCancelled`.
3. `Notification Orchestrator` отправляет сервисный PUSH.
4. При открытии уведомления пользователь попадает на экран заказа.

Рекомендуемый deep link:

```text
petrushka://orders/{order_id}
```

### 5.3. Заказ слишком долго не обрабатывается

Если это уже созданный заказ:

1. `Order Service` или отдельный `Order SLA Monitor` отслеживает время в статусе.
2. Если заказ слишком долго находится в одном статусе, публикуется событие `OrderDeliveryDelayed` или `OrderProcessingDelayed`.
3. `Notification Orchestrator` отправляет PUSH пользователю.

Если речь о брошенной корзине:

1. `Cart Service` хранит время последнего изменения корзины.
2. `Scheduler` периодически ищет корзины, которые не обновлялись заданное время.
3. Публикуется событие `CartAbandoned`.
4. `Notification Orchestrator` проверяет, можно ли отправить напоминание, и отправляет PUSH.

### 5.4. Рекламные рассылки

1. Маркетолог создает кампанию в `Marketing / Campaign Service`.
2. Сервис формирует сегмент пользователей.
3. Проверяется согласие на маркетинговые уведомления.
4. В нужное время публикуется событие `MarketingPushRequested`.
5. `Notification Orchestrator` дополнительно проверяет частотные лимиты и quiet hours.
6. PUSH отправляется через провайдера.

## 6. Важные архитектурные решения

### 6.1. Событийная модель

PUSH не должен отправляться напрямую из `Order Service`, `Cart Service` или `Catalog Service`. Эти сервисы должны публиковать доменные события, а отдельный сервис уведомлений должен обрабатывать их.

Плюсы:

- сервисы слабее связаны друг с другом;
- проще добавлять SMS, email и in-app уведомления;
- проще ретраить отправку;
- проще масштабировать отправку уведомлений отдельно от заказов и корзины.

### 6.2. Идемпотентность

Каждое событие должно иметь `event_id`. `Notification Orchestrator` должен проверять, не обрабатывалось ли событие раньше.

Это защищает от повторной отправки PUSH при повторной доставке сообщения из брокера.

### 6.3. Retry и DLQ

Временные ошибки провайдера нужно ретраить.

Пример:

- 1-я попытка сразу;
- 2-я попытка через 1 минуту;
- 3-я попытка через 5 минут;
- 4-я попытка через 15 минут;
- после исчерпания попыток сообщение отправляется в `dead letter queue`.

Постоянные ошибки, например невалидный push-токен, не нужно ретраить. Такой токен нужно деактивировать.

### 6.4. Rate limit и антиспам

Для пользователя должны быть лимиты:

- не более N маркетинговых PUSH в день;
- не более N PUSH в час;
- не отправлять маркетинговые PUSH ночью;
- не дублировать одинаковое уведомление.

Сервисные уведомления об отмене заказа и недоступности товара должны иметь более высокий приоритет, чем маркетинговые.

### 6.5. Наблюдаемость

Нужны метрики:

- количество событий на входе;
- количество отправленных PUSH;
- количество ошибок по провайдерам;
- среднее время от события до отправки;
- количество невалидных токенов;
- CTR/open rate для маркетинговых уведомлений.

Нужны логи с `request_id`, `event_id`, `user_id`, `notification_id`.

## 7. Пример события для брокера

### OrderCancelled

```json
{
  "eventId": "evt_01JZK7T5V7M5C6AG0ZP7A1M5QK",
  "eventType": "OrderCancelled",
  "occurredAt": "2026-06-10T12:10:00+03:00",
  "source": "order-service",
  "userId": "user_12345",
  "payload": {
    "orderId": "ord_98765",
    "orderNumber": "PG-2026-000123",
    "cancelReason": "Товаров нет в наличии",
    "deepLink": "petrushka://orders/ord_98765"
  }
}
```

### CartItemUnavailable

```json
{
  "eventId": "evt_01JZK7W82Z7DJG3T90B1QJ1N9A",
  "eventType": "CartItemUnavailable",
  "occurredAt": "2026-06-10T12:15:00+03:00",
  "source": "cart-service",
  "userId": "user_12345",
  "payload": {
    "cartId": "cart_777",
    "productId": "prd_456",
    "productName": "Молоко 3,2%",
    "deepLink": "petrushka://cart?reason=item_unavailable&product_id=prd_456"
  }
}
```

## 8. Что нужно уточнить у заказчика

1. Какие уведомления считаются сервисными, а какие маркетинговыми?
2. Нужно ли получать отдельное согласие на рекламные PUSH?
3. Какие quiet hours должны применяться?
4. Какие частотные лимиты нужны для пользователя?
5. Какие языки и локали поддерживает приложение?
6. Какие платформы поддерживаем: iOS, Android, Huawei?
7. Должны ли PUSH дублироваться email/SMS/in-app уведомлением?
8. Нужна ли история уведомлений внутри приложения?
9. Нужна ли возможность отписаться от отдельных типов уведомлений?
10. Какие SLA по времени доставки уведомления?
11. Что считать «заказ слишком долго лежит без действий»: заказ в статусе или брошенную корзину?
12. Нужно ли A/B-тестирование текстов PUSH?
13. Где должны храниться шаблоны: в коде, CMS, админ-панели или отдельном сервисе?
14. Нужно ли учитывать часовой пояс пользователя при отправке?
15. Какие аналитические события нужно собирать: отправлено, доставлено, открыто, клик по deep link?

# Задание 2. Проектирование API для экрана выбора магазина

## 1. Контекст

В мобильном приложении интернет-магазина «Петрушка Зеленая» появляется новый экран выбора магазина-партнера.

На экране отображается список магазинов, например:

- METRO — ближайшая доставка сегодня 21:00–23:00;
- Ашан — ближайшая доставка сегодня 18:00–20:00;
- ВкусВилл — быстрая доставка от 20 до 60 минут;
- ВИКТОРИЯ — ближайшая доставка сегодня 17:00–19:00.

При клике на карточку магазина пользователь должен перейти на внешний ресурс партнера.

## 2. REST API запрос

### Метод

```http
GET /api/v1/partner-stores
```

### Назначение

Получить список магазинов-партнеров, доступных пользователю на экране выбора магазина.

### Query-параметры

| Параметр | Тип | Обязательность | Описание |
|---|---:|---:|---|
| `latitude` | number | нет | Широта адреса доставки пользователя. Используется для расчета доступности магазинов и ближайших слотов доставки. |
| `longitude` | number | нет | Долгота адреса доставки пользователя. |
| `city_id` | string | нет | Идентификатор города, если координаты не передаются. |
| `platform` | string | нет | Платформа приложения: `ios`, `android`, `web`. |
| `app_version` | string | нет | Версия приложения. Может использоваться для feature toggle. |

В запросе передаются либо координаты, либо город. Если адрес еще не выбран, API возвращает общий список партнеров для города по умолчанию.

### Заголовки

| Заголовок | Обязательность | Описание |
|---|---:|---|
| `Authorization` | нет | Токен авторизованного пользователя, если пользователь уже вошел в аккаунт. |
| `Accept-Language` | нет | Язык ответа, например `ru-RU`. |
| `X-Request-Id` | нет | Идентификатор запроса для трассировки. |

### Пример запроса

```http
GET /api/v1/partner-stores?latitude=55.751244&longitude=37.618423&platform=ios&app_version=2.14.0 HTTP/1.1
Host: api.petrushka-green.example
Accept: application/json
Accept-Language: ru-RU
Authorization: Bearer <access_token>
X-Request-Id: 7f3b6f6e-9d42-4d5a-91b8-4f7f97c9a8c1
```

### Пример cURL

```bash
curl -X GET 'https://api.petrushka-green.example/api/v1/partner-stores?latitude=55.751244&longitude=37.618423&platform=ios&app_version=2.14.0' \
  -H 'Accept: application/json' \
  -H 'Accept-Language: ru-RU' \
  -H 'Authorization: Bearer <access_token>' \
  -H 'X-Request-Id: 7f3b6f6e-9d42-4d5a-91b8-4f7f97c9a8c1'
```

## 3. Пример JSON-ответа

```json
{
  "data": {
    "screen": {
      "title": "Выберите магазин"
    },
    "stores": [
      {
        "id": "metro",
        "name": "METRO",
        "logo": {
          "url": "https://cdn.petrushka-green.example/partners/metro/logo.png",
          "backgroundColor": "#111111",
          "alt": "METRO"
        },
        "delivery": {
          "type": "scheduled",
          "title": "Ближайшая доставка",
          "dateText": "сегодня",
          "timeWindow": {
            "from": "21:00",
            "to": "23:00",
            "timezone": "Europe/Moscow"
          },
          "displayText": "Ближайшая доставка сегодня 21:00–23:00"
        },
        "target": {
          "type": "external_url",
          "url": "https://partner.metro.example/?utm_source=petrushka_green&utm_medium=mobile_app",
          "openIn": "external_browser"
        },
        "isAvailable": true,
        "sortOrder": 10,
        "analytics": {
          "clickEvent": "partner_store_click",
          "params": {
            "partnerId": "metro",
            "position": 1
          }
        }
      },
      {
        "id": "auchan",
        "name": "Ашан",
        "logo": {
          "url": "https://cdn.petrushka-green.example/partners/auchan/logo.png",
          "backgroundColor": "#FFFFFF",
          "alt": "Ашан"
        },
        "delivery": {
          "type": "scheduled",
          "title": "Ближайшая доставка",
          "dateText": "сегодня",
          "timeWindow": {
            "from": "18:00",
            "to": "20:00",
            "timezone": "Europe/Moscow"
          },
          "displayText": "Ближайшая доставка сегодня 18:00–20:00"
        },
        "target": {
          "type": "external_url",
          "url": "https://partner.auchan.example/?utm_source=petrushka_green&utm_medium=mobile_app",
          "openIn": "external_browser"
        },
        "isAvailable": true,
        "sortOrder": 20,
        "analytics": {
          "clickEvent": "partner_store_click",
          "params": {
            "partnerId": "auchan",
            "position": 2
          }
        }
      },
      {
        "id": "vkusvill",
        "name": "ВкусВилл",
        "logo": {
          "url": "https://cdn.petrushka-green.example/partners/vkusvill/logo.png",
          "backgroundColor": "#FFFFFF",
          "alt": "ВкусВилл"
        },
        "delivery": {
          "type": "express",
          "title": "Быстрая доставка",
          "duration": {
            "minMinutes": 20,
            "maxMinutes": 60
          },
          "displayText": "Быстрая доставка от 20 до 60 минут"
        },
        "target": {
          "type": "external_url",
          "url": "https://partner.vkusvill.example/?utm_source=petrushka_green&utm_medium=mobile_app",
          "openIn": "external_browser"
        },
        "isAvailable": true,
        "sortOrder": 30,
        "analytics": {
          "clickEvent": "partner_store_click",
          "params": {
            "partnerId": "vkusvill",
            "position": 3
          }
        }
      },
      {
        "id": "victoria",
        "name": "ВИКТОРИЯ",
        "logo": {
          "url": "https://cdn.petrushka-green.example/partners/victoria/logo.png",
          "backgroundColor": "#E0E0E0",
          "alt": "ВИКТОРИЯ"
        },
        "delivery": {
          "type": "scheduled",
          "title": "Ближайшая доставка",
          "dateText": "сегодня",
          "timeWindow": {
            "from": "17:00",
            "to": "19:00",
            "timezone": "Europe/Moscow"
          },
          "displayText": "Ближайшая доставка сегодня 17:00–19:00"
        },
        "target": {
          "type": "external_url",
          "url": "https://partner.victoria.example/?utm_source=petrushka_green&utm_medium=mobile_app",
          "openIn": "external_browser"
        },
        "isAvailable": true,
        "sortOrder": 40,
        "analytics": {
          "clickEvent": "partner_store_click",
          "params": {
            "partnerId": "victoria",
            "position": 4
          }
        }
      }
    ]
  },
  "meta": {
    "requestId": "7f3b6f6e-9d42-4d5a-91b8-4f7f97c9a8c1",
    "generatedAt": "2026-06-10T12:00:00+03:00"
  }
}
```

## 4. Обоснование структуры ответа

### Почему в ответе есть `screen.title`

Заголовок экрана лучше возвращать с backend, потому что он может зависеть от локализации, A/B-теста или версии приложения.

### Почему доставка вынесена в объект `delivery`

У партнеров могут быть разные типы доставки:

- доставка по слотам: `scheduled`;
- быстрая доставка в диапазоне минут: `express`;
- самовывоз: `pickup`, если появится позже.

В ответе есть текст `displayText` для отображения на UI и структурированные поля для аналитики, сортировки и дальнейшей логики.

### Почему переход вынесен в `target`

Клик по магазину сейчас ведет на внешний ресурс, но позже может вести:

- во внутренний раздел приложения;
- в WebView;
- в deep link партнера;
- на внешний сайт.

Поэтому объект `target` расширяемый.

### Почему есть `analytics`

Мобильное приложение отправляет событие клика по магазину. Поля `clickEvent` и `params` позволяют backend централизованно управлять параметрами аналитики.

## 5. Возможные ошибки API

### 400 Bad Request

Возникает, если координаты переданы в неверном формате.

```json
{
  "error": {
    "code": "INVALID_GEO_COORDINATES",
    "message": "Некорректные координаты пользователя"
  },
  "meta": {
    "requestId": "7f3b6f6e-9d42-4d5a-91b8-4f7f97c9a8c1"
  }
}
```

### 503 Service Unavailable

Возникает, если временно недоступен сервис партнеров или доставки.

```json
{
  "error": {
    "code": "PARTNER_STORES_TEMPORARILY_UNAVAILABLE",
    "message": "Список магазинов временно недоступен. Попробуйте позже"
  },
  "meta": {
    "requestId": "7f3b6f6e-9d42-4d5a-91b8-4f7f97c9a8c1"
  }
}
```

## 6. Дополнительные вопросы по API

1. Должен ли список магазинов зависеть от выбранного адреса доставки?
2. Должны ли недоступные магазины скрываться или отображаться с disabled-состоянием?
3. Нужно ли открывать внешний ресурс во внешнем браузере или внутри WebView?
4. Нужна ли авторизация для получения списка магазинов?
5. Нужно ли персонализировать сортировку магазинов?
6. Нужно ли логировать просмотр списка магазинов на backend?
7. Как обновлять логотипы партнеров: через CDN, CMS или захардкоженно в приложении?
8. Нужно ли передавать legal/disclaimer-текст при переходе на партнера?

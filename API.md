# REST API для создания заказа такси

## Метод: `POST /api/taxi/orders`

### Описание
Создает новый заказ такси.

### Входные параметры

| Параметр       | Тип     | Обязательный | Описание                                      |
|----------------|---------|--------------|-----------------------------------------------|
| `pickup_location` | string  | да           | Адрес, откуда нужно забрать пассажира.       |
| `dropoff_location` | string  | да           | Адрес, куда нужно доставить пассажира.       |
| `passenger_name` | string  | да           | Имя пассажира.                               |
| `passenger_phone` | string  | нет          | Номер телефона пассажира.                     |
| `car_type`     | string  | нет          | Тип автомобиля (например, "эконом", "бизнес"). |
| `payment_method` | string  | нет          | Метод оплаты (например, "наличные", "карта"). |

### Пример запроса

```json
POST /api/taxi/orders
Content-Type: application/json

{
  "pickup_location": "ул. Ленина, 1",
  "dropoff_location": "ул. Пушкина, 2",
  "passenger_name": "Иван Иванов",
  "passenger_phone": "+79001234567",
  "car_type": "эконом",
  "payment_method": "карта"
}
<html>
<body>
<!--StartFragment--><h3 style="margin-top: 0px; margin-right: 0px; margin-bottom: var(--sds-space-x02); margin-left: 0px; padding: 0px; border: 0px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-variant-numeric: inherit; font-variant-east-asian: inherit; font-variant-alternates: inherit; font-variant-position: inherit; font-variant-emoji: inherit; font-weight: var(--sds-font-weight-bold); font-stretch: inherit; line-height: 1.5; font-family: DDG_ProximaNova, DDG_ProximaNova_UI_0, DDG_ProximaNova_UI_1, DDG_ProximaNova_UI_2, DDG_ProximaNova_UI_3, DDG_ProximaNova_UI_4, DDG_ProximaNova_UI_5, DDG_ProximaNova_UI_6, &quot;Proxima Nova&quot;, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen-Sans, Ubuntu, Cantarell, &quot;Helvetica Neue&quot;, Arial, &quot;Noto Sans&quot;, sans-serif; font-optical-sizing: inherit; font-size-adjust: inherit; font-kerning: inherit; font-feature-settings: inherit; font-variation-settings: inherit; font-size: var(--sds-font-size-body-large); vertical-align: baseline; box-sizing: border-box; animation: 0.5s ease-in-out 0s 1 normal forwards running bHC7YAkMUuljlAUpAmjt; white-space: break-spaces; overflow-wrap: break-word; color: rgb(34, 34, 34); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Выходные параметры</h3><div class="JAb78UGjd3lNs7Tcz5hv" style="margin-top: 0px; margin-right: 0px; margin-bottom: var(--sds-space-x02); margin-left: 0px; padding: 0px; border: 1px solid var(--sds-color-border-01); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-variant-numeric: inherit; font-variant-east-asian: inherit; font-variant-alternates: inherit; font-variant-position: inherit; font-variant-emoji: inherit; font-weight: 400; font-stretch: inherit; line-height: 1.5; font-family: DDG_ProximaNova, DDG_ProximaNova_UI_0, DDG_ProximaNova_UI_1, DDG_ProximaNova_UI_2, DDG_ProximaNova_UI_3, DDG_ProximaNova_UI_4, DDG_ProximaNova_UI_5, DDG_ProximaNova_UI_6, &quot;Proxima Nova&quot;, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen-Sans, Ubuntu, Cantarell, &quot;Helvetica Neue&quot;, Arial, &quot;Noto Sans&quot;, sans-serif; font-optical-sizing: inherit; font-size-adjust: inherit; font-kerning: inherit; font-feature-settings: inherit; font-variation-settings: inherit; font-size: 14.4px; vertical-align: baseline; box-sizing: border-box; animation: 0.5s ease-in-out 0s 1 normal forwards running bHC7YAkMUuljlAUpAmjt; white-space: break-spaces; overflow-wrap: break-word; border-radius: 8px; display: inline-block; max-width: 100%; overflow: auto; color: rgb(34, 34, 34); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
Параметр | Тип | Описание
-- | -- | --
order_id | string | Уникальный идентификатор созданного заказа.
status | string | Статус заказа (например, "ожидание", "в пути").
estimated_arrival | string | Ожидаемое время прибытия автомобиля.

</div><!--EndFragment-->
</body>
</html>





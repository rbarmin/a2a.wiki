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

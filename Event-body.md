### Правила наименования эвентов
* Входящие сообщения:
    * [название топика]-topic-[версия API]
* Исходящие сообщения:
    * [название топика]-topic-[версия API]
* Group ID:
    * [название-микросервиса]-[название топика]-group-[версия API]
* Producer:
    * [название-микросервиса]-[название топика]-producer-[версия API]

### Эвенты
#### ORDER_CLIENT_LEAVE_FEEDBACK
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d435", // уникальный UUID
  "orderId": "5432fb26-7a1b-40ec-9596-abc718d436",
  "clientId": "5432fb26-7a1b-40ec-9596-abc718d437",
  "comment": "some comment",
  "rating": "VeryPoor" || "Poor" || "Average" || "Good" || "Excellent"
}
```
#### ORDER_STAFF_LEAVE_FEEDBACK
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d435", // уникальный UUID
  "orderId": "5432fb26-7a1b-40ec-9596-abc718d436",
  "staffId": "5432fb26-7a1b-40ec-9596-abc718d437",
  "comment": "some comment",
  "rating": "VeryPoor" || "Poor" || "Average" || "Good" || "Excellent"
}
```
#### VALIDATE_SERVICE_CREATION_REQUEST
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d435", // уникальный UUID
  "serviceTemplateId": "5432fb26-7a1b-40ec-9596-abc718d436", // уникальный UUID
  "validationStatus": "Accepted" || "Rejected",
}
```

#### CREATE_SERVICE_REQUEST
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d435", // уникальный UUID
  "clientId": "5432fb26-7a1b-40ec-9596-abc718d434", // уникальный UUID
  "name": "some service name",
  "details": "some service details" || null,
  "amount": "100.5",
  "currency":"Rub" || "Usd"
}
```

#### ORDER_START_PROCESSING_REQUEST
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434", // уникальный UUID
  "orderId": "42685b26-7a1b-40ec-9596-1dc71378d431",
  "staffId": "5432fb26-7a1b-40ec-9596-abc718d433"
}
```

#### ASSIGN_ORDER_STAFF
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434", // уникальный UUID
  "orderId": "42685b26-7a1b-40ec-9596-1dc71378d431",
  "staffId": "5432fb26-7a1b-40ec-9596-abc718d433",
  "arrivalEstimateMinutes": 15
}
```

#### ORDER_TAKE_FAILED
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434", // уникальный UUID
  "staffId": "5432fb26-7a1b-40ec-9596-abc718d433"
}
```

#### ORDER_FINISH_REQUEST
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434", // уникальный UUID
  "orderId": "42685b26-7a1b-40ec-9596-1dc71378d431",
  "clientId": "5432fb26-7a1b-40ec-9596-abc718d433",
  "staffId": "5432fb26-7a1b-40ec-9596-abc718d433"
}
```

#### BALANCE_CREATE_TRANSACTION
```json
{
  "requestId": "4fadc0f6-427b-4d74-a8de-f0fc80016cb1", // уникальный UUID
  "staffId": "4fadc0f6-427b-4d74-a8de-f0fc80016cb0",
  "amount": 255.43,
  "type": "Withdrawal",
  "metadata": { // может быть null
    "someField": "someValue"
  }
}
```

#### BALANCE_UPDATE_TRANSACTION
```json
{
  "requestId": "4fadc0f6-427b-4d74-a8de-f0fc80016cb1", // уникальный UUID
  "transactionId": "4fadc0f6-427b-4d74-a8de-f0fc80016cb0",
  "status": "Confirmed"
}
```

#### BALANCE_TRANSACTION_CREATED
```json
{
  "requestId": "4fadc0f6-427b-4d74-a8de-f0fc80016cb1", // уникальный UUID
  "staffId": "4fadc0f6-427b-4d74-a8de-f0fc80016cb0",
  "amount": 100,
  "type": "Withdrawal",
  "status": "Processing"
}
```

#### BALANCE_TRANSACTION_FAILED
```json
{
  "requestId": "4fadc0f6-427b-4d74-a8de-f0fc80016cb1", // уникальный UUID
  "staffId": "4fadc0f6-427b-4d74-a8de-f0fc80016cb0",
  "amount": 100,
  "type": "Withdrawal"
}
```

#### ORDER_CREATE_REQUEST
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434", // уникальный UUID
  "clientId": "5432fb26-7a1b-40ec-9596-abc718d433",
  "serviceIds": ["5432fb26-7a1b-40ec-9596-abc718d434", "5432fb26-7a1b-40ec-9596-abc718d435"],
  "address": "full address",
  "email": "example@example.com",
  "promocode": "116",
  "comment": "order`s comment",
  "leaveAtDoor": true
}
```

#### BILL_CREATE_REQUEST
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434", // Это paymentId сохраняемый в БД orders, его нужно помнить. Используется для BILL_REFUND_REQUEST.paymentId
  "paymentId": "5432fb26-7a1b-40ec-9596-abc718d411",
  "clientId": "5432fb26-7a1b-40ec-9596-abc718d433",
  "amount": 500,
  "clientEmail": "example@example.com", // Почта клиента
  "items": [
    {
      "description": "Вынос бытового мусора", // Название услуги
      "quantity": 1.000 // Кол-во плавающее число
      "amount": 250.00 // Стоимость плавающее число
    },
    {
      "description": "Вынос строительного мусора", // Название услуги
      "quantity": 1.000 // Кол-во плавающее число
      "amount": 500.00 // Стоимость плавающее число
    }
  ]
}
```

#### BILL_CREATION_FAILED
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434", // chained: точная копия UUID из BILL_CREATE_REQUEST.requestId
  "paymentId": "5432fb26-7a1b-40ec-9596-abc718d411"
}
```

#### BILL_CREATED
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434",  // chained: точная копия UUID из BILL_CREATE_REQUEST.requestId
  "clientId": "5432fb26-7a1b-40ec-9596-abc718d433",
  "receiptUrl": "https://example.com/receipts/a7c8eac1-1f53-4c91-b88c-f134f0d571d6"
}
```

#### PAYMENT_VALID
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434", // chained: точная копия UUID из BILL_CREATE_REQUEST.requestId
  "paymentId": "5432fb26-7a1b-40ec-9596-abc718d411"
}
```

#### PAYMENT_INVALID
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434", // chained: точная копия UUID из BILL_CREATE_REQUEST.requestId
   "paymentId": "5432fb26-7a1b-40ec-9596-abc718d411"
}
```

#### ORDER_CANCELLATION_REQUEST
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434",
  "staffId": "5432fb26-7a1b-40ec-9596-abc718d444",
  "orderId": "5432fb26-7a1b-40ec-9596-abc718d433",
  "isSupport": true
}
```

#### BILL_REFUND_REQUEST
```json
{
  "requestId": "4fadc0f6-427b-4d74-a8de-f0fc80016cb1", // уникальный UUID
  "paymentId": "4fadc0f6-427b-4d74-a8de-f0fc80016cb0"
}
```

#### ORDER_STATUS_UPDATED
```json
{
  "requestId": "4fadc0f6-427b-4d74-a8de-f0fc80016cb1", // уникальный UUID
  "orderId": "5432fb26-7a1b-40ec-9596-abc718d435",
  "clientId": "5432fb26-7a1b-40ec-9596-abc718d434",
  "staffId": "4fadc0f6-427b-4d74-a8de-f0fc80016cb0",
  "status": "Cancelled"
}
```

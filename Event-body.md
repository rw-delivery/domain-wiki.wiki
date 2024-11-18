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

#### ASSIGN_ORDER_STAFF
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434", // уникальный UUID
  "orderId": "42685b26-7a1b-40ec-9596-1dc71378d431",
  "staffId": "5432fb26-7a1b-40ec-9596-abc718d433"
}
```

#### ORDER_TAKEN
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434", // уникальный UUID
  "orderId": "5432fb26-7a1b-40ec-9596-abc718d411",
  "staffId": "5432fb26-7a1b-40ec-9596-abc718d433",
  "clientId": "5432fb26-7a1b-40ec-9596-abc718d455"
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

#### ORDER_FINISHED
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434", // уникальный UUID
  "orderId": "42685b26-7a1b-40ec-9596-1dc71378d431",
  "clientId": "5432fb26-7a1b-40ec-9596-abc718d433",
  "staffId": "5432fb26-7a1b-40ec-9596-abc718d433",
  "amount": 100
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
  "address": "full address"
}
```

#### BILL_CREATE_REQUEST
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434",
  "clientId": "5432fb26-7a1b-40ec-9596-abc718d433",
  "amount": 100
}
```

#### BILL_CREATION_FAILED
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434" // chained: точная копия UUID из BILL_CREATE_REQUEST.requestId
  "clientId": "5432fb26-7a1b-40ec-9596-abc718d433"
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
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434" // chained: точная копия UUID из BILL_CREATE_REQUEST.requestId
  "clientId": "5432fb26-7a1b-40ec-9596-abc718d433"
}
```

#### PAYMENT_INVALID
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434" // chained: точная копия UUID из BILL_CREATE_REQUEST.requestId
  "clientId": "5432fb26-7a1b-40ec-9596-abc718d433"
}
```

#### ORDER_STAFF_REQUEST
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434",
  "orderId": "5432fb26-7a1b-40ec-9596-abc718d433"
}
```

#### ORDER_CREATION_FAILED
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434",
  "orderId": "5432fb26-7a1b-40ec-9596-abc718d433",
  "clientId": "5432fb26-7a1b-40ec-9596-abc718d433"
}
```

#### ORDER_CREATION_SUCCESS
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434",
  "orderId": "5432fb26-7a1b-40ec-9596-abc718d433",
  "clientId": "5432fb26-7a1b-40ec-9596-abc718d433"
}
```

#### ORDER_CANCELLATION_REQUEST
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434",
  "staffId": "5432fb26-7a1b-40ec-9596-abc718d444",
  "orderId": "5432fb26-7a1b-40ec-9596-abc718d433",
  "role": "Client"
}
```

#### ORDER_CANCELLED
```json
{
  "requestId": "5432fb26-7a1b-40ec-9596-abc718d434",
  "orderId": "5432fb26-7a1b-40ec-9596-abc718d436",
  "clientId": "5432fb26-7a1b-40ec-9596-abc718d433",
  "staffId": "5432fb20-7a1b-40ec-9596-abc718d439",
  "paymentId": "5432fb22-7a1b-40ec-9596-abc718d431"
}
```

#### BILL_REFUND_REQUEST
```json
{
  "requestId": "4fadc0f6-427b-4d74-a8de-f0fc80016cb1", // уникальный UUID
  "paymentId": "4fadc0f6-427b-4d74-a8de-f0fc80016cb0"
}
```

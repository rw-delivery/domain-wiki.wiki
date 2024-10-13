## Balance Microservice

The `Balance Microservice` is responsible for managing balance-related information for users.

### Entities

#### Balance

The `Balance` entity represents a user's balance in the system.

**Fields**

- **id** (UUID, Primary Key): Unique identifier for the balance entry.
- **userId** (String, Required): Unique user ID.
- **amount** (Decimal, Required): The current balance amount.
- **currency** (String, Required): The currency of the balance (e.g., USD, EUR).
- **transactions** (List\<Transaction\>): A list of transactions associated with this balance.
- **createdAt** (Date, Required): Created at.
- **updatedAt** (Date, Required): Updated at.

**Example**

```json
{
  "id": "3126eac1-1f53-4c91-a88c-f134f0d571d5",
  "userId": "1",
  "amount": 1000.00,
  "currency": "USD",
  "transactions": [
    {
      "id": "526f3c89-8f53-4c91-a77c-f134f0d571d5",
      "balanceId": "3126eac1-1f53-4c91-a88c-f134f0d571d5",
      "currency": "USD",
      "type": "Transfer",
      "amount": 100.00,
      "createdAt": "2023-06-22T08:45:00Z",
      "updatedAt": "2023-06-21T12:34:56Z"
    }
  ],
  "createdAt": "2023-06-21T12:34:56Z",
  "updatedAt": "2023-06-21T12:34:56Z"
}
```

#### Transaction

The `Transaction` entity represents a financial transaction associated with a user's balance.

**Fields**

- **id** (UUID, Primary Key): Unique identifier for the transaction.
- **balanceId** (UUID, Foreign Key, Required): The ID of the balance associated with the transaction.
- **currency** (String, Required): The currency of the transaction (e.g., USD, EUR).
- **type** (TranscationType, Required): The type of the transaction.
- **amount** (Decimal, Required): The amount of the transaction.
- **createdAt** (Date, Required): Created at.
- **updatedAt** (Date, Required): Updated at.

**Example**

```json
{
  "id": "526f3c89-8f53-4c91-a77c-f134f0d571d5",
  "balanceId": "3126eac1-1f53-4c91-a88c-f134f0d571d5",
  "currency": "USD",
  "type": "Transfer",
  "amount": 100.00,
  "createdAt": "2023-06-22T08:45:00Z",
  "updatedAt": "2023-06-21T12:34:56Z"
}
```

## Payment Microservice

The `Payment Microservice` is responsible for handling payment transactions and integrating with third-party payment services.

### Entities

#### Receipt

The `Receipt` entity represents a receipt for a payment transaction in the system.

**Fields**

- **id** (UUID, Primary Key): Unique identifier for the receipt.
- **userId** (String, Required): Unique user ID associated with the receipt.
- **amount** (Decimal, Required): The amount of the payment.
- **currency** (String, Required): The currency of the payment (e.g., USD, EUR).
- **status** (ReceiptType, Required): The status of the payment (e.g., Completed).
- **receiptUrl** (String, Required): URL to access the receipt.
- **createdAt** (Date, Required): Created at.
- **updatedAt** (Date, Required): Updated at.

**Example**

```json
{
  "id": "a7c8eac1-1f53-4c91-b88c-f134f0d571d6",
  "userId": "1",
  "amount": 150.00,
  "currency": "USD",
  "status": "Completed",
  "receiptUrl": "https://example.com/receipts/a7c8eac1-1f53-4c91-b88c-f134f0d571d6",
  "createdAt": "2023-06-21T12:34:56Z",
  "updatedAt": "2023-06-21T12:34:56Z"
}
```

## Orders Microservice

The `Orders Microservice` is responsible for managing orders for different types of service.

### Entities

#### Order

The `Order` entity is representing all domain information about order.

**Fields**

- **id** (Uuid, Primary Key): Unique identifier for the order.
- **clientId** (Uuid, Required): Unique identifier of the client.
- **staffId** (Uuid, Required): Unique identifier of the staff.
- **type** (OrderType, Required): Service type requested by user.
- **status** (OrderStatus, Required): Current order status.
- **createdAt** (DateTime, Required): The date and time the order was created.
- **updatedAt** (DateTime, Required): The date and time the order was last somehow updated.
- **closedAt** (DateTime, Required): The date and time order status switched to "Finished" or "Cancelled".

**Example**

```json
{
  "id": "42685b26-7a1b-40ec-9596-1dc71378d431",
  "clientId": "5432fb26-7a1b-40ec-9596-1dc71378d432",
  "staffId": "5432fb26-7a1b-40ec-9596-abc718d433",
  "type": "Trash",
  "status": "Finished",
  "createdAt": "2023-06-21T12:34:56Z",
  "updated_at": "2023-07-21T12:34:56Z",
  "closed_at": "2023-08-21T12:34:56Z"
}
```

#### Price

**Fields**

- **id** (Uuid, Primary Key): Unique identifier for the order.
- **type** (OrderType, Required): Service type.
- **amount** (Decimal, Required): Service price.
- **currency** (Currency, Required): Price currency.
- **createdAt** (DateTime, Required): Created at.
- **updatedAt** (DateTime, Required): Updated at.

**Example**

```json
{
  "id": "42685b26-7a1b-40ec-9596-1dc71378d431",
  "type": "Trash",
  "amount": 1000.00,
  "currency": "RUB",
  "createdAt": "2023-06-21T12:34:56Z",
  "updated_at": "2023-07-21T12:34:56Z"
}
```

## User Microservice

The `User Microservice` is responsible for personal clients' and staff's information.

### Entities

#### Client

The `Client` entity is representing all personal information about client.

**Fields**

- **id** (Uuid, Primary Key): Unique identifier for the client.
- **username** (String, Required): Whatever client wants to be called.
- **email** (String, Unique, Required): Client's e-mail.
- **phoneNumber** (String, Unique): Client's phone number.
- **createdAt** (DateTime, Required): The date and time the client record was created.
- **updatedAt** (DateTime, Required): The date and time the client record was last somehow updated.

**Example**

```json
{
  "id": "42685b26-7a1b-40ec-9596-1dc71378d431",
  "username": "Артём",
  "email": "example@example.com",
  "phoneNumber": null,
  "createdAt": "2023-06-21T12:34:56Z",
  "updatedAt": "2023-07-21T12:34:56Z"
}
```

#### Staff

The `Staff` entity is representing all personal information about Staff.

- **id** (Uuid, Primary Key): Unique identifier for the staff.
- **name** (String, Required): Staff real name.
- **surname** (String, Required): Staff real surname.
- **lastName** (String): Staff real last name.
- **email** (String, Unique, Required): Staff's e-mail.
- **phoneNumber** (String, Unique, Required): Staff's phone number.
- **city** (String, Required): Staff's location.
- **status** (ConfirmationStatus, Required); Staff confirmation status.
- **passportFileName** (string, Unique): Unique passport image file path.
- **blankAgreementFileName** (string, Unique): Unique personal blank agreement file path.
- **signedAgreementFileName** (string, Unique): Unique personal signed agreement file path.
- **rejectedAt** (DateTime): The date and time the staff account was rejected.
- **confirmedAt** (DateTime): The date and time the staff account was confirmed.
- **createdAt** (DateTime, Required): The date and time the staff record was created.
- **updatedAt** (DateTime, Required): The date and time the staff record was last somehow updated.

**Example**

```json
{
  "id": "42685b26-7a1b-40ec-9596-1dc71378d431",
  "fullName": "Селезнев Артём Артемьевич",
  "email": "example@example.com",
  "phoneNumber": "+7234567890",
  "city": "Kazan",
  "status": Confirmed,
  "passportFileName": "ccecd7ba-5d38-4bd4-aba9-9fbc4ca8246d.pdf",
  "blankAgreementFileName": "db7e723a-64ea-48bf-87af-b47afd234cfe.pdf",
  "signedAgreementFileName": "db7e723a-64ea-48bf-87af-b47afd234cfe.pdf",
  "rejectedAt": null,
  "confirmedAt": "2023-06-21T12:34:56Z",
  "createdAt": "2023-06-21T12:34:56Z",
  "updatedAt": "2023-07-21T12:34:56Z"
}
```

#### Address

The `Address` entity is representing clients' addresses.

**Fields**

- **id** (Uuid, Primary Key): Unique identifier for the address.
- **clientId** (Uuid, Required): Binded client entity.
- **postalIndex** (String, Required).
- **region** (String, Required): Federal region.
- **city** (String, Required).
- **district** (String).
- **street** (String, Required).
- **houseId** (String, Required): House identifier.
- **entranceId** (String): Entrance identifier.
- **floorId** (String): Floor identifier.
- **flatId** (String): Flat identifier.
- **result** (String, Required): String-composed full address.

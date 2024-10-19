## Notifications Microservice

### The `Notifications Microservice` is responsible for sending server responses to client.

#### WS `/notifications` sends server responses to target users via opened connection.

**Permitted Roles**
- **client**
- **staff**

**Notification**
```json
{
  "type": 1,
  "target": "ReceiveNotification",
  "arguments": [
    {
      "message": "Заказ успешно выполнен",
      "status": 0,
      "eventBody": {
        "status": null,
        "requestId": "53c8bc43-1a43-4842-b617-72b30c0cf531",
        "orderId": "7fc8bcf7-9f43-4842-b617-72b30c0cf531",
        "clientId": "cfaed6dc-298f-416f-92db-744178ec43da",
        "staffId": "4bd064b4-096d-4d54-b909-c3d1fd0d5c7b",
        "amount": 0
      },
      "timestamp": "2024-10-19T12:49:06.39525Z"
    }
  ]
}
```

**Response body description**
- **message** - humanized message of notification.
- **status** - (enum NotificationStatus) status of notification (Success, Warning, Error).
- **eventBody** - metadata from event.
- **timestamp** - UTC-formatted of the event occurance.

## Users Microservice

### The `Users Microservice` is responsible for managing users business data.

#### POST `users/create-client` creates domain client entity.

**Permitted Roles**
- **client**

**Server Validation Rules**
- **username** - Not empty, lat symbols, kyrillic symbols, no spaces, no spec. symbols
- **email** - Required, valid email format.
- **phoneNumber** - Russian phone number format (+7XXXXXXXXXX or 8XXXXXXXXXX).
- **addresses** - Required, may be empty, must start with a capital letter, no special symbols except hyphen.
- **creationTimestamp** - Long, required.

**Body**

```json
{
  "username": "example0",
  "email": "example@example.com",
  "phoneNumber": "+79999999999",
  "addresses": [
    "г Москва, ул Ленина, д 1, кв 32"
  ],
  "creationTimestamp": 1234567891234
}
```
**Response**

```json
{
  "success": true
}
```


#### POST `users/update-client` updates domain client entity.

**Permitted Roles**
- **client**

**Server Validation Rules**
- **phoneNumber** - Nullable, Russian phone number format (+7XXXXXXXXXX or 8XXXXXXXXXX).
- **address** - Nullable, must start with a capital letter, no special symbols except hyphen.

**Body**

```json
{
  "phoneNumber": "+79999999999",
  "address": "г Москва, ул Ленина, д 1, кв 32",
}
```
**Response**

```json
{
  "success": true
}
```

#### POST `users/create-staff` creates domain staff entity.

**Permitted Roles**
- **staff**

**Server Validation Rules**

- **name** - Not empty, must start with a capital letter, no special symbols except hyphen.
- **surname** - Not empty, must start with a capital letter, no special symbols except hyphen.
- **lastName** - May be empty, must start with a capital letter, no special symbols except hyphen.
- **email** - Not empty, email form validation.
- **phoneNumber** - Not empty, russian (+7 or 8) form validation.
- **city** - Not empty, must start with a capital letter, no special symbols except hyphen.
- **creationTimestamp** - Long, not empty.

**Body**

```json
{
  "name": "John",
  "surname": "Doe",
  "lastName": "Smith",
  "email": "john.doe@example.com",
  "phoneNumber": "+79999999999",
  "city": "Moscow",
  "creationTimestamp": 0
}
```

**Response**

```json
{
  "success": true
}
```

#### POST `users/update-staff` updates domain staff entity.

**Permitted Roles**
- **staff**

**Server Validation Rules**

- **name** - Nullable, Must start with a capital letter, no special symbols except hyphen.
- **surname** - Nullable, must start with a capital letter, no special symbols except hyphen.
- **lastName** - Nullable, must start with a capital letter, no special symbols except hyphen.
- **phoneNumber** - Nullable, Russian (+7 or 8) form validation.
- **city** - Nullable, must start with a capital letter, no special symbols except hyphen.

**Body**

```json
{
  "name": "John",
  "surname": null,
  "lastName": "Smith",
  "phoneNumber": "+79999999999",
  "city": null,
}
```

**Response**

```json
{
  "success": true
}
```

#### POST `users/update-client-addresses` updates the client's address list.

**Permitted Roles**
- **client**

**Server Validation Rules**

- **addresses** - Not empty, must contain at least one address.

**Body**

```json
{
  "addresses": [
    "г Казань, ул Профессора Камая, д 10 к 1, кв 87"
  ]
}
```

**Response**

```json
{
  "success": true
}
```

#### POST `users/update-staff-confirmation-status` updates staff confirmation status.

**Permitted Roles**
- **manager**

**Body**

```json
{
  "staffId": "b33f5df0-1234-4d5f-9876-abcdef123456",
  "confirmationStatus": 1
}
```

**Response**

```json
{
  "success": true
}
```

#### POST `users/upload-staff-agreement` uploads the staff agreement.

**Permitted Roles**
- **staff**

**Server Validation Rules**
- **agreement** - Required file upload. Acceptable formats: .pdf, .jpg, .jpeg, .png. File size must not exceed 15 MB.

**Body**

```json
{
  "agreement": "file"
}
```

**Response**

```json
{
  "success": true
}
```

#### POST `users/upload-staff-passport` uploads the staff agreement.

**Permitted Roles**
- **staff**

**Server Validation Rules**

- **passport** - Required file upload. Acceptable formats: .pdf, .jpg, .jpeg, .png. File size must not exceed 15 MB.

**Body**

```json
{
  "passport": "file"
}
```
**Response**

```json
{
  "success": true
}
```

#### GET `users/client-me` retrieves the information about the client.

**Permitted Roles**
- **client**

**Response**

```json
{
  "username": "example0",
  "email": "example@example.com",
  "phoneNumber": "+79999999999",
  "addresses": [
    "г Москва, ул Ленина, д 1, кв 32"
  ]
}
```

#### GET `users/staff-me` retrieves the information about the staff member.

**Permitted Roles**
- **staff**

**Response**

```json
{
  "staffId": "d33f5df0-1234-4d5f-9876-abcdef123456",
  "name": "John",
  "surname": "Doe",
  "lastName": "Smith",
  "email": "john.doe@example.com",
  "phoneNumber": "+79999999999",
  "city": "Moscow",
  "confirmationStatus": 1,
  "passportUri": "http://example.com/passport.pdf",
  "unsignedAgreementUri": "http://example.com/unsigned-agreement.pdf",
  "signedAgreementUri": "http://example.com/signed-agreement.pdf"
}
```

#### GET `users/get-all-clients` retrieves client profiles based on filters.

**Permitted Roles**
- **manager**

**Query Parameters**

- **pageSize** - Number of clients to retrieve per page.
- **pageNumber** - Current page number.

```json
{
  "clients": [
    {
      "id": "e44f5df0-1234-4d5f-9876-abcdef123456",
      "username": "example0",
      "email": "example@example.com",
      "phoneNumber": "+79999999999",
      "addresses": [
        {
          "region": "Москва",
          "postalIndex": "123456",
          "city": "Москва",
          "district": "Центральный",
          "street": "ул Ленина",
          "houseId": "1",
          "entranceId": "1",
          "floorId": "1",
          "flatId": "32",
          "result": "г Москва, ул Ленина, д 1, кв 32"
        }
      ],
      "createdAt": "2024-01-01T00:00:00Z",
      "updatedAt": "2024-01-01T00:00:00Z"
    }
  ]
}
```

#### GET `users/get-all-staff` retrieves staff profiles based on filters.

**Permitted Roles**
- **manager**

**Query Parameters**
- **pageSize** - Number of clients to retrieve per page.
- **pageNumber** - Current page number.
- **confirmationStatus** - (Optional) The confirmation status of the staff.
```json
{
  "staff": [
    {
      "id": "e44f5df0-1234-4d5f-9876-abcdef123456",
      "name": "John",
      "surname": "Doe",
      "lastName": "Smith",
      "email": "john.doe@example.com",
      "phoneNumber": "+79999999999",
      "city": "Москва",
      "confirmationStatus": "Confirmed",
      "rejectedAt": null,
      "confirmedAt": "2024-01-01T00:00:00Z",
      "createdAt": "2024-01-01T00:00:00Z",
      "updatedAt": "2024-01-01T00:00:00Z"
    }
  ]
}
```

#### GET `users/get-client-by-id/{clientId}` retrieves a client profile by its identifier.

**Permitted Roles**
- **manager**

**Path Parameters**
- **clientId** - The unique identifier of the client (GUID).

```json
{
  "id": "e44f5df0-1234-4d5f-9876-abcdef123456",
  "username": "exampleUser",
  "email": "example@example.com",
  "phoneNumber": "+79999999999",
  "addresses": [
    {
      "region": "Москва",
      "postalIndex": "101000",
      "city": "Москва",
      "district": "Центральный",
      "street": "ул Ленина",
      "houseId": "1",
      "entranceId": "1",
      "floorId": "3",
      "flatId": "32",
      "result": "Valid"
    }
  ],
  "createdAt": "2024-01-01T00:00:00Z",
  "updatedAt": "2024-01-02T00:00:00Z"
}
```

#### GET `users/get-staff-by-id/{staffId}` retrieves a staff profile by its identifier.

**Permitted Roles**
- **manager**

**Path Parameters**
- **staffId** - The unique identifier of the staff (GUID).

```json
{
  "id": "b3c45df0-6789-4d5f-1234-abcdef654321",
  "name": "John",
  "surname": "Doe",
  "lastName": "Smith",
  "email": "john.doe@example.com",
  "phoneNumber": "+79998887766",
  "city": "Москва",
  "confirmationStatus": "Confirmed",
  "passportUri": "https://minio.example.com/documents/passport.pdf",
  "unsignedAgreementUri": "https://minio.example.com/documents/unsigned-agreement.pdf",
  "signedAgreementUri": "https://minio.example.com/documents/signed-agreement.pdf",
  "rejectedAt": null,
  "confirmedAt": "2024-01-15T00:00:00Z",
  "createdAt": "2024-01-01T00:00:00Z",
  "updatedAt": "2024-01-02T00:00:00Z"
}
```
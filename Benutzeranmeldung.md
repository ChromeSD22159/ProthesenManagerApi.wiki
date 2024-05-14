# Benutzeranmeldung

Dieser Abschnitt dokumentiert die Endpunkte für die Benutzeranmeldung.

## Benutzeranmeldung

### `POST /api/login`

Authentifiziert einen Benutzer und gibt ein JWT-Token zurück.

#### Anfrage

```json
{
  "email": "example@example.com",
  "password": "password"
}
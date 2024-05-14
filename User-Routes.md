# Benutzerprofil-Routen

Dieser Abschnitt dokumentiert die Endpunkte für Benutzerprofil-Operationen.

## Benutzerregistrierung

### `POST /api/register`

Erstellt einen neuen Benutzer.

#### Anfrage

```json
{
  "email": "example@example.com",
  "password": "password"
}

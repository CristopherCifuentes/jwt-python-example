# JWT Flask Example

Autenticación JWT básica con Flask y PyJWT.

## Rutas

- `/login` → Genera un token (requiere usuario y contraseña).
- `/protegido` → Ruta protegida, requiere token en header Authorization.

## Cómo correrlo

```bash
pip install flask pyjwt
python app.py
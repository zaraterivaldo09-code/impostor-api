# impostor-api

API para el juego de Impostor usando Supabase.

## Configuración

### Variables de Entorno

Para configurar el proyecto, necesitas definir las siguientes variables de entorno en el archivo `.env`:

1. **SUPABASE_URL**: URL de tu proyecto Supabase
2. **SUPABASE_ANON_KEY**: Clave anónima de Supabase
3. **COPILOT_PRO_VERIFICATION_CODE**: Código de verificación de Copilot Pro7

#### ¿Dónde pongo mi código de verificación de Copilot Pro7?

Agrega tu código de verificación en el archivo `.env` de la siguiente manera:

```env
COPILOT_PRO_VERIFICATION_CODE=tu_codigo_aqui
```

### Instalación

1. Clona el repositorio
2. Copia `.env.example` a `.env`
3. Completa las variables de entorno en `.env` con tus valores
4. Instala las dependencias:
   ```bash
   npm install
   ```

## Endpoints

- `GET/POST /api/categorias` - Gestión de categorías
- `GET/POST /api/opciones` - Gestión de opciones
- `POST /api/asignar` - Asignar roles de juego
- `POST /api/seed` - Inicializar base de datos
- `GET /api/sync` - Sincronizar datos externos

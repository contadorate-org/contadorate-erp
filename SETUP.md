# Configuración — Contador'ate ERP (Enterprise Resource Planning)

Guía para dejar la app funcionando con Firebase en el plan gratuito (Spark), igual que la herramienta de Costeo de Importaciones. La app funciona en **modo demostración** (datos solo en el navegador, sin contraseñas) mientras no se pegue la configuración de Firebase en `index.html`.

## Cómo se organiza el acceso

- **Superusuario (rol `admin`)**: personal de la firma. Crea las empresas clientes, crea los usuarios con su contraseña temporal, activa o desactiva accesos y puede abrir los datos de cualquier empresa desde el selector de la barra lateral.
- **Cliente (rol `cliente`)**: usuario de una empresa. Solo ve y edita los datos de su empresa; no ve el menú «Empresas y usuarios».
- **Datos separados por empresa**: cada empresa guarda su información bajo `empresas/{empresaId}/...` y las reglas de seguridad impiden que otra empresa la lea.

## 1. Crear el proyecto en Firebase

1. Entra a https://console.firebase.google.com → **Agregar proyecto** (por ejemplo `facturacion-inventario-at`). Puedes desactivar Google Analytics.
2. **Compilación → Authentication → Comenzar → Método de acceso:** habilita **Correo electrónico/contraseña**. No actives el registro público.
3. **Compilación → Firestore Database → Crear base de datos** en **modo producción**.
4. En Firestore, pestaña **Reglas**: borra lo que hay, pega todo el contenido de `firestore.rules` y pulsa **Publicar**.

## 2. Conectar la app

1. **Configuración del proyecto → General → Tus apps → ícono `</>`** → registra la app web (sin Firebase Hosting).
2. Copia el bloque `firebaseConfig` y pégalo en `index.html`, reemplazando el objeto `firebaseConfig` que dice `TU_API_KEY`, `TU_PROYECTO`, etc.

## 3. Crear el primer superusuario (una sola vez, a mano)

1. **Authentication → Users → Agregar usuario**: correo y contraseña. Copia el **UID**.
2. **Firestore → Datos → colección `usuarios`** → documento con **ID = ese UID** y estos campos:
   - `role`: `admin` (string)
   - `nombre`: tu nombre (string)
   - `email`: tu correo (string)
   - `clienteId`: `null`
   - `activo`: `true` (boolean)

## 4. Uso diario del superusuario

1. Entra a la app → **Empresas y usuarios**.
2. **+ Nueva empresa**: razón social y NIT.
3. **+ Nuevo usuario**: nombre, correo, **contraseña temporal** (mínimo 6 caracteres), rol «Cliente» y la empresa. Entrega la contraseña al usuario.
4. Para una contraseña olvidada, usa **Restablecer clave**: se envía un correo al usuario. (Cambiar la contraseña directamente por el superusuario requeriría Cloud Functions, que exigen el plan de pago; por eso se usa el correo.)
5. Para dar de baja un acceso o una empresa, desmarca **activo**. Los perfiles y las empresas no se borran, para conservar la información.

## 5. Publicar la app

- **GitHub Pages**: repositorio nuevo, sube `index.html` (y `firestore.rules`, `SETUP.md`), **Settings → Pages → main / root**.
- Agrega el dominio `contadorate-org.github.io` en **Authentication → Settings → Authorized domains**; sin esto el login falla.
- En el portal no hay que tocar código: entra a `admin.html` del portal → **Aplicaciones → Nueva** y crea la tarjeta:
  - Nombre: `Contador'ate ERP`
  - Categoría: `Facturación`
  - Descripción: `Facturas, inventario con costo promedio, gastos e informes de ventas y utilidades por empresa.`
  - URL: la dirección publicada de GitHub Pages (déjala vacía para mostrar «En preparación»)
  - Ícono: `invoice`

## Notas

- Límite del plan gratuito: más que suficiente para este uso. No se usan Cloud Functions.
- Las facturas son documentos internos. La factura electrónica con validez ante la DIAN requiere un proveedor tecnológico habilitado.

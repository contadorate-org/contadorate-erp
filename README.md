# Contador'ate ERP — Enterprise Resource Planning

Aplicación web de un solo archivo (`index.html`) para facturar, controlar inventario (costo promedio calculado con movimientos), registrar gastos de operación y sacar informes de ventas y utilidades. Cada empresa cliente tiene sus datos separados y entra con el usuario y la contraseña que le asigna el superusuario de la firma.

- `index.html` — la aplicación (Firebase Auth + Firestore). Sin configuración corre en modo demostración, con datos solo en el navegador.
- `firestore.rules` — reglas de seguridad que aíslan los datos de cada empresa.
- `SETUP.md` — guía paso a paso: proyecto de Firebase, reglas, primer superusuario y publicación en GitHub Pages.
- `logo-contadorate.png` — símbolo de la firma.

Las facturas son documentos internos; la factura electrónica con validez ante la DIAN requiere un proveedor tecnológico habilitado.

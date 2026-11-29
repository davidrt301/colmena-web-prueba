# 🧪 Pruebas de la web · Colmena Coworking

Recorrido paso a paso, con imágenes, de lo que pasa al usar la aplicación en el navegador.

## Antes de empezar

La web necesita que la API de Colmena esté encendida en tu computador.

1. **Enciende la API** (carpeta `colmena-api-prueba`):
2. **Enciende la web** (esta carpeta): `npm install` y luego `npm start`.
3. Abre `https://colmena-web-prueba-1.onrender.com` en el navegador.

**Usuarios de prueba** (clave de todos: `colmena123`)

| Usuario | Correo | Qué puede hacer |
| ------- | ------ | --------------- |
| Administración | `admin@colmena.co` | Todo: panel, agenda, espacios y miembros |
| Miembro | `laura@correo.com` | Ver espacios y manejar sus reservas |

---

## Paso 1 · Pantalla de inicio de sesión

Al abrir la web sin sesión, te lleva a **Inicia sesión**. Desde aquí también puedes crear una cuenta nueva.

![Pantalla de inicio de sesión](docs/img/web-01-login.png)

---

## Paso 2 · Si te equivocas de clave

Escribe un correo válido con una clave incorrecta y pulsa **Ingresar**.

**Qué pasa:** aparece un aviso rojo con el motivo y no entras.

![Aviso de credenciales incorrectas](docs/img/web-02-login-error.png)

---

## Paso 3 · Crear una cuenta

Entra a **Crea tu cuenta** y pulsa **Crear cuenta** sin llenar nada, o con la contraseña de menos de 8 caracteres o repetida diferente.

**Qué pasa:** la web te avisa lo que falta antes de enviar nada.

![Avisos al crear cuenta](docs/img/web-03-registro-errores.png)

---

## Paso 4 · Entrar como miembro

Inicia sesión con `laura@correo.com`.

**Qué pasa:** llegas a **Espacios**. El menú lateral solo muestra lo que ese tipo de cuenta puede usar (Espacios y Mis reservas). Si abres **Tu acceso**, ves la lista de permisos de tu cuenta.

![Espacios vistos como miembro](docs/img/web-04-espacios-miembro.png)

---

## Paso 5 · Filtrar espacios

Pulsa los filtros **Salas**, **Oficinas**, **Cabinas** o **Auditorio**.

**Qué pasa:** la lista se reduce al tipo que elegiste. Cada tarjeta muestra capacidad y precio por hora.

![Espacios filtrados por tipo](docs/img/web-05-filtro.png)

---

## Paso 6 · Reservar un espacio

Pulsa **Reservar** en un espacio, elige una fecha y las horas de inicio y fin.

**Qué pasa:** al elegir la fecha, la página muestra qué horarios están **ocupados** ese día. Al elegir las horas, aparece el **resumen con el valor** antes de confirmar.

![Formulario de reserva con resumen del valor](docs/img/web-06-reservar.png)

---

## Paso 7 · Cuando la hora no es válida

Elige una hora de fin igual o anterior a la de inicio.

**Qué pasa:** la web avisa que la hora de fin debe ser posterior y no envía la reserva.

![Aviso de hora inválida](docs/img/web-07-reserva-error.png)

---

## Paso 8 · Ver y cancelar mis reservas

Confirma una reserva válida y abre **Mis reservas**.

**Qué pasa:** aparece como **Confirmada**. Si pulsas **Cancelar**, la web te pregunta *¿Cancelar esta reserva?* para evitar errores. Al confirmar con **Sí, cancelar**, queda como **Cancelada**.

![Mis reservas con confirmación de cancelación](docs/img/web-08-mis-reservas.png)

---

## Paso 9 · Lo que un miembro NO puede ver

Estando como miembro, escribe en el navegador la dirección `https://colmena-web-prueba-1.onrender.com/panel`.

**Qué pasa:** aparece la pantalla **403**: *Esta sección no está disponible para tu cuenta*.

![Pantalla de sin acceso](docs/img/web-09-sin-acceso.png)

---

## Paso 10 · Entrar como administración

Cierra sesión e ingresa con `admin@colmena.co`.

**Qué pasa:** el menú ahora incluye **Panel**, **Agenda** y **Miembros**. El **Panel** muestra las reservas de hoy, los ingresos del mes y qué espacios se usan más.

![Panel de administración](docs/img/web-10-panel.png)

---

## Paso 11 · Agenda y miembros

- **Agenda:** elige un día y ves quién viene y a qué espacio.
- **Miembros:** ves las cuentas y puedes **Desactivar** o **Activar** a cada persona. En tu propia cuenta solo dice *Tu cuenta*, para que no te desactives por error.

![Agenda del día](docs/img/web-11-agenda.png)
![Lista de miembros](docs/img/web-12-miembros.png)

---

## Paso 12 · Crear y editar espacios

En **Espacios**, la administración ve el botón **Nuevo espacio**, y **Editar** en cada tarjeta. El formulario pide nombre, tipo, capacidad y precio por hora.

![Formulario de nuevo espacio](docs/img/web-13-nuevo-espacio.png)

---

## Paso 13 · Si la API está apagada

Apaga la API e intenta iniciar sesión o abrir una página.

**Qué pasa:** la web muestra un mensaje claro diciendo que no pudo conectarse con el servidor, en vez de quedarse en blanco.

![Aviso de servidor sin conexión](docs/img/web-14-sin-servidor.png)

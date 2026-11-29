# 🐝 Colmena Coworking · Web

Aplicación web para reservar espacios de trabajo en un coworking. Cada persona entra con su cuenta, elige un espacio, escoge día y hora, y listo. El equipo administrador ve todo lo que pasa en un solo lugar.

## 🧪 Pruebas de la web

Mira el recorrido paso a paso, con imágenes, en la [guía de pruebas de la web](PRUEBAS-WEB.md).

## ¿Qué se puede hacer?

**Si eres miembro**
- Ver los espacios disponibles (salas, escritorios, etc.) con su foto, capacidad y precio por hora.
- Reservar un espacio eligiendo fecha, hora de inicio y fin, y cuántas personas van.
- Ver el valor de la reserva antes de confirmarla.
- Consultar y cancelar tus reservas.

**Si eres administrador**
- Crear, editar y activar o desactivar espacios.
- Ver la agenda del día: quién viene y a qué espacio.
- Ver y cancelar cualquier reserva.
- Activar o desactivar cuentas de miembros.
- Consultar un panel con las reservas de hoy, los ingresos del mes y qué espacios se usan más.

## Reglas simples para reservar

- El coworking abre de 7:00 a. m. a 9:00 p. m.
- Las reservas se hacen en bloques de 30 minutos.
- No se puede reservar en el pasado ni para más personas de las que caben.
- Si el espacio ya está ocupado a esa hora, la app avisa.

## Cada quien ve solo lo suyo

La app muestra menús y botones distintos según el tipo de cuenta. Un miembro no ve las opciones de administración.

## Cómo probarla en tu computador

Necesitas tener [Node.js](https://nodejs.org) instalado.

1. Abre una terminal en esta carpeta.
2. Instala lo necesario: `npm install`
3. Arráncala: `npm start`
4. Abre `http://localhost:4200` en el navegador.

La web se conecta sola a la [API de Colmena](https://github.com/davidrt301/colmena-api-prueba), que es la parte que guarda los datos.

## Hecho con

Angular · TypeScript · Conexión con una API REST (JWT)

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.

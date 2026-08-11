# Roommates
Aplicación web que facilita el registro y control de gastos compartidos entre roommates. Proporciona una forma intuitiva de calcular quién debe pagar qué, evitando conflictos sobre la división de costos.

La aplicación fue desarrollada usando Node.js y expressJS en el backend, implementando una API RESTful (randomUser) con axios y uuid. Se utilizó el File System de Node para la persistencia de datos en archivos. Se implementó un sistema completo de manejo de errores para garantizar que la aplicación sea resiliente ante fallos. Se configuró Nodemailer para enviar notificaciones por correo a los usuarios sobre sus deudas y pagos. La arquitectura fue diseñada siguiendo principios REST para facilitar la escalabilidad y mantenimiento del código.

## Demo
https://github.com/user-attachments/assets/ac6828f8-5a29-4320-bcd3-69d6d1019e2a

## Stack
- Node.js
- express
- Axios
- API RESTful (https://randomuser.me/api)
- uuid
- File System de Node
- Nodemailer

## Cómo correrlo localmente
git clone https://github.com/Yannelee/Roommates.git
cd Roommates
npm install
npm run dev

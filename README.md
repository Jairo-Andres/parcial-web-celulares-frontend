# Inventario de celulares · frontend

![Angular](https://img.shields.io/badge/Angular-17-DD0031?logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.4-3178C6?logo=typescript&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-1.7-5A29E4?logo=axios&logoColor=white)

**Interfaz web para registrar, consultar, editar y eliminar celulares. Es el frontend de un parcial de desarrollo web.**

[Backend en Spring Boot](https://github.com/Jairo-Andres/parcial-web-celulares-backend) · [Correrlo](#correrlo) · [Pantallas](#pantallas) · [English](#english)

## Correrlo

Necesitas Node.js 18.13 o superior y el [backend](https://github.com/Jairo-Andres/parcial-web-celulares-backend#correrlo) en marcha en el puerto 8080.

```bash
git clone https://github.com/Jairo-Andres/parcial-web-celulares-frontend.git
cd parcial-web-celulares-frontend
npm install
npm start
```

Abre <http://localhost:4200>.

## Pantallas

| Ruta | Qué permite |
|---|---|
| `/getAll` | Ver todos los celulares |
| `/get` | Buscar uno por su id |
| `/create` | Registrar uno nuevo |
| `/update` | Editar uno |
| `/delete` | Eliminar uno |

De cada celular se guarda la marca, el serial, la fecha de compra, el año de lanzamiento, el precio, el sistema operativo y la gama.

## Estructura

```
src/app/components/   Una carpeta por operación
src/app/services/     Llamadas a la API con Axios
src/app/models/       Modelo del celular
src/app/app.routes.ts Rutas
```

Los componentes son *standalone*, sin módulos de Angular.

## Límites conocidos

- La interfaz es funcional, sin estilos visuales.
- Al crear, editar o eliminar, el resultado solo aparece en la consola del navegador.
- `npm test` pasa 9 de 10 pruebas. La que falla busca el título de ejemplo que genera Angular, que ya no existe.
- La dirección de la API está escrita en `celular.service.ts`.
- `ParcialWebFront` es un enlace a una carpeta que no se publicó. Se puede ignorar.

## English

Angular interface for a phone inventory, built for a web development exam in May 2024. It uses a separate [Spring Boot API](https://github.com/Jairo-Andres/parcial-web-celulares-backend).

- **Stack:** Angular 17 with standalone components, TypeScript and Axios.

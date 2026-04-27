# Sistema de Gestión de Activos Tecnológicos - CUC

Aplicacion web para el control de inventario y mantenimientos de hardware en la Universidad de la Costa.

## Avance del Proyecto (Corte 2)
- **Estructura Base:** Next.js con App Router.
- **Base de Datos:** PostgreSQL.
- **ORM:** Prisma para la gestión de datos.
- **Interfaz:** Tabla responsiva con Tailwind CSS.

## Requerimientos del Sistema
Para correr este proyecto localmente:
1. Node.js instalado.
2. Una instancia de PostgreSQL activa.
3. Crear y configurar el archivo `.env` con tu `DATABASE_URL`. (Ejemplo: DATABASE_URL="postgresql://postgres:TU_CONTRASEÑA@localhost:5432/inventario_cuc?schema=public")


## Instalación
```bash
# 1. Instalar dependencias
npm install

# 2. Sincronizar base de datos
npx prisma migrate dev

# 3. Ejecutar
npm run dev
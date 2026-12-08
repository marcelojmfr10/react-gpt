# react-gpt

Frontend de utilidades OpenAI y asistente.

## Stack

- React 19.0.0
- Vite 6.1.0
- TypeScript 5.7.2
- Tailwind CSS 4.2.1
- React Router 7.13.1

## Arquitectura

- presentation → use-case (fetch) → backend `Nest/OpenAI/nest-gpt`.
- `menuRoutes` en `router.tsx` define rutas y sidebar.

### Estructura

| Ruta | Contenido |
|---|---|
| `src/core/use-cases/` | Llamadas al backend |
| `src/presentation/` | pages, components, layouts, router, template |
| `src/interfaces/` | Respuestas |

## Puesta en marcha

```bash
npm install
cp .env.template .env   # completar valores
npm run dev
```

### Variables de entorno

Definidas a partir de `.env.template`:

- `VITE_GPT_API`
- `VITE_ASSISTANT_API`

## Scripts

| Comando | Ejecuta |
|---|---|
| `npm run dev` | `vite` |
| `npm run build` | `tsc -b && vite build` |
| `npm run lint` | `eslint .` |
| `npm run preview` | `vite preview` |

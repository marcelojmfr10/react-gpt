# AGENTS.md — react-gpt

Frontend de utilidades OpenAI y asistente.

## Stack

- React 19.0.0
- Vite 6.1.0
- TypeScript 5.7.2
- Tailwind CSS 4.2.1
- React Router 7.13.1

## Comandos

Gestor de paquetes: `npm`.

| Comando | Ejecuta |
|---|---|
| `npm run dev` | `vite` |
| `npm run build` | `tsc -b && vite build` |
| `npm run lint` | `eslint .` |
| `npm run preview` | `vite preview` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/core/use-cases/` | Llamadas al backend |
| `src/presentation/` | pages, components, layouts, router, template |
| `src/interfaces/` | Respuestas |

## Arquitectura

- presentation → use-case (fetch) → backend `Nest/OpenAI/nest-gpt`.
- `menuRoutes` en `router.tsx` define rutas y sidebar.

## Convenciones

- Funcionalidad nueva: use-case + página + entrada en `menuRoutes`.
- Tailwind 4.

## Precauciones

- Variables de entorno: `VITE_GPT_API`, `VITE_ASSISTANT_API`. No versionar valores reales.

Más detalle en [README.md](./README.md).

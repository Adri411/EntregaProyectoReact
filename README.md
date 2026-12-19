# Taller React · Catálogo

## Requisitos

- Node.js 22.12+ (o Node 20.19+).
- npm.
- Navegador web.

## Instalación y ejecución

```bash
npm install
npm run dev
```

Abre la URL que aparece en la terminal y utiliza F12 → Consola para observar los registros.

## Objetivo del taller

El objetivo es analizar y optimizar el rendimiento de una aplicación React mediante las siguientes herramientas:

- `React.memo`: evita renders innecesarios de componentes cuando sus propiedades no cambian.
- `useMemo`: memoriza el resultado de cálculos costosos.
- `useCallback`: mantiene estable la referencia de una función entre renders.
- `useRef`: conserva referencias y valores mutables sin provocar renders.

## Optimizaciones realizadas

### 1. React.memo

Se aplicó `memo` a los componentes `Summary` y `ProductList` para evitar que se rendericen cuando sus propiedades permanecen iguales.

### 2. useMemo

Se utilizó `useMemo` para memorizar el resultado de `calculate()`. De esta manera, el cálculo del catálogo solo vuelve a ejecutarse cuando cambia la categoría.

### 3. useCallback

Se utilizó `useCallback` para mantener estable la referencia de la función `add`. Así, `ProductList` no recibe una función nueva en cada render del componente padre.

### 4. useRef

Se utilizó `useRef` en `SearchBox` para:

- Enfocar el campo de búsqueda mediante `inputRef`.
- Guardar el identificador del temporizador mediante `timeoutRef`.
- Cancelar una búsqueda en curso.
- Limpiar el temporizador cuando el componente se desmonta.

## Resultados de las mediciones

Se comparó el comportamiento inicial con el comportamiento después de aplicar las optimizaciones.

| Medición | Inicial | Optimizado |
|---|---:|---:|
| Render de App | 6 | 6 |
| Cálculos del catálogo | 6 | 1 |
| Render de Summary | 6 | 1 |
| Render de ProductList | 6 | 1 |

Los resultados corresponden a una carga inicial y cinco cambios del estado del componente padre, sin modificar la categoría ni añadir productos.

El cálculo artificial del catálogo tarda aproximadamente 1,9-2 segundos. Con `useMemo`, este cálculo deja de repetirse cuando cambian estados que no afectan a la categoría.

**Conclusión:** las optimizaciones reducen los cálculos costosos y los renders innecesarios sin eliminar la funcionalidad de la aplicación.

## Comprobaciones funcionales

Se comprobó que siguen funcionando correctamente:

- Cambiar la categoría del catálogo.
- Añadir productos al carrito.
- Iniciar y pausar el reloj.
- Enfocar el campo de búsqueda.
- Iniciar una búsqueda simulada de cinco segundos.
- Cancelar una búsqueda en curso.
- Mostrar el resultado cuando termina el temporizador.

## Estilos con Emotion

El proyecto utiliza TypeScript (TSX), `@emotion/react` y `@emotion/styled`.

Los estilos están definidos en `src/styles.ts`. Los componentes estilizados se declaran fuera de `App` para conservar su identidad entre renders.

## Adaptación a TypeScript

El proyecto utiliza archivos `.tsx` y `.ts` en lugar de `.jsx` y `.js`.

Para las referencias del reto se utilizan:

```tsx
useRef<HTMLInputElement>(null)
useRef<ReturnType<typeof setTimeout> | null>(null)
```

El identificador del temporizador se comprueba antes de cancelarlo para evitar operar con un valor `null`.

## Comprobación y compilación

Si los scripts están configurados en `package.json`, puedes ejecutar:

```bash
npm run typecheck
npm run build
```

El primero comprueba los tipos de TypeScript y el segundo genera la compilación de producción.

## Documentación oficial

- https://es.react.dev/reference/react/memo
- https://es.react.dev/reference/react/useMemo
- https://es.react.dev/reference/react/useCallback
- https://es.react.dev/reference/react/useRef
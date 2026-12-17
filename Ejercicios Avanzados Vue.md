# Tarea de Investigación y Arquitectura en Vue 3: De Consulta a API a SPA Profesional

**Objetivo general:**  
Investigar los patrones de arquitectura estándar del ecosistema de Vue 3 y aplicarlos de forma autónoma para evolucionar vuestro proyecto actual de consulta a una API abierta hacia una **Single Page Application (SPA)** real.

**Metodología de trabajo:**  
Para cada bloque deberéis:
1. **Investigar** el concepto en la documentación oficial (`vuejs.org`, `router.vuejs.org`, `pinia.vuejs.org`, MDN).
2. **Documentar** brevemente las decisiones tomadas y las respuestas a las preguntas de investigación en un archivo `INVESTIGACION.md` en la raíz del proyecto.
3. **Implementar** la solución en una nueva rama de Git llamada `feat/arquitectura-spa`.

---

## Bloque 1: Enrutamiento del lado del cliente (Vue Router)

**El problema:**  
Actualmente, si el usuario navega por la aplicación o abre el detalle de un elemento, la URL del navegador no cambia. Esto impide compartir enlaces directos (*deep linking*), guardar marcadores o usar los botones "Atrás" y "Adelante" del navegador.

### Preguntas de investigación
* ¿Cuál es la diferencia técnica entre `createWebHistory()` y `createWebHashHistory()` en Vue Router? ¿Qué problema puede aparecer en producción al usar `WebHistory` y recargar una ruta profunda (`F5`)?
* ¿Qué es el *lazy loading* (carga diferida) de rutas y cómo mejora el rendimiento inicial de la aplicación?
* ¿Cómo se define una ruta dinámica para capturar parámetros (ej. un `id`) y una ruta *catch-all* para gestionar errores 404 en Vue Router 4?

### Reto práctico
1. Sustituye cualquier cambio de vista condicional (`v-if`) por rutas reales con Vue Router.
2. Implementa como mínimo: ruta principal (`/`), vista de detalle dinámica (`/detalle/:id`), vista de favoritos (`/favoritos`) y página 404 personalizada.
3. **Investigación extra (Opcional):** Investiga qué son las **rutas anidadas (`children`)** y divide la vista de detalle en al menos dos sub-rutas (ej. `/detalle/:id/resumen` y `/detalle/:id/extra`).

---

## Bloque 2: El estado de la aplicación en la URL (*Query Params*)

**El problema:**  
Cuando un usuario realiza una búsqueda, aplica un filtro o avanza de página y pulsa `F5`, pierde todo el contexto y vuelve al estado inicial.

### Preguntas de investigación
* ¿En qué se diferencian los **parámetros de ruta (`route.params`)** de los **parámetros de consulta (`route.query`)** y cuándo debe usarse cada uno?
* ¿Cuál es la diferencia entre navegar usando `router.push()` y `router.replace()`? ¿Cuál tiene más sentido al escribir en un buscador en tiempo real?
* ¿Qué es la técnica de ***debounce*** y por qué es fundamental al conectar un `<input>` con una API pública?

### Reto práctico
1. Haz que la URL refleje en todo momento el estado de búsqueda, filtros o paginación (ej. `/?q=valor&page=2`).
2. Al cargar la vista principal o usar el botón "Atrás" del navegador, la aplicación debe leer la URL y restaurar automáticamente los resultados correspondientes.
3. **Investigación extra (Opcional):** Investiga cómo implementar un *debounce* nativo en JavaScript (sin librerías externas) para retrasar las peticiones mientras el usuario escribe.

---

## Bloque 3: Reutilización de lógica asíncrona (*Composables*)

**El problema:**  
Repetir bloques `try / catch`, llamadas `fetch` y variables de `loading`/`error` en cada vista hace que el código sea difícil de mantener y propenso a errores.

### Preguntas de investigación
* ¿Qué es un ***Composable*** en Vue 3 y en qué se diferencia de una función utilitaria clásica de JavaScript o de un componente `.vue`?
* ¿Qué es una **condición de carrera (*race condition*)** al realizar peticiones asíncronas a una API desde un buscador?
* ¿Cómo funciona la API nativa `AbortController` de JavaScript para cancelar una petición `fetch` en curso?

### Reto práctico
1. Investiga la convención de nombres y estructura de la carpeta `src/composables/` y crea tu propio `useFetch.js` reutilizable.
2. Elimina las llamadas `fetch` directas de tus vistas y asegúrate de gestionar visualmente los tres estados de toda operación asíncrona: **cargando**, **error** y **estado vacío**.
3. **Investigación extra (Opcional):** Integra `AbortController` en tu *composable* para cancelar peticiones obsoletas si el usuario lanza una nueva antes de que termine la anterior.

---

## Bloque 4: Gestión de estado global y persistencia (Pinia)

**El problema:**  
Cuando varios componentes no relacionados directamente necesitan compartir información (por ejemplo, una tarjeta en la vista de detalle y un contador en la barra de navegación superior), pasar `props` y `emits` entre niveles se vuelve insostenible (*prop drilling*).

### Preguntas de investigación
* ¿Qué diferencias hay en Pinia entre definir un *store* con **Option Stores** y con **Setup Stores**? ¿Por qué suele preferirse uno sobre otro en Vue 3 con `<script setup>`?
* ¿Qué ocurre con la reactividad en Vue si haces *destructuring* directamente sobre un *store* de Pinia y qué utilidad oficial (`storeToRefs`) resuelve este problema?
* ¿Cómo se sincroniza un estado reactivo con `localStorage` para lograr persistencia entre sesiones?

### Reto práctico
1. Implementa un *store* de Pinia para gestionar una colección de **favoritos** accesible desde cualquier vista.
2. Muestra un contador reactivo en la navegación principal que se actualice en tiempo real desde cualquier punto de la app.
3. Persiste los datos en `localStorage` y comprueba que se mantienen tras cerrar y reabrir el navegador.
4. **Investigación extra (Opcional):** Investiga estrategias básicas de **caché en memoria** para evitar repetir peticiones `fetch` cuando el usuario vuelve a consultar un elemento ya visitado.

---

## Bloque 5: Seguridad en el cliente y Navigation Guards

**El problema:**  
En una aplicación real existen zonas privadas o restringidas a las que no se debe permitir acceder si el usuario no cumple ciertos requisitos (como estar autenticado).

### Preguntas de investigación
* ¿Qué son los **Navigation Guards** en Vue Router y en qué orden se ejecutan los *guards* globales (`beforeEach`)?
* ¿Para qué sirve la propiedad **`meta`** en la definición de una ruta?
* ¿Por qué la protección de rutas en el cliente (Vue Router) **no sustituye** a la seguridad real en el servidor (*backend*)?

### Reto práctico
1. Crea un *store* de autenticación simulada y dos rutas nuevas: `/login` y `/perfil`.
2. Protege `/perfil` mediante un *Navigation Guard* global para que, si un usuario sin sesión intenta entrar, sea redirigido a `/login`.
3. Al completar el login, redirígelo automáticamente a la ruta que intentaba visitar originalmente.

---

## Entregables y Criterios de Evaluación

Para completar la práctica deberás subir a tu rama `feat/arquitectura-spa`:
1. **El código fuente** funcionando sin errores en consola tras realizar una recarga dura (`F5`) en cualquier ruta.
2. **El archivo `INVESTIGACION.md`** con las respuestas redactadas con tus propias palabras (no copias literales de la documentación), un diagrama sencillo de tu nueva arquitectura y las fuentes oficiales consultadas.

| Criterio | Qué se evaluará | Peso |
| :--- | :--- | :---: |
| **Investigación y rigor técnico (`INVESTIGACION.md`)** | Claridad de las respuestas, comprensión real de los conceptos y referencias oficiales. | 30% |
| **Arquitectura y modularidad** | Uso correcto de rutas, *composable* reutilizable y *stores* de Pinia sin lógica acoplada en vistas. | 35% |
| **Experiencia de usuario y robustez** | Enlaces profundos funcionales (`F5`), persistencia tras recarga y estados *loading/error/empty*. | 20% |
| **Seguridad en navegación y extras** | *Navigation Guard* funcional y retos opcionales implementados. | 15% |

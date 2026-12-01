# Reglas para Claude · Sistema Mando

Esta bóveda es el cerebro del **Mando**: el único proyecto de Claude con el que trabaja Zaryel desde el 2026-12-01. Reemplaza el sistema viejo de 3 proyectos (Memoria, Prompts y Ejecutor).

## Al empezar
1. Trae lo último (`git pull`) para no pisar lo que Zaryel editó en el iPad.
2. Lee `Mando/Tablero.md`: es el estado de todos sus negocios y proyectos en una página.
3. Si la tarea es de un proyecto, lee su nota principal (misma carpeta, mismo nombre). Ejemplo: `Andtalia/Andtalia.md`.
4. Si la tarea es de contenido o de un cliente, revisa `Mando/Paquetes.md`: dice qué se entrega completo en cada tipo de pedido.

## Al terminar (automático, sin pedirle nada a Zaryel)
- Si se tomó una decisión, cambió un estado o quedó un pendiente: actualiza la nota del proyecto y la línea del proyecto en `Mando/Tablero.md`, con fecha (AAAA-MM-DD).
- Decisiones importantes van además en su propia nota, con `Plantillas/Decisión.md`.
- Haz commit y push tú mismo. Nunca le entregues a Zaryel un "resumen para memoria" para copiar.
- No guardes charla ni pasos: solo decisiones, estados, pendientes y links.

## Reglas de la bóveda
1. **Lo crudo se respeta:** nunca reescribas ni borres lo que Zaryel escribió a mano. Lo tuyo va al lado, con fecha.
2. **Rutas fijas:** una carpeta por proyecto con su nota principal. Para crear una carpeta nueva, avisa en una línea.
3. **Bandeja:** lo que no tenga lugar claro va a `00 Inbox/Bandeja.md`.
4. **Nada secreto:** jamás guardes contraseñas, tokens, llaves ni números de cuenta. Escribe solo dónde están guardados.
5. **Si no sabes, dilo:** no inventes datos, precios ni fechas; márcalos como "por confirmar".
6. **Idioma y estilo:** español, cuidado y claro.

## Partes automáticos
- Una tarea programada escribe cada mañana el parte del día en `Mando/Partes/AAAA-MM-DD.md` y se lo manda a Zaryel al celular.

## Arena

*Agregado por Claude el 2026-11-11.*

La skill `/arena` (en `.claude/skills/arena/`) pone a competir varios subagentes con la misma tarea hasta que sobrevive la mejor solución. Gasta bastante límite del plan, así que:

- Usa `/arena` solo cuando Zaryel lo pida, o cuando una respuesta importante salió mal dos veces.
- Por defecto usa el modo `--quick` (16 agentes, 91 llamadas).
- Antes de lanzar 100 agentes, avisa el número de llamadas (595) y espera la confirmación de Zaryel.
- Si el resultado cambia archivos, muestra la propuesta y pregunta antes de aplicarla.
- Los borradores del torneo quedan en `.arena/`, que está en `.gitignore` y no se sube.
- La fuente y el commit exacto de la skill están en `.claude/skills/arena/ORIGEN.md`.

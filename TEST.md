# Reporte de QA Manual — My Pantry 🌽

**Autor:** Cristopher Casanova
**Proyecto probado:** My Pantry (fork de [nandorfdz/my-pantry])
**Fecha de inicio:** 2026-07-08
**Objetivo:** Documentar el proceso de testing manual sobre la app, como práctica de QA Automation Engineering (Fase 1 del plan de estudio).

---

## 1. Análisis — Mapa de funcionalidades

> Antes de escribir casos de prueba, se documenta qué hace cada pantalla, qué inputs/outputs maneja, y si depende de una API externa.

| Pantalla / Módulo | ¿Qué hace? | Inputs del usuario | Outputs / resultado | ¿Depende de API externa? |
|---|---|---|---|---|
| Hoy | | | | |
| Alacena | | | | |
| Comunidad | | | | |
| Diario | | | | |
| Ajustes | | | | |

*(Completar esta tabla navegando la app pantalla por pantalla. Agregar filas si hay más módulos.)*

---

## 2. Diseño — Casos de prueba

> Por cada funcionalidad, se definen casos de prueba: camino feliz, casos límite, y casos de error esperado.

| ID | Módulo | Caso de prueba | Pasos | Resultado esperado | Tipo |
|---|---|---|---|---|---|
| TC-001 | Agregar producto | Llenar todos los campos correctamente y dar "Agregar a la alacena" | | | Feliz |
| TC-002 | Agregar producto | Dejar "Producto" vacío y presionar "Agregar a la alacena" | | | Error |
| TC-003 | Agregar producto | Cantidad = 0 | | | Límite |
| TC-004 | Agregar producto | Cantidad negativa (-5) | | | Error |
| TC-005 | Agregar producto | Cantidad con decimales (2.5) | | | Límite |
| TC-006 | Agregar producto | "Estimar nutrición con IA" con producto común (ej. "manzana") | | | Feliz |
| TC-007 | Agregar producto | "Estimar nutrición con IA" con campo Producto vacío | | | Error |
| TC-008 | Agregar producto | "Estimar nutrición con IA" con texto sin sentido (ej. "asdkjfh") | | | Límite |
| TC-009 | Agregar producto | Dejar "Caduca" vacío (es opcional) y agregar | | | Feliz |
| TC-010 | Agregar producto | Fecha de caducidad ya pasada | | | Límite |
| TC-011 | Agregar producto | Presionar "Cancelar" con campos ya llenos | | | Límite |
| TC-012 | Agregar producto | Nombre de producto con emojis/símbolos (ej. "🍎Manzana#1") | | | Límite |
| TC-013 | Agregar producto | Nombre de producto extremadamente largo (100+ caracteres) | | | Límite |
| TC-014 | Agregar producto | Cambiar cada opción del dropdown "Unidad" y ver si afecta el cálculo de nutrición | | | Límite |
| TC-015 | Agregar producto | Doble clic rápido en "Agregar a la alacena" | | | Límite |

---

## 3. Desarrollo / Ejecución — Resultados

> Al ejecutar cada caso de prueba, se registra el resultado real y, si hay discrepancia, se documenta como bug.

| ID caso | Resultado real | ¿Pasó? (Sí/No) | Severidad si falló (Crítica/Alta/Media/Baja) | Notas |
|---|---|---|---|---|
| TC-001 | | | | |
| TC-002 | | | | |

---

## 4. Bugs encontrados (detalle)

> Para cada bug con severidad Media o superior, documentar con detalle reproducible.

### BUG-001: [Título corto del bug]
- **Módulo afectado:**
- **Severidad:**
- **Pasos para reproducir:**
  1.
  2.
  3.
- **Resultado esperado:**
- **Resultado obtenido:**
- **Evidencia (screenshot/log):**

---

## 5. Notas generales y aprendizajes

>

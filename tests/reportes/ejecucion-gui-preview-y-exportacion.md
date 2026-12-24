# Ejecución: vista previa y exportación GUI (#2478)

Plan: `tests/casos/funcionales/gui-preview-y-exportacion.md`

| Elemento | Registro |
|---|---|
| Responsable | Luza25-A |
| Fecha | 2026-12-24 |
| Sistema operativo | Windows 11 (10.0.26300) |
| Python | 3.11.3 |
| PySide6 | 6.12.1 |
| Commit SHA | 61d48996d0282031379da0461171c1e761f86adc |

## Resultados

`DialogoPreviewExportacion` no está integrado en la aplicación. Los casos 02 a 05 se observaron abriendo el componente con un script auxiliar; no se dan por aprobados desde la GUI.

| ID | Resultado real | Estado | Evidencia | Bug |
|---|---|---|---|---|
| CALC-PREV-01 | Sin flujo de exportación en la GUI | Bloqueado | Revisión del código | PENDIENTE |
| CALC-PREV-02 | Componente aislado: PENDIENTE | Bloqueado | [captura](../manuales/evidencias/gui-preview-y-exportacion/CALC-PREV-02.png) | PENDIENTE |
| CALC-PREV-03 | Componente aislado: PENDIENTE | Bloqueado | [captura](../manuales/evidencias/gui-preview-y-exportacion/CALC-PREV-03.png) | PENDIENTE |
| CALC-PREV-04 | Componente aislado: PENDIENTE | Bloqueado | [captura](../manuales/evidencias/gui-preview-y-exportacion/CALC-PREV-04.png) | PENDIENTE |
| CALC-PREV-05 | Componente aislado: PENDIENTE | Bloqueado | [captura](../manuales/evidencias/gui-preview-y-exportacion/CALC-PREV-05.png) | PENDIENTE |
| CALC-PREV-06 | Componente aislado: confirmar devuelve `confirmado = True`; no hay guardado | Bloqueado | Salida: `confirmado = True` | PENDIENTE |
| CALC-PREV-07 | Sin selección de formato en la GUI | Bloqueado | Revisión del código | PENDIENTE |
| CALC-PREV-08 | Sin opción de exportar en la GUI | Bloqueado | Revisión del código | PENDIENTE |
| CALC-PREV-09 | Sin flujo de guardado | Bloqueado | Revisión del código | PENDIENTE |
| CALC-PREV-10 | Sin flujo de guardado | Bloqueado | Revisión del código | PENDIENTE |
| CALC-PREV-11 | PENDIENTE | PENDIENTE | [distancia 0](../manuales/evidencias/gui-preview-y-exportacion/CALC-PREV-11a.png), [texto](../manuales/evidencias/gui-preview-y-exportacion/CALC-PREV-11b.png) | PENDIENTE |
| CALC-PREV-12 | El CLI mostró la ayuda y terminó sin `Procesando...`; no se encontró una operación que use el indicador | Bloqueado | Salida: `usage: chuspacalc [-h] [--version] [--json]` | PENDIENTE |

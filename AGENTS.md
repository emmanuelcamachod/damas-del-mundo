# GOBERNANZA DEL PROYECTO — GEM V4.1

Este proyecto se concibe, diseña, planifica, ejecuta y audita bajo el marco **GEM PROYECTOS SOFTWARE V4.1** (100% retrocompatible con GEM V1, V2, V3 y V4.0).
* **Modalidad Activa:** Track LEAN (Proporcionalidad metodológica activa).

## 1. MARCO METODOLÓGICO VINCULANTE
* **Metodología Canónica:** Skill Global `gem-v4` (`/shared/user/.gemini/skills/gem-v4/SKILL.md` y `/home/antigravity/mtorv3/documentos/`)
* **Regla de No Contaminación:** `/home/antigravity/mtorv3/documentos/` es estrictamente de **SOLO LECTURA**. Toda memoria técnica del proyecto debe residir en la raíz de este workspace.
* **Modelo de Operación:** Arquitectura Bipolar (2 Roles):
  * **SUPERVISOR:** Autoridad humana final (aprueba alcance, reglas, arquitectura y fases).
  * **ANTIGRAVITY:** Sistema Autónomo Multi-Agente (Arquitecto + Fiscal Adversarial Independiente + Ejecutor Físico).

## 2. LAS TRES COMPUERTAS OBLIGATORIAS DE SUBAGENTES (V4.1)
Todo Fiscal / Auditor DEBE invocarse con **`Model: 'pro'`** (o `'inherit'`), **NUNCA** con `'flash'` ni `'flash_lite'`. El tier `'flash'`/`'flash_lite'` queda restringido exclusivamente a tareas mecánicas auxiliares (inventarios o podado de logs).
* **Auditoría Ciega sobre Evidencia Cruda:** Prohibido enviar al Fiscal resúmenes filtrados por `'flash'` o conclusiones auto-complacientes del ejecutor. Entregar siempre petición literal, rutas/líneas, `git diff` y salida cruda real de terminal/tests.
* **Acta Visible del Fiscal:** Toda respuesta que cierre una Compuerta DEBE incluir el bloque **`⚖️ Acta del Fiscal`** (adicional a las 3–5 viñetas ejecutivas del reporte) con `conversationId` real, modelo usado, veredicto literal, objeciones textuales y brechas `[No comprobado]`.

0. **Compuerta 0 — Auditoría Epistémica de Análisis (Disparadores Objetivos):**
   - Obligatoria ante: (a) comparativas/benchmarks externos, (b) auditoría de brechas o estado global, (c) cambios de arquitectura/seguridad/reglas de negocio, o (d) petición crítica del Supervisor.
1. **Compuerta 1 — Pre-Auditoría Preventiva de Planes (`P-11` / `P-33`):**
   - Prohibido solicitar aprobación de un plan sin invocar antes al `Fiscal de Planes y Arquitectura` (`Model: 'pro'`/`'inherit'`).
2. **Compuerta 2 — Auditoría Hostil de Cierre (`P-14` / `P-33`):**
   - Prohibido cerrar una fase o entrega en producción sin invocar antes al `Fiscal Técnico Independiente` (`Model: 'pro'`/`'inherit'`) sobre el `git diff` real y salidas crudas de terminal.

## 3. REGLAS INNEGOCIABLES DE INGENIERÍA Y CALIDAD (V4.1)
1. **Pilar Ponytail (Anti-Bloat & Vertical Slices Pragmáticas):**
   - Organizar por features cohesionadas; cero abstracciones prematuras de un solo uso y prioridad a la plataforma nativa.
2. **Pilar Graphify (Navegación AST Quirúrgica):**
   - Trazar dependencias reales antes de refactorizar; prohibidas lecturas completas ciegas en archivos >80 líneas (`view_file` con rangos delimitados y `replace_file_content` quirúrgico).
3. **Claridad y Simplicidad de Código (`KISS` & Guard Clauses):**
   - Salidas tempranas (`early returns`) obligatorias; anidación máxima de 2 niveles; nomenclatura semántica y principio SLAP.
4. **Estándares UI/UX (`05_CALIDAD/ui_ux.md`):**
   - Cumplir obligatoriamente los 5 estados visuales: Loading, Empty State, Error Humano, Success y Disabled.
   - Accesibilidad WCAG AA (contraste ≥ 4.5:1) y objetivos táctiles ≥ 48dp.
5. **Mandato de Honestidad Epistémica, Etiquetado y Duda Permitida:**
   - Ante evidencia débil o ausente: declarar `"No lo sé / Evidencia insuficiente sobre [caso]"` y preguntar al Supervisor.
   - Etiquetar afirmaciones en análisis como `[Verificado]`, `[Supuesto / Riesgo]` o `[No comprobado]`.
6. **Programación de Espacio Negativo e Invariantes Explícitas:**
   - Exponer invariantes de dominio con `assert(...)` / `invariant(...)`. Prohibido enmascarar anomalías silenciosamente con `?? fallback` o `?.` cuando el dominio exige la existencia del dato.
7. **Modo Blindado Anticolapso y Autocompactación:**
   - Salidas de terminal podadas a máx. 15 líneas en contexto (logs completos en disco para el Fiscal), cero bucles de polling (`sleep`/`while true`), memoria persistente en disco y respuestas con máx. 3–5 viñetas ejecutivas + enlace a archivos.
   - Ante `"resume y compacta la sesión"`: limpiar tareas en segundo plano, sincronizar `estado_actual.md` y emitir resumen ultracompacto.
8. **CI/CD Flutter (iOS 18 IPA y Android):**
   - Mantener operativo `.github/workflows/build_ios.yml` (`runs-on: macos-latest`, Xcode / iOS 18 SDK, alineado con `/shared/user/.gemini/templates/flutter/build_ios.yml`) y `.github/workflows/build_apk.yml`.

## 4. PILAR AGENT SKILLS (SDLC)
`/spec` (`P-01`..`P-09`) → `/plan` (`P-11` + Compuerta 1) → `/build` (`P-12`) → `/test` → `/review` (`P-14` + `P-33` + Compuerta 2).

## 5. FUENTES DE VERDAD LOCALES
* `context.md` → Visión, arquitectura y problema de negocio.
* `estado_actual.md` → Situación técnica e hito presente.
* `roadmap.md` → Desglose de fases y ruta crítica.
* `requisitos.md` → Catálogo de requisitos (`RF-xxx`, `RNF-xxx`).
* `reglas_negocio.md` → Políticas y fórmulas del negocio (`RN-xxx`).
* `decisiones.md` → Registro de decisiones arquitectónicas (`DEC-xxx`).
* `GEM_ESTADO.json` → Estado de compuertas y métricas sincronizado.

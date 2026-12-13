# Team Dev — equipo de desarrollo eficiente con agentes de IA

🌐 **Español** | [English](README.en.md)

Team Dev define un equipo de desarrollo en Markdown, agnóstico de lenguaje, modelo y harness. Está diseñado para mantener la calidad sin convertir la coordinación en el principal consumidor de tokens.

Funciona con cualquier entorno que pueda leer/escribir archivos y ejecutar comandos. El CTO contrata subagentes con la herramienta de delegación del harness sin pedir confirmación; si el harness no tiene ninguna, **antes de empezar** te avisa, te da los pasos para activarla y te pregunta si la activas o sigue en modo de un solo agente.

### Habilitar subagentes por harness

| Harness | Qué hacer |
|---|---|
| Claude Code | Nada: la herramienta `Agent` viene activa. |
| Codex (CLI/IDE) | Viene apagado: actívalo con `/experimental` → *Multi-agents*, o en `~/.codex/config.toml`: `[features]` `multi_agent = true`, y reinicia. Codex solo delega si se le pide explícitamente; `cto.md` ya lo pide. Para usar Tech Lead sube `[agents]` `max_depth` a 2. |
| Gemini CLI | En versiones recientes viene activo; en las antiguas pon `"experimental": { "enableAgents": true }` en `settings.json`. Compruébalo con `/agents`. |
| Antigravity | Viene activo (`invoke_subagent`). Si el agente pide aprobación por cada herramienta, ajusta la política de revisión para que los subagentes puedan escribir en `TASK_DIR` y el proyecto. |
| ChatGPT web / Gemini web | No tienen subagentes ni acceso a tu disco: funcionan en modo de un solo agente. Usa Codex, Gemini CLI o Antigravity. |

Los nombres de las opciones cambian entre versiones: si no aparecen, busca "subagents" / "multi-agent" en la documentación de tu versión.

## Qué cambió: eficiencia sin perder control

El sistema no asigna agentes por una tabla fija de complejidad. El CTO los contrata solo si existe una necesidad demostrable: trabajo independiente sin archivos compartidos, una especialidad ausente, cobertura independiente por riesgo o ahorro real de espera.

| Riesgo | Equipo inicial |
|---|---|
| Bajo: cambio localizado y con tests | 1 dev + gate automático |
| Medio: varios módulos, contrato interno o app/feature nueva | 1 dev + 1 reviewer + 1 QA |
| Alto: migración, seguridad, API pública, concurrencia/thread pools, consultas complejas o cargas masivas a BD, memoria (fugas/liberación), N+1 o bucles anidados | 1 dev + 1 reviewer + 1 QA, con focos `R-*` obligatorios |

Se empieza con un máximo de 2 devs activos, 1 reviewer y 1 QA. Cualquier ampliación debe quedar justificada en el registro de equipo. UX se usa únicamente cuando cambia una interfaz visual o flujo humano. PO, PM y Tech Lead son condicionales.

## Organigrama

```text
                CTO  (puede consultar a cualquiera)
       ┌─────────┼──────────────┐
       PO        PM        Tech Lead(s)
                               │
                 Dev · Reviewer · QA · UX
```

Cada agente habla solo con su superior (registrado en `00-equipo.md`); los pares no se comunican entre sí. Sin Tech Lead, el CTO lidera directamente. Solo el CTO habla con el usuario, con las preguntas en un único lote.

## Comunicación compacta

La carpeta de la tarea es la fuente de verdad. El CTO mantiene un estado canónico y los demás roles escriben solo deltas: criterios cubiertos, rutas/símbolos modificados, evidencia, decisiones nuevas y bloqueos.

- No se reenvían briefs, planes ni historiales completos entre agentes.
- Los reportes limpios son breves; los detalles se reservan para defectos reproducibles, riesgos o decisiones irreversibles.
- Un único gate integrado ejecuta build, lint y suite completa. Review y QA reutilizan esa evidencia cuando sigue siendo válida.
- Las fases son secuenciales: QA solo empieza cuando todos los carriles tienen review `APROBADO`. Nunca review y QA en paralelo.
- Un rechazo solo vuelve al carril afectado; no se reinician etapas ya aprobadas.

Esto es especialmente importante en migraciones: se divide por límites estables —proyecto, biblioteca o capa— y no por archivo o clase.

## Roles

| Archivo | Rol | Cuándo se usa |
|---|---|---|
| [cto.md](cto.md) | CTO | Siempre; triage, contratación y coordinación |
| [product-owner.md](product-owner.md) | PO | Proyecto/feature nueva o alcance ambiguo; PRD y ADR |
| [project-manager.md](project-manager.md) | PM | Varias fronteras o dependencias; plan de carriles |
| [tech-lead.md](tech-lead.md) | Tech Lead | Más de 3 agentes de ejecución o varias áreas |
| [senior-developer.md](senior-developer.md) | Dev | Implementación por frontera de archivos |
| [code-reviewer.md](code-reviewer.md) | Reviewer | Riesgo medio/alto o señal de alerta |
| [qa-engineer.md](qa-engineer.md) | QA | Gate de integración en riesgo medio/alto |
| [ux-designer.md](ux-designer.md) | UX | Cambio de interfaz visual |

## Flujo

```text
Tarea → triage CTO → [PRD/ADR del PO] → [plan PM] → equipo mínimo
      → dev(s) por fronteras independientes → review proporcional
      → (todos los carriles con review APROBADO = listo-gate)
      → gate integrado (build/lint/tests + QA/UX afectado) → cierre
```

El CTO puede ejecutar carriles disjuntos en paralelo dentro de una misma fase. Los carriles que comparten contrato se secuencian. Todo fix, venga de review o de QA, vuelve a pasar por review focal antes del gate. Los topes son tres ciclos de corrección por carril y dos rechazos del gate antes de escalar al usuario.

## Archivos de una tarea

Todos los archivos de una tarea se crean en la carpeta de este equipo (`<ruta-a-team-develop>/tareas/`), **nunca en el proyecto objetivo**, aunque la IA se ejecute desde el proyecto. Única excepción: al cierre, los ADR aceptados se copian a `<proyecto>/docs/adr/` si el usuario lo aprueba. El CTO resuelve esa ruta como absoluta y se la pasa a cada agente.

```text
<ruta-a-team-develop>/tareas/<AAAA-MM-DD_HHMM>-<slug>/
  00-brief.md       objetivo, riesgo, AC, fronteras y comandos
  00-estado.md      estado canónico, solo lo modifica el CTO
  00-equipo.md      agentes usados, a quién reportan y motivo
  00-estado-<área>.md opcional; estado del área de un Tech Lead
  01-prd.md         opcional; PRD del PO
  01-adr-<NNN>-<slug>.md opcional; decisiones de arquitectura
  01-plan.md        opcional; solo para alcance no trivial
  01-ux-<K>.md      opcional; criterios UX afectados
  02-dev-<K>-<N>.md delta compacto de desarrollo
  03-review-<K>-<N>.md veredicto y hallazgos focalizados
  04-qa-<K>-<M>.md gate de integración
  05-resumen.md     resultado y métricas de coordinación
```

Las plantillas están en [tareas/_plantilla](tareas/_plantilla).

## Uso

```text
Lee <ruta-a-team-develop>/cto.md y ejecuta como CTO la tarea:
"<descripción de la tarea>"
Proyecto: <ruta del proyecto>
```

En Codex, Gemini CLI o Antigravity, si el modelo aún no delega, añade al prompt: `Usa subagentes según cto.md; no pidas confirmación.`

Ejemplo:

```text
Lee C:/repos/team-develop/cto.md y ejecuta como CTO la tarea:
"Migrar la biblioteca de validación de Python a C# conservando la API pública y sus pruebas"
Proyecto: C:/repos/mi-solucion
```

El cierre informará los agentes realmente usados, ampliaciones justificadas, handoffs/palabras estimadas y verificaciones reutilizadas. No requiere dependencias ni APIs de un proveedor específico.

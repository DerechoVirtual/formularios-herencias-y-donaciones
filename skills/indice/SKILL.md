---
name: indice
description: "Índice de los 10 formularios de Herencias, testamentos y donaciones — Demandas y solicitudes I. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Herencias, testamentos y donaciones — Demandas y solicitudes I: índice de formularios

> Plugin `formularios-herencias-y-donaciones` · 10 formularios · normativa revisada el 25-11-2026.

## Qué es

Para las sucesiones: testamentos (también forales), aceptación y renuncia de la herencia, declaración de herederos, partición y división judicial, legítimas, colación, desheredación, albaceas y contadores-partidores, y donaciones.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-herencias-y-donaciones:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-herencias-y-donaciones-demandas-2`: Demandas y solicitudes II
- `formularios-herencias-y-donaciones-escritos-y-documentos`: Contestaciones y oposiciones, Recursos, Escritos de trámite y Comunicaciones y cartas
- `formularios-herencias-y-donaciones-actas-y-contratos`: Actas, estatutos y escrituras y Contratos y pactos

### Demandas, peticiones y solicitudes iniciales (10)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0473 | Demanda de juicio ordinario de petición de herencia | `demanda-juicio-ordinario-peticion-herencia-civ-0473` |
| CIV-0476 | Demanda de juicio ordinario que impugna la desheredación en el testamento | `demanda-juicio-ordinario-impugna-desheredacion-civ-0476` |
| CIV-0478 | Demanda de juicio ordinario de reducción de la cuota hereditaria por donación inoficiosa | `demanda-juicio-ordinario-reduccion-cuota-hereditaria-civ-0478` |
| CIV-0479 | Demanda de juicio ordinario de complemento de legítima según el Derecho civil de Cataluña | `demanda-juicio-ordinario-complemento-legitima-segun-civ-0479` |
| CIV-0480 | Demanda de juicio ordinario de nulidad del acta notarial de notoriedad de declaración de herederos | `demanda-juicio-ordinario-nulidad-acta-notarial-civ-0480` |
| CIV-0481 | Demanda de juicio ordinario que impugna la partición por no incluir bienes en el inventario | `demanda-juicio-ordinario-impugna-particion-no-incluir-civ-0481` |
| CIV-0482 | Demanda de juicio ordinario de reclamación de legítima por nulidad de la desheredación | `demanda-juicio-ordinario-reclamacion-legitima-nulidad-civ-0482` |
| CIV-0483 | Demanda de juicio ordinario de reclamación de legítima en derecho común por preterición intencional | `demanda-juicio-ordinario-reclamacion-legitima-derecho-civ-0483` |
| CIV-2335 | Demanda de nulidad de la institución de heredero por desheredación injusta en Derecho foral | `demanda-nulidad-institucion-heredero-desheredacion-civ-2335` |
| CIV-2358 | Demanda de juicio verbal para reclamar los alimentos dejados en un legado | `demanda-juicio-verbal-reclamar-alimentos-dejados-legado-civ-2358` |

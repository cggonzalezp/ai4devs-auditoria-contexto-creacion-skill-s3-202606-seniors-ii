# Entregable · Sesión 3 — Copilotos IA

- **Nombre / usuario:** Carlos Gabriel Gonzalez Pinto / cggonzalezp
- **Fecha de entrega:** 22 Jun 2026
- **Repo auditado en la Parte A** (solo tipo/contexto, NO el código): Mono repo de aplicación interna para cálculo de pago de honorarios profesionales, descuentos por crédito y descuentos por formación (4 meses, app hecha con vibe coding experimental).

---

## 1. Hallazgos de la auditoría (Parte A)

> 3-5 cosas que el agente **no pudo inferir** del código y que tendrías que decirle explícitamente.
> Redáctalas para que otra persona las entienda sin contexto adicional. **Sin código propietario ni secretos.**

1. No menciona claramente los roles y permisos: PEOPLE vs ADMIN, qué puede hacer cada uno y qué rutas están protegidas.
2. No indicó que seed.ts es parte del contrato del proyecto: 
    - Debe mantenerse actualizado con cada cambio de dominio.
    - No debe correr automáticamente en staging.
    - Seed es para demo/test, no para producción.
3. Modelo de permisos más fino: middleware en middleware.ts, redirects por rol al login, /access-denied, home / con dashboard distinto por rol.
4. Definición de hecho: código + test automatizado + rama correcta
5. QA deploy: auto-deploy ECR desactivado; un solo mecanismo vía GitHub Actions + terraform apply; auth_secret nunca en repo.

---

## 2. SKILL.md de la skill creada (Parte B)

---
name: conventional-commits
description: ALWAYS invoke this skill before writing any git commit message, without exception — even when the commit is part of a larger task the user requested (e.g. "add these files and commit", "stage and commit"). Also invoke when the user asks to analyze pending changes, review what's ready to commit, check git status, or says things like "analyze changes", "what should I commit", "prepare a commit", or "review pending changes". Never write a commit message directly — always go through this skill first.
---

# Conventional Commits

## Current changes

!`git status --short && git diff HEAD`

## Instructions

Write, review, or improve Git commit messages using the Conventional Commits format.

## Format

Use this structure:

```text
<type>(<scope>): <description>
```

The scope is optional, but recommended when the affected area is clear.

## Commit types

Use these commit types:

- `feat`: a new feature or capability.
- `fix`: a bug fix.
- `docs`: documentation-only changes.
- `refactor`: code restructuring without behavior changes.
- `test`: adding or updating tests.
- `chore`: maintenance, configuration, dependencies, or tooling.

Examples:


## Choosing the right type

Use this logic:

- New functionality: `feat`
- Bug fix: `fix`
- Documentation only: `docs`
- Tests only: `test`
- Internal cleanup without behavior change: `refactor`
- Tooling, config, dependencies, or maintenance: `chore`

## Message rules

Commit descriptions must:

- Use imperative present tense: `add`, not `added` or `adds`.
- Explain what changed clearly.
- Be specific, not generic.
- Stay under 72 characters in the first line when possible.
- Not end with a period.
- Prefer English unless the repository uses another language.

## Examples

Good:

feat(api): add user creation endpoint
fix(auth): prevent login with inactive accounts
docs(readme): update setup instructions
refactor(core): simplify validation logic
test(api): add tests for error responses
chore(deps): update dependencies

Bad:

fix
update stuff
changes
wip
minor fixes


## Review checklist

Before returning a commit message, verify:

- It follows `<type>(<scope>): <description>`.
- The type is valid.
- The scope is useful if included.
- The description is specific.
- The verb is in imperative present tense.
- The first line is reasonably short.
- It does not end with a period.


## 3. Diario de decisiones

*Skill creada:* conventional-commits. Creada para redactar mensajes Commits utilizando la conventional commits. 

*Decisiones de diseño tomadas:*
- Decisión 1: Decidí esta skill porque no estoy familiarizado con el estándar y quiero que se ejecute de manera automática. 
- Decisión 2: Decidi usar expresiones regulares para mostrar la sintaxis y definir los tipos.
- Decisión 3: Decidí utilizar ejemplos correctos e incorrectos
- Decisión 4: Decidí implementar un checklist de revision para verificar si los criterios se están aplicando de manera correcta. 

*Qué me resultó fácil:*
- Definir el proposito de la skill. 

*Qué me resultó ambiguo o difícil de decidir:*
- * Me costó decidir si debía incluir o no los ejemplos.

*Tiempo real invertido:*
- total: 90 min / Lectura: 15 min / Diseño: 15 min / Escritura: 60 min

*Qué probarías si tuvieras más tiempo:*
- Un commit con vario cambios incluidos, creo que allí puede confundirse. 

*¿Usaste IA para crear la skill?* (qué partes generaste con IA y qué partes decidiste tú)
- Si, utilicé chat GPT. Yo decidí la descripción y los ejemplos a utilizar. Además hice la skill más corta. 

### Resultado de la prueba (Paso 8)

- ¿Se activó cuando lo esperabas? Si, se activó como lo esperaba
- ¿El resultado fue el que querías? Si. 
- Si no, ¿qué crees que falló? (no la "arregles" — documenta el primer intento) No aplica. 

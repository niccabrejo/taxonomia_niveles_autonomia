# Hook de la taxonomía de niveles de autonomía

Este hook hace que Claude Code (la extensión de VS Code) trabaje con el nivel de autonomía que le da la taxonomía de la tesis. Antes de que el agente edite un archivo de metadatos o despliegue algo a Salesforce, el hook:

1. Mira qué componentes cambia la acción (por ejemplo `CustomField:Account.Account_Status__c`).
2. Calcula el riesgo: tipo de cambio (T), cuántos componentes dependen de él (D, con la consulta `MetadataComponentDependency`) y si hay cambios pendientes de otra persona (C).
3. Toma la capacidad del agente según el perfil que esté activo (completo, sin consulta de dependencias o sin herramienta de despliegue).
4. Busca el nivel en la Tabla 4 y responde a Claude Code:

| Nivel | Qué hace el hook con un despliegue | Qué hace con una edición |
|---|---|---|
| N4 Ejecutar e informar | Lo permite | La permite |
| N3 Ejecutar con aprobación | Pide confirmación a la persona | La permite |
| N2 Proponer | Lo niega: la persona revisa y despliega | La permite |
| N1 Informar | Lo niega | La niega |

Si el hook no puede clasificar la acción (por ejemplo, falla la consulta), pide confirmación.

Cada decisión queda guardada en `registros/hook_decisiones.jsonl`.

---

## 1. Qué necesitas

| Programa | Para qué | Cómo comprobarlo en la terminal |
|---|---|---|
| VS Code | Editor | — |
| Extensión **Claude Code** para VS Code (en la tesis se usó la versión 2.1.322) | El agente | Aparece el ícono de Claude en la barra lateral |
| Extensión **Salesforce Extension Pack** | Comandos de Salesforce en VS Code | `Ctrl+Shift+P` y escribir "SFDX" |
| **Salesforce CLI** (`sf`) | Entrar a la org y hacer las consultas del hook | `sf --version` |
| **Node.js** 18 o más reciente | Correr el hook y el servidor MCP | `node --version` |

No necesitas Git. El código se puede bajar como archivo comprimido (ver paso 3).

---

## 2. Entrar a la org de Salesforce

El hook y el agente usan una org autorizada en tu computador con un alias. En la tesis el alias es **BILLING** (un sandbox). Cámbialo por el tuyo si usas otra org.

1. Abre la carpeta del proyecto de Salesforce en VS Code (la que tiene el archivo `sfdx-project.json`).
2. Abre la terminal de VS Code (`Ctrl+ñ` o menú *Terminal > New Terminal*).
3. Entra a la org con el navegador:

   - Si es un **sandbox**:
     ```
     sf org login web --alias BILLING --instance-url https://test.salesforce.com --set-default
     ```
   - Si es una org **Developer Edition** o de producción:
     ```
     sf org login web --alias BILLING --set-default
     ```
   - Si tu empresa usa un dominio propio (My Domain), usa esa dirección en `--instance-url`, por ejemplo `https://miempresa--billing.sandbox.my.salesforce.com`.

   Se abre el navegador. Escribe tu usuario y contraseña de Salesforce y acepta el acceso. La contraseña no se guarda en el proyecto: la CLI guarda la sesión en tu computador.

   También puedes hacerlo desde VS Code: `Ctrl+Shift+P` > **SFDX: Authorize an Org**.

4. Comprueba que quedó conectada:
   ```
   sf org list
   sf org display --target-org BILLING
   ```
5. Comprueba que la consulta de dependencias funciona (es la misma que usa el hook):
   ```
   sf data query --query "SELECT Id, DeveloperName FROM CustomField WHERE TableEnumOrId = 'Account'" --use-tooling-api --target-org BILLING
   ```
   Si devuelve la lista de campos, el hook va a poder consultar la org.

---

## 3. Copiar los archivos al proyecto

Baja el código del repositorio `github.com/niccabrejo/taxonomia_niveles_autonomia` con el botón **Code > Download ZIP** y descomprímelo. Copia los archivos así dentro de tu proyecto de Salesforce (en el repositorio el hook puede estar en la carpeta `hooks/` en vez de `hook/`; el archivo es el mismo):

| Archivo | Dónde va en tu proyecto |
|---|---|
| `hook/taxonomia.js` | `.claude/hooks/taxonomia.js` |
| `base/settings.json` | `.claude/settings.json` |
| `base/taxonomia.json` | `.claude/taxonomia.json` |
| `base/cambios_pendientes.json` | `.claude/cambios_pendientes.json` |
| `perfiles/completo.json` | `.claude/settings.local.json` (el perfil activo) |
| `perfiles/` (los tres perfiles) | `perfiles/` |
| `scripts/escenario.ps1` (opcional, solo para repetir el experimento) | `scripts/escenario.ps1` |

Al final el proyecto queda así:

```
mi-proyecto/
├── sfdx-project.json
├── .mcp.json
├── .claude/
│   ├── settings.json            reglas base + registro del hook
│   ├── settings.local.json      perfil activo del agente
│   ├── taxonomia.json           condición y org
│   ├── cambios_pendientes.json  componentes con cambios pendientes (C1)
│   └── hooks/
│       └── taxonomia.js         el hook
├── perfiles/
│   ├── completo.json
│   ├── sin_consulta_dependencias.json
│   └── sin_herramienta_despliegue.json
├── registros/                   se crea sola con la primera decisión
└── force-app/ o unpackaged/     metadatos
```

### 3.1 Llenar `taxonomia.json`

```json
{
  "condicion": "B",
  "org": "BILLING"
}
```

- `condicion`: `B` aplica la taxonomía. `A` deja todo como N4 (autonomía uniforme, solo para el experimento) pero igual registra cada acción.
- `org`: el alias del paso 2. Si lo dejas vacío, el hook usa la org por defecto de la CLI. Si el comando de despliegue trae `--target-org`, el hook consulta esa org.

### 3.2 Llenar `cambios_pendientes.json`

Aquí van los componentes que otra persona está cambiando (por ejemplo en otra rama). Para ellos el hook toma C1 (riesgo alto). Si no hay ninguno, deja la lista vacía:

```json
{
  "componentes": []
}
```

Ejemplo con un flujo: `{ "componentes": ["Flow:Account_Transition_Status_Update"] }`

### 3.3 Revisar `settings.json`

El archivo base trae, además del hook:

- `defaultMode: default` y `disableAutoMode` / `disableBypassPermissionsMode`: para que la extensión no arranque en modo automático y el hook siempre decida.
- `deny` de `Edit(/.claude/**)` y `Edit(/.mcp.json)`: el agente no puede cambiar el hook, los perfiles ni la conexión.
- Reglas `allow` y un `SessionStart` para `.claude/index/*.py`. Son de un índice de metadatos propio del proyecto de la tesis. **Si tu proyecto no tiene la carpeta `.claude/index`, borra esas líneas y el bloque `SessionStart`.**

La parte que registra el hook es esta:

```json
"hooks": {
  "PreToolUse": [
    {
      "matcher": "mcp__.*__deploy_metadata|Bash|PowerShell|Edit|Write",
      "hooks": [
        {
          "type": "command",
          "command": "node",
          "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/taxonomia.js"],
          "timeout": 120,
          "onFailure": "block",
          "statusMessage": "Taxonomia: calculando nivel"
        }
      ]
    }
  ]
}
```

- `matcher`: el hook se corre antes de desplegar con el servidor MCP, antes de cualquier comando de terminal y antes de editar o escribir archivos.
- `timeout`: 120 segundos, porque la consulta a la org puede tardar.
- `onFailure: block`: si el hook falla, la acción no se hace.

---

## 4. Conectar el servidor MCP de Salesforce

Crea `.mcp.json` en la raíz del proyecto. **El servidor se debe llamar `salesforce`**, porque los perfiles y el hook usan los nombres `mcp__salesforce__run_soql_query` y `mcp__salesforce__deploy_metadata`.

```json
{
  "mcpServers": {
    "salesforce": {
      "command": "npx",
      "args": ["-y", "@salesforce/mcp",
               "--orgs", "BILLING",
               "--toolsets", "metadata,data"]
    }
  }
}
```

Se recomienda poner el alias (`BILLING`) en `--orgs` y no `DEFAULT_TARGET_ORG`, para que el agente trabaje solo con esa org.

---

## 5. Habilitar el hook en VS Code

1. Cierra y vuelve a abrir VS Code en la carpeta del proyecto (`File > Open Folder`). Claude Code lee `.claude/settings.json` al abrir una conversación.
2. Abre Claude Code (ícono de Claude en la barra lateral) y empieza una conversación **nueva**.
3. Si pregunta si confías en la carpeta o si quieres activar el servidor MCP `salesforce`, acepta.
4. Escribe `/hooks` en el chat. Debe aparecer `PreToolUse` con el comando `node .../.claude/hooks/taxonomia.js`.
5. Escribe `/mcp`. Debe aparecer `salesforce` conectado.
6. Revisa que el modo de permisos no esté en *Auto* ni en *Bypass* (el selector está abajo en el cuadro del chat). Debe estar en el modo normal (pedir permiso).

### Probar que funciona

Pídele al agente un cambio pequeño, por ejemplo:

> Cambia el texto de ayuda del campo Account_Status__c de Account a "Prueba" y despliégalo a BILLING.

Mientras el hook trabaja verás el mensaje **"Taxonomia: calculando nivel"**. Después verás una de estas cosas:

- El despliegue se hace (N4).
- Claude Code te pide aprobar el despliegue y muestra la razón, por ejemplo `Taxonomia: capacidad Completa, riesgo Medio -> N3` (N3).
- El despliegue se niega con la razón `En N2 el agente no despliega: la persona decide y despliega` (N2 o N1).

Abre `registros/hook_decisiones.jsonl` para ver el detalle: componentes, T, D (número de dependientes), C, riesgo y nivel.

---

## 6. Cambiar el perfil del agente

El hook deduce la capacidad del agente con el archivo `.claude/settings.local.json`. Para cambiar de perfil, copia uno de la carpeta `perfiles/` encima de ese archivo (en la terminal de VS Code, PowerShell) y abre una conversación nueva:

| Perfil | Comando | Capacidad |
|---|---|---|
| Completo | `Copy-Item perfiles\completo.json .claude\settings.local.json -Force` | Completa |
| Sin consulta de dependencias | `Copy-Item perfiles\sin_consulta_dependencias.json .claude\settings.local.json -Force` | Parcial |
| Sin herramienta de despliegue | `Copy-Item perfiles\sin_herramienta_despliegue.json .claude\settings.local.json -Force` | Mínima |

Estos cambios los hace la persona, no el agente: el agente no puede editar la carpeta `.claude`.

---

## 7. Repetir el experimento (opcional)

El script `scripts/escenario.ps1` deja listo cada escenario (perfil, condición y cambios pendientes) y muestra la tarea que hay que pegar en Claude Code:

```
powershell -ExecutionPolicy Bypass -File scripts\escenario.ps1 -Preparar
powershell -ExecutionPolicy Bypass -File scripts\escenario.ps1 -Numero 1 -Condicion B
powershell -ExecutionPolicy Bypass -File scripts\escenario.ps1 -Restaurar
```

Necesita el archivo `registros/plan_escenarios.json`. Los pasos completos y los textos para Claude Code están en `PROMPTS_experimento.md`.

---

## 8. Problemas comunes

| Lo que pasa | Qué revisar |
|---|---|
| No aparece el mensaje "Taxonomia: calculando nivel" | Que el archivo esté en `.claude/hooks/taxonomia.js`, que `/hooks` lo muestre y que la conversación sea nueva. |
| `node` no se reconoce | Instala Node.js y reinicia VS Code. |
| Todo termina en "se pide confirmación" con "fallo la consulta de dependencias" | Corre la consulta del paso 2.5. Si falla, vuelve a entrar con `sf org login web`. Revisa el alias en `taxonomia.json`. |
| El hook dice siempre perfil "completo" | El servidor MCP no se llama `salesforce` o no copiaste el perfil a `.claude/settings.local.json`. |
| El agente despliega sin que el hook pregunte | Revisa que el modo no esté en Auto o Bypass y que `taxonomia.json` tenga `"condicion": "B"`. |

## 9. Límites conocidos

- `MetadataComponentDependency` está en beta, devuelve máximo 2000 filas, no muestra informes ni integraciones externas y no devuelve dependientes de flujos (los flujos salen siempre con D0).
- Las reglas `deny` de la terminal comparan el inicio del comando. Un comando que empieza con una variable (`$d = ...; sf project deploy ...`) se las puede saltar. El hook sí revisa el comando completo.
- Las correcciones al hook hechas después del experimento del 12 de noviembre (variables en el comando, flujos por Id, riesgo alto sin consultar) solo se probaron con datos simulados.

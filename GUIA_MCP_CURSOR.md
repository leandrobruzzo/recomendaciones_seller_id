# Guía Completa: Conectar MCP a Cursor

## ¿Qué es MCP?

Model Context Protocol (MCP) es un protocolo estándar creado por Anthropic que permite a las aplicaciones proporcionar contexto a los Large Language Models (LLMs) de manera segura y controlada. Los servidores MCP pueden proporcionar:

- **Recursos**: Datos y contenido que el modelo puede leer
- **Herramientas**: Funciones que el modelo puede ejecutar
- **Prompts**: Plantillas predefinidas para interacciones

---

## Paso a Paso para Conectar MCP a Cursor

### Paso 1: Verificar Requisitos Previos

Antes de comenzar, asegúrate de tener:

1. **Cursor instalado** (versión reciente)
2. **Node.js instalado** (versión 18 o superior)
   ```bash
   node --version
   ```
3. **Python instalado** (si vas a usar servidores MCP en Python)
   ```bash
   python --version
   ```

### Paso 2: Localizar el Archivo de Configuración de Cursor

El archivo de configuración MCP de Cursor se encuentra en:

**En Linux/Mac:**
```
~/.cursor/config/mcp.json
```

**En Windows:**
```
%APPDATA%\Cursor\config\mcp.json
```

Si el archivo no existe, créalo manualmente.

### Paso 3: Crear el Archivo de Configuración MCP

Crea o edita el archivo `mcp.json` con la siguiente estructura básica:

```json
{
  "mcpServers": {
    "nombre-del-servidor": {
      "command": "comando-para-ejecutar",
      "args": ["argumentos", "del", "comando"],
      "env": {
        "VARIABLE_ENV": "valor"
      }
    }
  }
}
```

### Paso 4: Configurar un Servidor MCP

Aquí te muestro ejemplos de servidores MCP populares:

#### Ejemplo 1: Servidor de Sistema de Archivos

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/ruta/a/tu/directorio"
      ]
    }
  }
}
```

#### Ejemplo 2: Servidor de GitHub

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-github"
      ],
      "env": {
        "GITHUB_TOKEN": "tu_token_aqui"
      }
    }
  }
}
```

#### Ejemplo 3: Servidor de Google Drive

```json
{
  "mcpServers": {
    "gdrive": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-gdrive"
      ]
    }
  }
}
```

#### Ejemplo 4: Servidor PostgreSQL

```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://usuario:contraseña@localhost/basededatos"
      ]
    }
  }
}
```

#### Ejemplo 5: Servidor de Búsqueda Web (Brave)

```json
{
  "mcpServers": {
    "brave-search": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-brave-search"
      ],
      "env": {
        "BRAVE_API_KEY": "tu_api_key_aqui"
      }
    }
  }
}
```

### Paso 5: Configuración Múltiple (Varios Servidores)

Puedes tener varios servidores MCP configurados simultáneamente:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/workspace"
      ]
    },
    "github": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-github"
      ],
      "env": {
        "GITHUB_TOKEN": "ghp_tuTokenAqui"
      }
    },
    "postgres": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://localhost/mydb"
      ]
    }
  }
}
```

### Paso 6: Reiniciar Cursor

Después de crear o modificar el archivo `mcp.json`:

1. **Cierra completamente Cursor** (no solo la ventana, sino la aplicación)
2. **Vuelve a abrir Cursor**
3. Los servidores MCP se iniciarán automáticamente

### Paso 7: Verificar la Conexión

Para verificar que los servidores MCP están conectados:

1. Abre un chat en Cursor (Cmd+L o Ctrl+L)
2. Los servidores MCP aparecerán como herramientas disponibles
3. Puedes mencionar recursos con el símbolo `@`
4. Los recursos de MCP estarán disponibles en el mencionador

### Paso 8: Probar el Servidor MCP

Haz una pregunta que requiera usar el servidor MCP:

**Ejemplo con filesystem:**
```
"Lista los archivos en el directorio que configuraste"
```

**Ejemplo con GitHub:**
```
"Muéstrame los últimos issues de mi repositorio"
```

**Ejemplo con PostgreSQL:**
```
"¿Qué tablas hay en mi base de datos?"
```

---

## Crear Tu Propio Servidor MCP

### Servidor MCP en Python

```python
#!/usr/bin/env python3
import asyncio
import json
from mcp.server import Server
from mcp.server.stdio import stdio_server

server = Server("mi-servidor-custom")

@server.list_resources()
async def list_resources():
    return [
        {
            "uri": "custom://mi-recurso",
            "name": "Mi Recurso",
            "mimeType": "text/plain"
        }
    ]

@server.read_resource()
async def read_resource(uri: str):
    if uri == "custom://mi-recurso":
        return "Contenido de mi recurso"
    raise ValueError(f"Recurso no encontrado: {uri}")

async def main():
    async with stdio_server() as (read_stream, write_stream):
        await server.run(
            read_stream,
            write_stream,
            server.create_initialization_options()
        )

if __name__ == "__main__":
    asyncio.run(main())
```

**Configuración en mcp.json:**
```json
{
  "mcpServers": {
    "mi-servidor": {
      "command": "python",
      "args": ["/ruta/a/mi_servidor.py"]
    }
  }
}
```

### Servidor MCP en Node.js

```javascript
#!/usr/bin/env node
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

const server = new Server({
  name: "mi-servidor-custom",
  version: "1.0.0"
});

server.setRequestHandler("resources/list", async () => {
  return {
    resources: [
      {
        uri: "custom://mi-recurso",
        name: "Mi Recurso",
        mimeType: "text/plain"
      }
    ]
  };
});

server.setRequestHandler("resources/read", async (request) => {
  if (request.params.uri === "custom://mi-recurso") {
    return {
      contents: [{
        uri: request.params.uri,
        mimeType: "text/plain",
        text: "Contenido de mi recurso"
      }]
    };
  }
  throw new Error(`Recurso no encontrado: ${request.params.uri}`);
});

const transport = new StdioServerTransport();
await server.connect(transport);
```

---

## Solución de Problemas Comunes

### Problema 1: El servidor MCP no se conecta

**Solución:**
- Verifica que el archivo `mcp.json` tenga formato JSON válido
- Asegúrate de que el comando sea ejecutable
- Revisa los logs de Cursor: `Help > Toggle Developer Tools > Console`

### Problema 2: Variables de entorno no funcionan

**Solución:**
```json
{
  "mcpServers": {
    "mi-servidor": {
      "command": "comando",
      "args": ["arg1"],
      "env": {
        "API_KEY": "valor-directo-no-variable"
      }
    }
  }
}
```

### Problema 3: Ruta no encontrada

**Solución:**
- Usa rutas absolutas en lugar de relativas
- En Windows, usa barras invertidas dobles `\\` o barras normales `/`

### Problema 4: Permisos denegados

**Solución en Linux/Mac:**
```bash
chmod +x /ruta/al/servidor.py
```

---

## Servidores MCP Oficiales Disponibles

| Servidor | Descripción | NPM Package |
|----------|-------------|-------------|
| **Filesystem** | Acceso a archivos locales | `@modelcontextprotocol/server-filesystem` |
| **GitHub** | Integración con GitHub | `@modelcontextprotocol/server-github` |
| **GitLab** | Integración con GitLab | `@modelcontextprotocol/server-gitlab` |
| **Google Drive** | Acceso a Google Drive | `@modelcontextprotocol/server-gdrive` |
| **Google Maps** | Búsquedas en Google Maps | `@modelcontextprotocol/server-google-maps` |
| **PostgreSQL** | Consultas a PostgreSQL | `@modelcontextprotocol/server-postgres` |
| **Puppeteer** | Automatización web | `@modelcontextprotocol/server-puppeteer` |
| **Slack** | Integración con Slack | `@modelcontextprotocol/server-slack` |
| **Brave Search** | Búsqueda web | `@modelcontextprotocol/server-brave-search` |
| **Memory** | Sistema de memoria | `@modelcontextprotocol/server-memory` |

---

## Recursos Adicionales

- **Documentación oficial de MCP**: https://modelcontextprotocol.io/
- **Repositorio de GitHub**: https://github.com/modelcontextprotocol
- **Ejemplos de servidores**: https://github.com/modelcontextprotocol/servers
- **Especificación del protocolo**: https://spec.modelcontextprotocol.io/

---

## Conclusión

¡Ahora tienes todo lo necesario para conectar servidores MCP a Cursor! Los MCPs te permiten extender las capacidades de Cursor conectándolo a bases de datos, APIs, sistemas de archivos y mucho más.

**Recuerda:**
1. Crear/editar `~/.cursor/config/mcp.json`
2. Agregar la configuración del servidor
3. Reiniciar Cursor completamente
4. Verificar que el servidor aparezca en el chat

¡Buena suerte con tu configuración MCP!

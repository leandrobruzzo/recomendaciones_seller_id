# 📋 Casos de Uso Prácticos de MCP en Cursor

## 1. 📁 Servidor de Archivos Local

### Caso de uso
Permitir a Cursor acceder y leer archivos de tu proyecto o directorio específico.

### Configuración
```json
{
  "mcpServers": {
    "proyecto": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/workspace"
      ]
    }
  }
}
```

### Ejemplos de uso en chat
```
"Lee el archivo package.json y explícame las dependencias"
"Busca todos los archivos .py en el directorio"
"Muéstrame el contenido de /workspace/src/main.js"
"¿Qué archivos han sido modificados recientemente?"
```

---

## 2. 🐙 GitHub Integration

### Caso de uso
Consultar issues, pull requests, commits y más de tus repositorios.

### Preparación
1. Crea un token en: https://github.com/settings/tokens
2. Permisos necesarios: `repo`, `read:org`

### Configuración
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
        "GITHUB_TOKEN": "ghp_1234567890abcdefghijklmnopqrstuvwxyz"
      }
    }
  }
}
```

### Ejemplos de uso en chat
```
"Muéstrame los últimos 5 issues abiertos en mi repositorio"
"¿Cuáles son los PRs pendientes de revisión?"
"Busca todos los commits del último mes"
"Crea un issue nuevo con título 'Bug en login'"
```

---

## 3. 🗄️ PostgreSQL Database

### Caso de uso
Consultar esquemas, tablas, ejecutar queries y analizar bases de datos.

### Configuración
```json
{
  "mcpServers": {
    "database": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://usuario:password@localhost:5432/mi_base_datos"
      ]
    }
  }
}
```

### Ejemplos de uso en chat
```
"¿Qué tablas hay en la base de datos?"
"Muéstrame el esquema de la tabla users"
"Ejecuta: SELECT * FROM users WHERE active = true LIMIT 10"
"¿Cuántos registros hay en cada tabla?"
"Genera un diagrama ER de la base de datos"
```

---

## 4. 🔍 Búsqueda Web (Brave Search)

### Caso de uso
Buscar información actualizada en internet mientras codeas.

### Preparación
1. Obtén API key en: https://brave.com/search/api/

### Configuración
```json
{
  "mcpServers": {
    "web-search": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-brave-search"
      ],
      "env": {
        "BRAVE_API_KEY": "BSA1234567890abcdefghijklmnopqrstuvwxyz"
      }
    }
  }
}
```

### Ejemplos de uso en chat
```
"Busca la documentación oficial de React 18"
"¿Cuál es la última versión de Python?"
"Encuentra ejemplos de uso de async/await en JavaScript"
"Busca noticias sobre vulnerabilidades de seguridad en Node.js"
```

---

## 5. 🤖 Automatización Web (Puppeteer)

### Caso de uso
Scraping web, testing, capturas de pantalla, automatización de navegador.

### Configuración
```json
{
  "mcpServers": {
    "browser": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-puppeteer"
      ]
    }
  }
}
```

### Ejemplos de uso en chat
```
"Toma una captura de pantalla de https://example.com"
"Extrae todos los enlaces de la página de inicio de Wikipedia"
"Navega a mi app y verifica que el botón de login existe"
"Haz click en el botón 'Registrarse' y llena el formulario"
```

---

## 6. 💾 Sistema de Memoria

### Caso de uso
Guardar y recuperar información entre sesiones de chat.

### Configuración
```json
{
  "mcpServers": {
    "memory": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-memory"
      ]
    }
  }
}
```

### Ejemplos de uso en chat
```
"Recuerda que mi API key de producción es XYZ123"
"¿Qué preferencias tengo guardadas?"
"Guarda que mi puerto preferido para desarrollo es 3000"
"Olvida mi API key anterior"
```

---

## 7. 💬 Integración con Slack

### Caso de uso
Leer y enviar mensajes, consultar canales y usuarios.

### Preparación
1. Crea una app en: https://api.slack.com/apps
2. Obtén el token del bot

### Configuración
```json
{
  "mcpServers": {
    "slack": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-slack"
      ],
      "env": {
        "SLACK_BOT_TOKEN": "xoxb-1234567890-1234567890123-abcdefghijklmnopqrstuvwx",
        "SLACK_TEAM_ID": "T1234567890"
      }
    }
  }
}
```

### Ejemplos de uso en chat
```
"Envía un mensaje al canal #general: 'Deploy completado'"
"¿Qué mensajes hay en #dev-team hoy?"
"Lista todos los canales disponibles"
"Busca mensajes que mencionen 'bug' en el último mes"
```

---

## 8. 🗺️ Google Maps

### Caso de uso
Geocodificación, búsqueda de lugares, direcciones.

### Preparación
1. Obtén API key en: https://console.cloud.google.com/

### Configuración
```json
{
  "mcpServers": {
    "maps": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-google-maps"
      ],
      "env": {
        "GOOGLE_MAPS_API_KEY": "AIzaSyABcDeFgHiJkLmNoPqRsTuVwXyZ1234567"
      }
    }
  }
}
```

### Ejemplos de uso en chat
```
"¿Cuáles son las coordenadas de Times Square, NYC?"
"Busca restaurantes cerca de 'Statue of Liberty'"
"¿Qué distancia hay entre San Francisco y Los Angeles?"
"Dame direcciones de mi ubicación a Central Park"
```

---

## 9. 🔧 Configuración Múltiple (Combo Power)

### Caso de uso
Combinar varios servidores para máxima productividad.

### Configuración
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/workspace"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "ghp_tuToken"
      }
    },
    "database": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://localhost/mydb"
      ]
    },
    "web-search": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-brave-search"],
      "env": {
        "BRAVE_API_KEY": "tuApiKey"
      }
    },
    "memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-memory"]
    }
  }
}
```

### Ejemplos de uso combinado
```
"Lee mi archivo config.json, busca la mejor práctica para esa
configuración en internet, y guarda la recomendación en memoria"

"Consulta la tabla users en la base de datos, busca issues en GitHub
relacionados con autenticación, y resume lo que encontraste"

"Revisa el archivo package.json, compara con los últimos commits en GitHub,
y recomienda qué dependencias debería actualizar"
```

---

## 10. 🎯 Servidor MCP Personalizado

### Caso de uso
Crear tu propio servidor para necesidades específicas.

### Ejemplo: Servidor de API Interna

**Archivo: `mi-api-server.js`**
```javascript
#!/usr/bin/env node
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

const server = new Server({
  name: "mi-api-interna",
  version: "1.0.0"
});

// Listar recursos disponibles
server.setRequestHandler("resources/list", async () => {
  return {
    resources: [
      {
        uri: "api://ventas",
        name: "Reporte de Ventas",
        mimeType: "application/json"
      },
      {
        uri: "api://inventario",
        name: "Stock Actual",
        mimeType: "application/json"
      }
    ]
  };
});

// Leer un recurso específico
server.setRequestHandler("resources/read", async (request) => {
  const uri = request.params.uri;
  
  if (uri === "api://ventas") {
    // Llamada a tu API interna
    const response = await fetch("https://tu-api.com/ventas");
    const data = await response.json();
    
    return {
      contents: [{
        uri: uri,
        mimeType: "application/json",
        text: JSON.stringify(data, null, 2)
      }]
    };
  }
  
  throw new Error(`Recurso no encontrado: ${uri}`);
});

// Conectar servidor
const transport = new StdioServerTransport();
await server.connect(transport);
```

### Configuración
```json
{
  "mcpServers": {
    "mi-api": {
      "command": "node",
      "args": ["/ruta/completa/a/mi-api-server.js"]
    }
  }
}
```

### Ejemplos de uso en chat
```
"Muéstrame el reporte de ventas"
"¿Cuál es el stock actual?"
"Compara las ventas de este mes con el anterior"
```

---

## 💡 Tips para Usar MCPs Efectivamente

### 1. Sé específico en tus preguntas
❌ Malo: "Revisa el código"
✅ Bueno: "Lee el archivo auth.js y encuentra posibles vulnerabilidades de seguridad"

### 2. Combina múltiples fuentes
```
"Lee el archivo README.md, búscame documentación actualizada sobre ese
framework en internet, y compara con el código en src/main.js"
```

### 3. Usa memoria para contexto persistente
```
"Recuerda que estamos usando Node.js 18 y PostgreSQL 15"
"Guarda que mi convención de nombres es camelCase para funciones"
```

### 4. Automatiza tareas repetitivas
```
"Cada vez que actualice package.json, verifica en GitHub si hay
issues relacionados con las dependencias actualizadas"
```

### 5. Verifica antes de ejecutar
Siempre revisa las sugerencias de código antes de ejecutarlas, especialmente si involucran:
- Modificación de bases de datos
- Llamadas a APIs externas
- Cambios en archivos importantes

---

## 🔒 Seguridad y Mejores Prácticas

### ✅ Hacer
- Usar variables de entorno para secretos
- Limitar permisos de filesystem a directorios específicos
- Revisar logs regularmente
- Mantener tokens y API keys seguros
- Usar tokens con permisos mínimos necesarios

### ❌ No hacer
- Commitear el archivo `mcp.json` con secretos
- Dar acceso filesystem a directorios del sistema
- Compartir tu configuración con tokens reales
- Usar tokens con permisos de admin innecesarios

### Ejemplo seguro
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/workspace/proyecto-especifico"
      ]
    }
  }
}
```

---

## 📚 Recursos Adicionales

- **MCP Documentation**: https://modelcontextprotocol.io
- **SDK GitHub**: https://github.com/modelcontextprotocol
- **Community Servers**: https://github.com/modelcontextprotocol/servers
- **Discord Community**: Busca en la comunidad de Anthropic

---

¡Experimenta con diferentes combinaciones y encuentra el flujo de trabajo perfecto para ti! 🚀

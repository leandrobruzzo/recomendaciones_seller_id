# 🚀 Guía Completa para Conectar MCP a Cursor

¡Bienvenido! Esta es tu guía completa para conectar y usar Model Context Protocol (MCP) en Cursor.

## 📚 Documentación Disponible

### 1️⃣ [INICIO_RAPIDO_MCP.md](./INICIO_RAPIDO_MCP.md) ⚡
**¡Empieza aquí!** Configuración en 3 pasos para tener tu primer servidor MCP funcionando en minutos.

- ✅ Configuración básica
- ✅ Verificación rápida
- ✅ Solución de problemas comunes

---

### 2️⃣ [GUIA_MCP_CURSOR.md](./GUIA_MCP_CURSOR.md) 📖
Guía completa con todo lo que necesitas saber sobre MCP en Cursor.

**Incluye:**
- 🔍 ¿Qué es MCP?
- 📝 Paso a paso detallado
- 🛠️ Configuración de múltiples servidores
- 🐍 Crear servidores en Python
- 💻 Crear servidores en Node.js
- 🔧 Solución de problemas avanzados
- 📋 Lista completa de servidores oficiales

---

### 3️⃣ [CASOS_USO_MCP.md](./CASOS_USO_MCP.md) 💡
Ejemplos prácticos y casos de uso reales.

**Incluye 10 casos de uso:**
1. 📁 Sistema de archivos local
2. 🐙 GitHub Integration
3. 🗄️ PostgreSQL Database
4. 🔍 Búsqueda Web (Brave)
5. 🤖 Automatización Web (Puppeteer)
6. 💾 Sistema de Memoria
7. 💬 Slack Integration
8. 🗺️ Google Maps
9. 🔧 Configuración múltiple
10. 🎯 Servidor personalizado

---

### 4️⃣ [ejemplo_mcp_config.json](./ejemplo_mcp_config.json) 📄
Archivo de configuración listo para copiar y pegar.

- Incluye ejemplos de filesystem, GitHub y Brave Search
- Solo necesitas reemplazar tokens y rutas

---

## 🎯 ¿Por dónde empezar?

```
┌─────────────────────────────────────────┐
│  ¿Es tu primera vez con MCP?            │
│                                          │
│  ┌─────────────────────────────────┐   │
│  │  1. Lee INICIO_RAPIDO_MCP.md    │   │
│  │  2. Configura en ~/.cursor/     │   │
│  │  3. Reinicia Cursor             │   │
│  │  4. ¡Pruébalo!                  │   │
│  └─────────────────────────────────┘   │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│  ¿Ya tienes MCP configurado?            │
│                                          │
│  ┌─────────────────────────────────┐   │
│  │  • Lee CASOS_USO_MCP.md         │   │
│  │  • Aprende trucos avanzados     │   │
│  │  • Combina múltiples servidores │   │
│  └─────────────────────────────────┘   │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│  ¿Quieres crear tu propio servidor?     │
│                                          │
│  ┌─────────────────────────────────┐   │
│  │  • Lee GUIA_MCP_CURSOR.md       │   │
│  │  • Sección "Crear Tu Propio     │   │
│  │    Servidor MCP"                │   │
│  └─────────────────────────────────┘   │
└─────────────────────────────────────────┘
```

---

## ⚡ Configuración Rápida (Copiar y Pegar)

### Paso 1: Crear archivo de configuración

**Linux/Mac:**
```bash
mkdir -p ~/.cursor/config
nano ~/.cursor/config/mcp.json
```

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force -Path "$env:APPDATA\Cursor\config"
notepad "$env:APPDATA\Cursor\config\mcp.json"
```

### Paso 2: Pegar esta configuración básica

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
    }
  }
}
```

### Paso 3: Reiniciar Cursor

1. Cierra Cursor completamente
2. Abre Cursor de nuevo
3. Abre el chat (Cmd+L / Ctrl+L)
4. Pregunta: "Lista los archivos del directorio"

¡Si ves los archivos, funciona! 🎉

---

## 🔥 Servidores MCP Populares

| Servidor | Para qué sirve | Dificultad | Requiere API Key |
|----------|----------------|------------|------------------|
| **Filesystem** | Leer archivos locales | 🟢 Fácil | No |
| **GitHub** | Gestionar repos | 🟡 Media | Sí |
| **PostgreSQL** | Consultar BD | 🟡 Media | No* |
| **Brave Search** | Buscar en web | 🟢 Fácil | Sí |
| **Puppeteer** | Automatizar browser | 🔴 Difícil | No |
| **Memory** | Guardar contexto | 🟢 Fácil | No |
| **Slack** | Mensajería | 🟡 Media | Sí |
| **Google Maps** | Geolocalización | 🟢 Fácil | Sí |

*Necesitas una base de datos PostgreSQL instalada

---

## 🛠️ Comandos Útiles

### Ver tu configuración actual
```bash
# Linux/Mac
cat ~/.cursor/config/mcp.json

# Windows
type %APPDATA%\Cursor\config\mcp.json
```

### Validar JSON
```bash
# Con Node.js
node -e "console.log(JSON.parse(require('fs').readFileSync('archivo.json')))"

# Online
# Visita: https://jsonlint.com/
```

### Ver logs de MCP en Cursor
1. `Help` → `Toggle Developer Tools`
2. Pestaña `Console`
3. Busca mensajes con "MCP"

---

## ❗ Problemas Comunes

### "No veo el servidor MCP"
✅ **Solución:**
1. Verifica que el JSON sea válido
2. Reinicia Cursor **completamente**
3. Revisa los logs (Developer Tools)

### "Error: command not found"
✅ **Solución:**
1. Instala Node.js: https://nodejs.org/
2. Verifica: `node --version` y `npm --version`
3. Reinicia tu terminal/Cursor

### "Permission denied"
✅ **Solución (Linux/Mac):**
```bash
chmod +x /ruta/al/script
```

### "Variables de entorno no funcionan"
✅ **Solución:**
No uses `$VAR` o `%VAR%`. Pon el valor directo:
```json
"env": {
  "API_KEY": "valor-real-aqui"
}
```

---

## 🎓 Recursos de Aprendizaje

### Documentación Oficial
- **MCP Website**: https://modelcontextprotocol.io/
- **Specification**: https://spec.modelcontextprotocol.io/
- **GitHub Repos**: https://github.com/modelcontextprotocol

### Tutoriales y Ejemplos
- **Official Servers**: https://github.com/modelcontextprotocol/servers
- **Python SDK**: https://github.com/modelcontextprotocol/python-sdk
- **TypeScript SDK**: https://github.com/modelcontextprotocol/typescript-sdk

### Comunidad
- **Anthropic Discord**: Busca el canal de MCP
- **GitHub Discussions**: En los repos oficiales
- **Stack Overflow**: Tag `model-context-protocol`

---

## 🔒 Seguridad

### ⚠️ NUNCA hagas esto:
- ❌ Commitear `mcp.json` con tokens reales
- ❌ Compartir tu configuración con API keys
- ❌ Dar acceso filesystem a `/` o directorios del sistema
- ❌ Usar tokens con permisos de admin innecesarios

### ✅ SIEMPRE haz esto:
- ✅ Usa `.gitignore` para excluir configs con secretos
- ✅ Limita permisos de filesystem a directorios específicos
- ✅ Usa tokens con permisos mínimos necesarios
- ✅ Revisa logs regularmente
- ✅ Rota tus API keys periódicamente

### Ejemplo de .gitignore
```
# MCP Configuration (contiene secretos)
.cursor/config/mcp.json
mcp.json
**/mcp.json
```

---

## 💬 Ejemplos de Preguntas para el Chat

### Con Filesystem
```
"Lee el archivo package.json y explícame las dependencias"
"¿Qué archivos .js hay en src/?"
"Busca TODOs en todos los archivos Python"
```

### Con GitHub
```
"Muéstrame los últimos 5 issues"
"¿Qué PRs están pendientes de merge?"
"Busca commits que mencionen 'bug'"
```

### Con PostgreSQL
```
"Lista todas las tablas"
"Describe el esquema de la tabla users"
"¿Cuántos usuarios activos hay?"
```

### Combinando servidores
```
"Lee config.json, busca en internet mejores prácticas para esa 
configuración, y guarda las recomendaciones en memoria"
```

---

## 🎯 Próximos Pasos

1. ✅ Configura tu primer servidor MCP
2. ✅ Prueba los comandos básicos
3. ✅ Lee los casos de uso en `CASOS_USO_MCP.md`
4. ✅ Experimenta con múltiples servidores
5. ✅ Crea tu propio servidor personalizado

---

## 📞 ¿Necesitas Ayuda?

Si tienes problemas:
1. 📖 Revisa la sección de problemas comunes
2. 🔍 Busca en GitHub Issues de MCP
3. 💬 Pregunta en la comunidad de Discord
4. 📝 Abre un issue en el repositorio oficial

---

## 📜 Licencia y Créditos

- **MCP**: Creado por Anthropic
- **Esta guía**: Creada para ayudarte a comenzar con MCP en Cursor
- **Contribuciones**: ¡Bienvenidas! Mejora esta guía según tu experiencia

---

<div align="center">

### ¡Feliz coding con MCP! 🚀

**¿Listo para comenzar?**

[⚡ Inicio Rápido](./INICIO_RAPIDO_MCP.md) | [📖 Guía Completa](./GUIA_MCP_CURSOR.md) | [💡 Casos de Uso](./CASOS_USO_MCP.md)

</div>

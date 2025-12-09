# 🚀 Inicio Rápido MCP en Cursor

## En 3 Pasos

### 1️⃣ Localiza el archivo de configuración

**Linux/Mac:**
```bash
~/.cursor/config/mcp.json
```

**Windows:**
```
%APPDATA%\Cursor\config\mcp.json
```

Si no existe, créalo.

---

### 2️⃣ Copia esta configuración básica

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/tu/directorio/aqui"
      ]
    }
  }
}
```

**¡Cambia `/tu/directorio/aqui` por la ruta real!**

---

### 3️⃣ Reinicia Cursor

1. Cierra **completamente** Cursor
2. Ábrelo de nuevo
3. ¡Listo! El servidor MCP estará activo

---

## Verificar que funciona

En el chat de Cursor (Cmd+L / Ctrl+L), pregunta:

```
"Lista los archivos del directorio que configuré"
```

Si funciona, ¡ya tienes MCP conectado! 🎉

---

## Agregar más servidores

### GitHub
```json
"github": {
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-github"],
  "env": {
    "GITHUB_TOKEN": "ghp_tuTokenAqui"
  }
}
```

### PostgreSQL
```json
"postgres": {
  "command": "npx",
  "args": [
    "-y",
    "@modelcontextprotocol/server-postgres",
    "postgresql://user:pass@localhost/dbname"
  ]
}
```

### Búsqueda Web (Brave)
```json
"brave-search": {
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-brave-search"],
  "env": {
    "BRAVE_API_KEY": "tu_api_key"
  }
}
```

---

## Comandos útiles

### Ver configuración actual
```bash
# Linux/Mac
cat ~/.cursor/config/mcp.json

# Windows
type %APPDATA%\Cursor\config\mcp.json
```

### Crear directorio de config si no existe
```bash
# Linux/Mac
mkdir -p ~/.cursor/config

# Windows
mkdir %APPDATA%\Cursor\config
```

### Validar JSON
```bash
# Con Node.js
node -e "console.log(JSON.parse(require('fs').readFileSync('~/.cursor/config/mcp.json')))"

# Online: https://jsonlint.com/
```

---

## Problemas comunes

| Problema | Solución |
|----------|----------|
| No aparece el servidor | Reinicia Cursor **completamente** |
| Error de JSON | Valida tu JSON en jsonlint.com |
| Permisos denegados | Verifica que la ruta sea accesible |
| Variables de entorno | No uses `$VAR`, pon el valor directo |

---

## Ver logs de MCP

1. En Cursor: `Help` → `Toggle Developer Tools`
2. Ve a la pestaña `Console`
3. Busca mensajes de "MCP" o errores

---

## Siguiente paso

Lee la guía completa en `GUIA_MCP_CURSOR.md` para:
- Crear servidores personalizados
- Configurar múltiples servidores
- Solucionar problemas avanzados
- Ver todos los servidores disponibles

---

¡Happy coding! 🎉

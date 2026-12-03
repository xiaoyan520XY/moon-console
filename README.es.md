# 🌙 Moon Console · 月宫总台

[English](README.md) · [简体中文](README.zh-CN.md) · **Español**

> **Descarga y listo.** Tu Gmail y Google Classroom en una sola ventana de escritorio.

**Versión 1.0 · 2026-11-30** · Creado por **Yankai Wu · Xiaoyanjs** · Hecho con **Cherry Studio** · Modelo **DeepSeek V4.1F**

<p align="center">
  <img src="logo.png" width="120" alt="Moon Console">
</p>

---

## Descarga

| Plataforma | Archivo | Tamaño |
|---|---|---|
| macOS (Apple Silicon / serie M) | **MoonConsole-1.0-macOS-arm64.zip** | 37 MB |
| Windows (64 bits) | **MoonConsole-1.0-Windows-x64.zip** | 32 MB |
| Chromebook (contenedor Linux de ChromeOS) | **MoonConsole-1.0-Chromebook.zip** | 83 MB |

👉 **Entra en [Releases](../../releases) → última versión → descarga el zip de tu plataforma.**
(Los paquetes son grandes y no se guardan en el historial de git.)

Necesitas tener instalado **Microsoft Edge** o **Google Chrome** (basta con uno). El entorno de ejecución de Node ya viene incluido.

## Instalación

### macOS
1. Descomprime y ejecuta **`安装.command`** (doble clic; si macOS lo bloquea, clic derecho → Abrir)
2. Abre «月宫总台» desde `~/Applications`
3. En el primer arranque macOS pide permiso de calendario: elige **Permitir acceso completo** si quieres usar el módulo de calendario

### Windows
1. Descomprime y haz doble clic en **`Install.bat`**
2. Haz doble clic en el acceso directo «月宫总台» del escritorio
3. Si no arranca, ejecuta **`诊断.bat`** (diagnóstico): te dirá exactamente qué falta

### Chromebook
```bash
# Ajustes → Información de ChromeOS → Desarrolladores → activar entorno de desarrollo Linux
cd ~/Downloads/MoonConsole
bash install.sh
bash start-demo.sh      # primero prueba la interfaz, sin cuenta
bash start-real.sh      # conecta tu propia cuenta (requiere: sudo apt install chromium)
```

## Primer uso

1. Arriba a la derecha **⚙ → Cuenta**: elige navegador (Edge / Chrome) → **Entrar / cambiar** → inicia sesión con **tu propia** cuenta de Google
2. **⚙ → Modelo**: elige proveedor (DeepSeek / OpenAI / Claude / Gemini / Qwen / Zhipu / SiliconFlow / OpenRouter / Ollama local), pega tu API Key y pulsa **Probar**
3. Vuelve a la vista principal y pulsa ↻

## Qué hace

| Módulo | Funciones |
|---|---|
| 📮 **Correo** | Recibidos / no leídos / destacados / enviados, búsqueda, lectura, responder y reenviar, marcar todo como leído |
| 🎓 **Classroom** | Curso → tareas → detalle, tres niveles; lee el texto de los adjuntos sin salir |
| 📋 **Pendientes** | Trabajo sin entregar agrupado por fecha, copiar como lista |
| 🗓 **Calendario** | Vistas de año / mes / semana / día + agenda; escribe las fechas de entrega en Calendario de Apple |
| 💬 **Preguntar** | Chat de IA independiente, puede adjuntar una tarea como contexto |
| ✨ **Guía de estudio** | Lee los adjuntos y redacta una guía con enfoque (no copiable) |
| 🌐 **Tres idiomas** | 中文 / English / Español, incluidos formatos de fecha y prompts de IA |
| 🔤 **Traducción automática** | Traduce correos y tareas al idioma de la interfaz |
| 🎨 **Personalización** | Claro / oscuro / sistema, 6 colores de acento + selector, tamaño de texto, densidad |

## Privacidad

- **No recopila nada.** Todos los datos se quedan en tu equipo.
- **No incluye ninguna cuenta.** Sin correo, contraseña ni datos de calendario.
- **Tu clave, tu archivo.** Solo se guarda en `~/.cherry-edge/manager/.state/settings.json` (permisos 600).
- El navegador usa un **perfil de automatización aislado**: tu navegación diaria no se toca.

## Diferencias por plataforma

| Función | macOS | Windows | Chromebook |
|---|---|---|---|
| Ventana nativa | ✅ | ventana de app del navegador | pestaña del navegador |
| Calendario de Apple (lectura/escritura) | ✅ | ❌ | ❌ |
| Extraer texto de PDF / docx | ✅ | ❌ | ❌ |
| Actualización con un clic | ✅ | reemplazo manual | reemplazo manual |
| Modo silencioso (navegador oculto) | ✅ | ❌ | ❌ |
| Modo demo (sin cuenta) | ✅ | ✅ | ✅ |

## Comentarios

Abre un Issue e incluye: versión del sistema y la salida de `诊断.bat` (Windows) o `/tmp/moon-console.log` (macOS).

## Licencia

Uso gratuito. **El código fuente no es público.** Consulta [LICENSE.txt](LICENSE.txt).
Copyright © 2026 Yankai Wu, Xiaoyanjs. No se permite la ingeniería inversa, la redistribución ni el uso comercial.

# PixelForge — Galería Web con Protección de IA 🛡️🖼️

Aplicación web construida bajo la **Arquitectura XEEL V3** para la exhibición de galerías visuales con mecanismos de protección contra el rastreo automatizado (*scraping*) y el entrenamiento no autorizado de modelos de Inteligencia Artificial.

## 🚀 Características Principales
* **Galería Web Dinámica:** Renderizado de vistas y plantillas mediante `templates/`.
* **Protección Anti-IA:** Mecanismos diseñados para resguardar la integridad de las obras digitales frente a recolección masiva o modelos generativos.
* **Arquitectura Modular (XEEL V3):** Separación clara entre la lógica central (`src/pixelforge`), plantillas, pruebas y control de estado (`XEEL_STATE.md`).
* **Gestión Moderna de Dependencias:** Configurado con `pyproject.toml` y `uv.lock` para instalaciones rápidas y reproducibles.

## 🛠️ Stack Tecnológico
* **Lenguaje:** Python (versión definida en `.python-version`)
* **Gestor de paquetes y entornos:** [uv](https://astral.sh)
* **Frontend / Vistas:** Plantillas HTML/Jinja (`templates/`)
* **Testing:** Suite de pruebas automatizadas (`tests/`)

## 📋 Requisitos Previos
* **Python** instalado (según la versión especificada en `.python-version`).
* **[uv](https://github.com)** instalado en tu sistema (opcionalmente puedes usar `pip`).

## ⚙️ Instalación y Uso

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com
   cd Galeria-web-con-proteccion-de-IA
   ```

2. **Sincroniza el entorno y las dependencias con `uv`:**
   ```bash
   uv sync
   ```

3. **Configura las variables de entorno:**
   Crea un archivo `.env` a partir de la plantilla `.env.example` y completa los valores necesarios:
   ```bash
   cp .env.example .env
   ```

4. **Ejecuta la aplicación:**
   ```bash
   uv run python -m pixelforge
   ```
   *(Ajusta el comando de entrada según tu archivo principal dentro de `src/pixelforge`, por ejemplo `main.py` o `app.py`)*

## 🧪 Pruebas (Testing)
Para ejecutar la suite de pruebas del proyecto:
```bash
uv run pytest
```

## 📂 Estructura del Proyecto
```text
Galeria-web-con-proteccion-de-IA/
├── .gemini/             # Configuración y contexto de asistencia IA
├── src/
│   └── pixelforge/      # Código fuente principal y lógica de protección
├── templates/           # Plantillas HTML de la galería web
├── tests/               # Pruebas unitarias y de integración
├── .env.example         # Plantilla de variables de entorno
├── .python-version      # Versión de Python fijada para el proyecto
├── pyproject.toml       # Configuración del proyecto y dependencias
├── uv.lock              # Archivo de bloqueo de dependencias
├── XEEL_RULESV3.md      # Reglas de desarrollo y estándares XEEL V3
└── XEEL_STATE.md        # Registro del estado y progreso del proyecto
```

## 📐 Arquitectura y Gobernanza
Este proyecto sigue las directrices documentadas en **`XEEL_RULESV3.md`** y mantiene el seguimiento de avances en **`XEEL_STATE.md`**.

## 📄 Licencia
Este proyecto está disponible bajo los términos que definas en tu repositorio (ej. Licencia MIT).

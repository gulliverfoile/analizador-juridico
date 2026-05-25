
# 🧪 Analizador Experimental de Lógica Judicial

Herramienta offline y autocontenida para examinar la estructura lógica de autos judiciales. Analiza patrones textuales sin conexión a internet, desde el navegador, con un enfoque modular preparado para arquitectura hexagonal.

> ⚠️ **Aviso importante:** Esto es una *idea experimental*, un prototipo para testear la coherencia lógica de textos judiciales. **No soy juez, no sé de derecho**. Esto **no** es un dictamen jurídico, no reemplaza a un abogado. Solo analiza patrones estructurales (falacias, lenguaje impropio, estructura formal). Puede fallar. Úselo con escepticismo.

---

## ✨ Características

- 🚫 **Sin afiliación política** – Solo lógica y datos. Los sesgos, si los hay, están explícitos en el perfil de configuración.
- 📵 **100% offline** – No requiere servidor, npm, ni conexión a internet. Un único archivo HTML.
- 📱 **Adaptable a móviles** – CSS *mobile-first*, legible en pantallas pequeñas.
- 🔍 **Análisis de patrones** – Detecta problemas estructurales, lenguaje impropio, falacias jurídicas y mide la proporción hechos/opiniones.
- ⚖️ **Perfil judicial incrustado** – Las reglas de análisis están definidas en un objeto JavaScript claro y modificable.
- 🧩 **Arquitectura modular** – Núcleo de dominio separado de la interfaz, preparado para migrar a puertos y adaptadores hexagonales.
- 🧪 **Flujo circular unidireccional** – La UI recoge el texto, lo envía al núcleo con el perfil, y recibe los resultados. Sin interrupciones.

---

## 🏗️ Arquitectura
[ Interfaz de Usuario ] ←→ [ Núcleo de Análisis ] ← [ Perfil Judicial ]
↑ | (JSON incrustado)
| ↓
Entrada de texto Diagnóstico de salida

text

- **Núcleo (`NucleoAnalisis`)**: dominio puro con funciones para detectar estructura, lenguaje y falacias.
- **Perfil (`PERFIL_JUDICIAL`)**: adaptador de configuración que define qué patrones buscar, severidades y pesos.
- **UI (`InterfazUsuario`)**: adaptador de entrada/salida que maneja el DOM, eventos y renderiza los resultados.

Diseñado para facilitar la refactorización hacia una arquitectura hexagonal: solo habría que extraer interfaces y clases sin cambiar la lógica central.

---

## 🚀 Cómo usar

1. Descarga el archivo `analizador_judicial_offline.html`.
2. Ábrelo con cualquier navegador moderno (Chrome, Firefox, Edge, Safari). **No necesitas servidor**.
3. Pega el texto de un auto judicial (o cualquier texto que quieras analizar) en el área de texto.
4. Pulsa **"Analizar lógica"**.
5. Revisa el resumen, explora los problemas detectados por categoría y consulta las explicaciones haciendo clic en cada ítem.

También puedes probarlo con textos de ejemplo modificando el código.

---

## 📂 Estructura del proyecto
/
├── analizador_judicial_offline.html # Aplicación completa (HTML + CSS + JS)
├── README.md # Este archivo
└── LICENSE # AGPLv3 (opcional, incluida en el código)

text

---

## ⚙️ Personalización

El perfil de análisis (`PERFIL_JUDICIAL`) está al inicio del `<script>`. Puedes modificar:

- **Patrones de detección** (expresiones regulares).
- **Severidades** (`baja`, `media`, `alta`, `crítica`).
- **Pesos de puntuación** (`base_credibilidad`, `penalizaciones`, `bonificaciones`).
- **Partes requeridas** del auto judicial.

Cualquier cambio se refleja inmediatamente en los análisis.

---

## 📄 Licencia

Este proyecto se distribuye bajo **AGPL 3.0**. Eres libre de usarlo, modificarlo y redistribuirlo, pero debes mantener la misma licencia y hacer públicas las mejoras.

*La justicia es hija de la lógica. Si un auto no pasa un detector de coherencia, quizás deba revisarse.*

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor, mantén el espíritu del proyecto: experimental, crítico, apolítico y con respeto a la presunción de inocencia.

Puedes abrir un *issue* o enviar un *pull request* con mejoras en:
- Nuevos patrones de detección.
- Soporte para otros idiomas o jurisdicciones.
- Versión hexagonal completamente refactorizada.

---

## 📌 Próximos pasos (ideas)

- [ ] Migrar a arquitectura hexagonal con puertos y adaptadores explícitos.
- [ ] Añadir más patrones de falacias jurídicas (hombre de paja, pendiente resbaladiza, etc.).
- [ ] Implementar *Web Workers* para textos muy largos sin bloquear la UI.
- [ ] Exportar informes en JSON o PDF.
- [ ] Comparar diferentes perfiles de análisis (garantista vs. eficientista).

---

**Autor:** [Tu nombre o pseudónimo]  
**Fecha:** 2026-05-25  
**Estado:** Prototipo experimental – Úselo con escepticismo.

# NOVA - Especificación corta (resumen)

**Propósito:**  
NOVA es un lenguaje de programación moderno y seguro, diseñado para crear interfaces (UI), lógica y diseño desde un solo código.  
El objetivo es unir la simplicidad de Flutter con la potencia de lenguajes nativos, todo en un entorno propio y unificado.

---

## Principios fundamentales
- **Seguridad:** tipado fuerte, sin nulls, y ejecución en sandbox.
- **UI declarativa:** la interfaz se define como parte del mismo código fuente, sin HTML ni CSS.
- **Multiplataforma:** compila para Android, iOS, Windows, macOS y Linux.
- **Compilador y VM propios:** Nova Compiler y Nova VM, desarrollados en Rust.
- **Independencia:** no depende de otros lenguajes en tiempo de ejecución.

---

## Componentes del NOVA SDK
1. **Nova Compiler** → Traduce código .nova a bytecode o binario.
2. **Nova VM** → Ejecuta el bytecode con seguridad y alto rendimiento.
3. **Nova CLI** → Herramienta de línea de comandos (
ova new, 
ova build, 
ova run).
4. **Nova Libs** → Librerías estándar (
ova.core, 
ova.ui, etc.).
5. **Nova Tools** → Extensión oficial para Visual Studio Code.
6. **Orbit Registry** → Repositorio oficial de paquetes y dependencias.

---

## Archivos y sintaxis principales
- **main.nova** → Archivo principal del proyecto (código fuente).
- **manifest.nova** → Archivo de configuración (nombre, versión, assets, librerías).
- **spec/ebnf.md** → Define la gramática formal del lenguaje.

---

## Alcance de la Fase 0
1. Definir esta especificación base.
2. Diseñar el EBNF inicial del lenguaje.
3. Crear la estructura de proyecto y CLI básica (
ova new).
4. Configurar CI y plantillas iniciales.


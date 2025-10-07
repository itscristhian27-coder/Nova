@"
# NOVA - Especificación del archivo manifest.nova

El archivo `manifest.nova` define la configuración principal de una aplicación NOVA.
Contiene la información básica del proyecto, las versiones y los recursos que deben incluirse
durante la compilación y ejecución.

---

## 📘 Propósito
Sirve como **descriptor de proyecto**, equivalente a un `pubspec.yaml` en Flutter o `package.json` en Node.js,
pero con sintaxis propia de NOVA y soporte completo para Unicode.

Este archivo es **obligatorio** en todo proyecto NOVA.

---

## 🧱 Estructura general

```nova
manifest {
  project: "Mi Aplicación";
  version: 0.1.0;
  description: "Aplicación creada con el lenguaje NOVA.";
  entry: "main.nova";

  assets: [ 
    "media/logo.png", 
    "videos/intro.mp4" 
  ];

  libraries: [ 
    "nova.core@0.1", 
    "nova.ui@0.1" 
  ];

  permissions: [
    "camera",
    "filesystem"
  ];
}

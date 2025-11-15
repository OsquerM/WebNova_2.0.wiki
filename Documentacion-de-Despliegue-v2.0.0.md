# 🚀 Guía de Despliegue de WebNova v2.0.0


## Resumen de la Versión


Esta es la versión final lista para ser desplegada en el entorno de Producción.


## 📋 Detalles de la Versión


| Parámetro | Valor |
| :--- | :--- |
| **Versión** | v2.0.0-PROD-RELEASE |
| **Fecha de Release** | 15/11/2025 |
| **Feature Principal** | Nueva Sección de Contacto |
| **Commit Condensado (SHA)** | 9f235376689afe21c107347c86621252b7795e08 |


## 💡 Justificación del Historial Limpio (Squash)


Para mantener la rama `main` (que representa la Producción) con un historial fácil de auditar y revertir, fue necesario aplicar la técnica de **Squash** (condensar).


El colaborador (**DEV-B**) realizó varios *commits* de trabajo incremental (WIP) para implementar la página de contacto. Al utilizar "Squash and Merge", estos tres *commits* se combinaron en un único *commit* atómico (`feat: Implementación de la sección Contacto...`).

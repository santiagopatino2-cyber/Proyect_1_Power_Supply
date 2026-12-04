# ⚡ Fuente de alimentación multisalida

**Diseño y Prototipado Electrónico · Ingeniería Mecatrónica**  
Universidad Tecnológica de Pereira | Santiago Patiño Ramírez | 2026

[![Librerías de Altium](https://img.shields.io/badge/GitHub-Librer%C3%ADas%20de%20Altium-24292f?logo=github&style=for-the-badge)](https://github.com/santiagopatino2-cyber/AD_Llibraries)
![Altium Designer](https://img.shields.io/badge/Altium%20Designer-25-A5915F?style=for-the-badge)
![Fusion 360](https://img.shields.io/badge/Autodesk-Fusion%20360-F28C28?style=for-the-badge)

> Una sola PCB, cinco niveles de alimentación y una arquitectura modular para aplicaciones electrónicas de laboratorio.

![Vista isométrica de la fuente multisalida](Documentaci%C3%B3n/Imagenes/PCB_3D_Isometrica.jpeg)

## 🔎 Descripción del proyecto

Diseño académico de una fuente multisalida en Altium Designer 25, con transformación externa, rectificación de onda completa, filtrado capacitivo y cinco etapas de conversión DC/DC. El sistema se plantea como una plataforma de alimentación para prototipos y prácticas de laboratorio.

## ⚙️ Especificaciones de diseño

| Salida | Corriente objetivo | Potencia objetivo | Bornera |
| :--- | ---: | ---: | :---: |
| +12 V | 5 A | 60 W | J601 |
| +5 V | 5 A | 25 W | J602 |
| +3,3 V | 3 A | 9,9 W | J603 |
| −12 V | 1 A | 12 W | J604 |
| 1,25–15 V | 3 A | 45 W a 15 V | J605 |
| **Total teórico** | | **151,9 W** | |

J606 se destina al voltímetro de la salida variable; no constituye una sexta salida independiente. Las corrientes y potencias de la tabla son objetivos de diseño, no valores certificados mediante ensayos.

| Parámetro | Valor de diseño |
| :--- | :--- |
| Entrada de red | 115 VAC, 60 Hz |
| Transformador externo | Vigortronix VTX-146-300-218, 300 VA, secundario de 18 VAC |
| Rectificador | KBPC3510W |
| Bus DC | ≈24 V nominales |
| Filtrado principal | 40 000 µF (4 × 10 000 µF) |
| PCB | 220 × 150 mm · FR-4 · 2 capas |
| Espesor / cobre nominal | 1,6 mm / 1 oz |

## 📐 Arquitectura y diseño

```mermaid
flowchart TD
    A[Entrada 115 VAC] --> B[Fusible e interruptor externo]
    B --> C[Transformador externo 18 VAC]
    C --> D[Puente KBPC3510W]
    D --> E[Filtrado 40000 uF]
    E --> F[Bus DC nominal 24 V]
    F --> G[Buck +12 V]
    F --> H[Buck +5 V]
    F --> I[Buck +3.3 V]
    F --> J[Convertidor inversor -12 V]
    F --> K[Buck variable]
```

![Diseño PCB en 2D](Documentaci%C3%B3n/Imagenes/PCB_2D.jpeg)

## 📂 Explora el repositorio

| Sección | Contenido |
| :--- | :--- |
| [📚 Documentación](Documentaci%C3%B3n/) | Requisitos, diagramas, cálculos, manual, BOM, datasheets y evidencias. |
| [🛠️ Altium](PCB/Altium/) | Proyecto electrónico editable, esquemáticos, PCB y salidas del proyecto. |
| [📄 Esquemáticos y plano](Documentaci%C3%B3n/Fuente_multisalida.pdf) | PDF de las siete hojas esquemáticas y plano de la PCB. |
| [📦 Modelo STEP de la PCB](Documentaci%C3%B3n/Modelo%203d/Fuente_multisalida.step) | Modelo tridimensional de la tarjeta electrónica. |
| [🧰 Diseño mecánico](Documentaci%C3%B3n/Modelo%203d/) | Modelos CAD de la fuente y su integración mecánica. |
| [🧩 Librerías de Altium](https://github.com/santiagopatino2-cyber/AD_Llibraries) | Repositorio independiente de símbolos, footprints, librerías integradas y modelos 3D. |
| [📖 Manual de usuario](Documentaci%C3%B3n/Manual_de_usuario.pdf) | Descripción, conexiones previstas y precauciones. |

## 🧩 Librerías de componentes

Las librerías electrónicas se organizan en un repositorio independiente, que reúne los recursos de diseño utilizados en Altium Designer: símbolos esquemáticos (`.SchLib`), huellas (`.PcbLib`), librerías integradas (`.IntLib`) y modelos tridimensionales (`.step`).

**[Consultar y descargar las librerías de Altium →](https://github.com/santiagopatino2-cyber/AD_Llibraries)**

## 📦 Integración mecánica

El diseño de la carcasa, desarrollado en Fusion 360, contempla una distribución interna para la PCB y el transformador toroidal, soportes de montaje, una tapa desmontable con ventilación y una abertura de acceso a las borneras de salida. La representación CAD complementa el diseño electrónico.

[Explorar los modelos 3D](Documentaci%C3%B3n/Modelo%203d/)

## ✅ Resultado del proyecto

La entrega reúne el diseño esquemático, la PCB enrutada, las cotas, la serigrafía y la documentación técnica. Incluye los archivos Gerber, NC Drill, BOM, PDF y STEP.

El reporte DRC del 3 de diciembre de 2026 (22:31) registra **0 advertencias, 0 violaciones y 0 problemas de integridad** en la revisión documentada.

> **Alcance:** entrega académica de diseño electrónico y representación mecánica conceptual, sin fabricación ni ensayos físicos. No energizar sin revisión y validación por personal calificado.

## 🎓 Créditos

**Autor:** Santiago Patiño Ramírez  
**Programa:** Ingeniería Mecatrónica  
**Asignatura:** Diseño y Prototipado Electrónico  
**Universidad Tecnológica de Pereira — 2026**

---

*Diseñado en Altium Designer · Documentado para facilitar la revisión y la reproducción del diseño.*

# ⚡ Fuente de alimentación multisalida

**Diseño y Prototipado Electrónico · Ingeniería Mecatrónica**  
Universidad Tecnológica de Pereira | Santiago Patiño Ramírez | 2026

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
| [📦 Modelo STEP](Documentaci%C3%B3n/Modelo%203d/Fuente_multisalida.step) | Representación mecánica exportada. |
| [📖 Manual de usuario](Documentaci%C3%B3n/Manual_de_usuario.pdf) | Descripción, conexiones previstas y precauciones. |

## ✅ Estado de desarrollo

El diseño esquemático, el enrutamiento, las cotas, la serigrafía y la documentación fueron desarrollados. Se generaron los Gerber, NC Drill, BOM, PDF y STEP.

El reporte DRC disponible del 3 de diciembre de 2026 (22:31) registra **0 advertencias, 0 violaciones y 0 problemas de integridad** para las reglas ejecutadas; es anterior a la última corrección de serigrafía.

> **Alcance y seguridad:** proyecto académico sin fabricación ni ensayos físicos. Queda pendiente verificar la alineación de los archivos de fabricación, el desempeño térmico del rectificador y sus pistas, el aislamiento real y la corriente de la salida negativa y de las salidas en conjunto. El DRC no certifica la seguridad eléctrica. No energizar sin revisión y validación por personal calificado.

## 🎓 Créditos

**Autor:** Santiago Patiño Ramírez  
**Programa:** Ingeniería Mecatrónica  
**Asignatura:** Diseño y Prototipado Electrónico  
**Universidad Tecnológica de Pereira — 2026**

---

*Diseñado en Altium Designer · Documentado para facilitar la revisión y la reproducción del diseño.*

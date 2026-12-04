# 🛠️ Diseño electrónico en Altium Designer

[← Volver al proyecto principal](../../README.md) · [Documentación técnica](../../Documentaci%C3%B3n/)

Esta sección contiene los archivos editables del proyecto de fuente de alimentación multisalida, desarrollado en **Altium Designer 25**.

![Modelo 3D de la PCB](../../Documentaci%C3%B3n/Imagenes/PCB_3D_Isometrica.jpeg)

## 📁 Proyecto de diseño

[**Fuente_multisalida/**](Fuente_multisalida/) es la carpeta del proyecto electrónico. Conserva los archivos originales y su estructura para mantener las referencias entre documentos y librerías.

| Tipo de archivo | Función |
| :--- | :--- |
| `.PrjPCB` | Proyecto que integra los documentos electrónicos. |
| `.SchDoc` | Hojas esquemáticas jerárquicas. |
| `.PcbDoc` | Diseño físico, distribución, enrutamiento y reglas de PCB. |
| `.SchLib` / `.PcbLib` | Librerías de símbolos y encapsulados, cuando corresponda. |
| `.OutJob` | Configuraciones de exportación, si se conservan en el proyecto. |

## 🧩 Organización de los esquemáticos

| Hoja | Función |
| :--- | :--- |
| `00_principal.SchDoc` | Arquitectura jerárquica y presupuesto de potencia. |
| `01_Rectificador.SchDoc` | Entrada AC, conexiones externas, rectificación y filtrado. |
| `02_Buck_12V_5V.SchDoc` | Convertidores de +12 V y +5 V. |
| `03_Buck_3V3.SchDoc` | Convertidor de +3,3 V. |
| `04_Salida_Negativa.SchDoc` | Convertidor inversor de −12 V. |
| `05_Salida_Variable.SchDoc` | Convertidor ajustable mediante potenciómetro. |
| `06_Conectores.SchDoc` | Borneras de salida y conector del voltímetro. |

[Consultar el esquemático completo en PDF](../../Documentaci%C3%B3n/Fuente_multisalida.pdf).

## ⚙️ Características de la PCB

| Parámetro | Diseño |
| :--- | :--- |
| Dimensiones | 220 × 150 mm |
| Capas de cobre | Top Layer y Bottom Layer |
| Sustrato nominal | FR-4, 1,6 mm |
| Cobre nominal | 1 oz |
| Componentes | SMD y through-hole |
| Identificación | Serigrafía superior y capa mecánica Dimensions |

![Enrutamiento y cotas](../../Documentaci%C3%B3n/Imagenes/PCB_2D.jpeg)

## 📦 Salidas de fabricación y consulta

Se generaron seis capas Gerber principales (`.GM`, `.GTL`, `.GBL`, `.GTO`, `.GTS`, `.GBS`) y los archivos NC Drill separados para agujeros metalizados y no metalizados. Las salidas se generaron desde Altium en la carpeta `Project Outputs for Fuente_multisalida`; su ubicación definitiva dentro del repositorio debe conservarse según la organización del proyecto.

El [STEP](../../Documentaci%C3%B3n/Modelo%203d/Fuente_multisalida.step), la [BOM](../../Documentaci%C3%B3n/BOM.xlsx) y el [reporte DRC](../../Documentaci%C3%B3n/Design%20Rule%20Check%20-%20Fuente_multisalida.html) se encuentran en la sección de documentación.

## 🚀 Abrir el diseño

1. Clonar o descargar el repositorio conservando las carpetas.
2. Abrir el archivo `.PrjPCB` de `Fuente_multisalida` con Altium Designer.
3. Consultar las hojas esquemáticas y `Fuente_multisalida.PcbDoc`.
4. Utilizar las vistas 2D y 3D para revisar el diseño; verificar las dependencias de librería si es necesario.
5. Ejecutar nuevamente el DRC si se modifica el proyecto y regenerar las salidas correspondientes.

## 🛡️ Verificación y alcance

El DRC documentado registra 0 advertencias, 0 violaciones y 0 problemas de integridad en la revisión del 3 de diciembre de 2026 a las 22:31, anterior a una corrección de serigrafía. No sustituye la verificación de los anchos reales de potencia, la alineación de taladros, la revisión del aislamiento ni las pruebas térmicas y eléctricas. La PCB no se ha fabricado ni validado físicamente; no energizar antes de una revisión calificada.

Los directorios de historial, vistas previas y registros temporales no son necesarios para consultar el diseño versionado.

---

*Diseño y Prototipado Electrónico · Ingeniería Mecatrónica · UTP, 2026.*

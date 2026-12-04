# 📚 Documentación técnica

[← Volver al proyecto principal](../README.md)

En esta carpeta se reúne la documentación del diseño de la fuente de alimentación multisalida, desde las especificaciones iniciales hasta los archivos de consulta y las evidencias del resultado final.

## 📑 Índice de documentos

| Documento | Contenido |
| :--- | :--- |
| [Especificaciones y requerimientos](Documentacion_del_proyecto.xlsx) | Requisitos funcionales y no funcionales, restricciones y presupuesto de potencia. |
| [Diseño de alto nivel](Diseno_de_alto_nivel.pdf) | Diagrama de bloques y árbol de potencia. |
| [Memoria de cálculos](Memoria_de_calculos.pdf) | Dimensionamiento eléctrico, selección de componentes, pistas y criterios de manufactura. |
| [Manual de usuario](Manual_de_usuario.pdf) | Identificación de conexiones, características, precauciones y uso previsto. |
| [Esquemáticos y plano de PCB](Fuente_multisalida.pdf) | Siete hojas esquemáticas y una vista de la PCB con cotas. |
| [Lista de materiales (BOM)](BOM.xlsx) | Componentes, designadores, valores y cantidades exportados desde Altium. |
| [Reporte DRC](Design%20Rule%20Check%20-%20Fuente_multisalida.html) | Resultado de las comprobaciones de reglas de diseño. |
| [Datasheets](Datasheets/) | Hojas de datos e índice de referencias exactas, familias y candidatos. |
| [Modelo 3D STEP](Modelo%203d/Fuente_multisalida.step) | Archivo mecánico de la PCB con los modelos 3D disponibles. |

## 🖼️ Galería del diseño

### Vista 2D y dimensiones generales

![PCB 2D con cotas de 220 por 150 mm](Imagenes/PCB_2D.jpeg)

### Vista 3D superior

![Vista superior](Imagenes/PCB_3D_Superior.jpeg)

### Vista 3D isométrica

![Vista isométrica](Imagenes/PCB_3D_Isometrica.jpeg)

## 🔬 Resultados documentados

| Indicador | Resultado de diseño |
| :--- | :--- |
| Presupuesto de potencia de salida | 151,9 W teóricos |
| Potencia estimada de entrada | 178,71 W (eficiencia supuesta del 85 %) |
| Dimensiones de la PCB | 220 × 150 mm |
| DRC documentado | 0 advertencias · 0 violaciones · 0 problemas de integridad |

La memoria de cálculos reúne los criterios de dimensionamiento y el índice de datasheets distingue las referencias comerciales exactas de las familias y referencias de consulta. La revisión DRC corresponde al reporte fechado el 3 de diciembre de 2026 a las 22:31.


---

[Proyecto principal](../README.md) · [Archivos de Altium](../PCB/Altium/)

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

## 🔬 Criterios de revisión

- El presupuesto de salida es de 151,9 W teóricos; los 178,71 W de entrada se estiman suponiendo una eficiencia del 85 %.
- La memoria de cálculos diferencia los anchos de pista calculados de los implementados.
- El reporte DRC disponible presenta cero violaciones en las reglas ejecutadas, antes de la última corrección de serigrafía.
- La descarga de hojas de datos no equivale a una homologación de componentes: los archivos con prefijo `REF_` corresponden a referencias candidatas o familias de consulta.

## ⚠️ Limitaciones y alcance

La documentación describe el diseño académico y no acredita un prototipo fabricado. La capacidad térmica del rectificador, las corrientes simultáneas y la salida negativa de 1 A requieren validación. También quedan pendientes la comprobación de alineación de Gerber y NC Drill, la revisión de aislamiento y la selección comercial definitiva de elementos externos no especificados en la BOM (interruptor, cartucho de fusible y voltímetro). El modelo STEP puede omitir cuerpos 3D no disponibles.

Los PDF de las hojas de datos deben contrastarse con el componente exacto, sus condiciones eléctricas y su encapsulado antes de la adquisición. No energizar la PCB sin revisión y validación por personal calificado.

---

[Proyecto principal](../README.md) · [Archivos de Altium](../PCB/Altium/)

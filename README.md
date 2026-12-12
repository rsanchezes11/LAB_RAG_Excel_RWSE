# 🤖 Asistente RAG Empresarial con LangChain, ChromaDB y Excel

![Python](https://img.shields.io/badge/Python-3.13.18-blue?logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-Core%20%26%20Chroma-1C3C3C?logo=langchain&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-1.5.9-orange)
![Gemini API](https://img.shields.io/badge/Google-Gemini%203.5%20Flash--Lite-4285F4?logo=google&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-3.1.2-150458?logo=pandas&logoColor=white)

Proyecto de laboratorio del curso **Business Intelligence and Big Data** — **Escuela Profesional de Ingeniería de Sistemas, Universidad César Vallejo**.  
Implementa un sistema de **Generación Aumentada por Recuperación (RAG)** con Python, LangChain, ChromaDB y Gemini API para consultar en lenguaje natural el inventario en Excel de **Comercial Andina S.A.C.**, garantizando respuestas trazables mediante IDs de origen y evitando alucinaciones.

---

## 📋 Descripción del Caso y Variables del Catálogo

La gerencia de **Comercial Andina S.A.C.** requiere un prototipo capaz de asistir a sus asesores en consultas sobre equipamiento para teletrabajo y videollamadas a partir de su catálogo maestro (`inventario_rag.xlsx`), respondiendo exclusivamente con evidencia verificable.

| Campo | Tipo de Dato | Rol en el Pipeline RAG | Descripción |
| :--- | :---: | :--- | :--- |
| **`ID`** | `str` (`P001`–`P020`) | `page_content` + `metadata` | Identificador único para trazabilidad y auditoría de respuestas. |
| **`Producto`** | `str` | `page_content` | Nombre comercial del artículo tecnológico. |
| **`Categoria`** | `str` | `page_content` + `metadata` | Línea de producto (`Computacion`, `Accesorios`, `Audio`, `Oficina`, etc.). |
| **`Precio`** | `float` (`S/`) | `page_content` | Precio unitario en soles validado ($\ge 0$). |
| **`Stock`** | `int` | `page_content` | Unidades disponibles en almacén ($\ge 0$). |
| **`Descripcion`** | `str` | `page_content` | Especificación funcional indexada semánticamente. |

---

## ⚙️ Arquitectura del Pipeline RAG

1. **Ingesta y Control de Calidad (`Pandas`):** Lectura y validación de integridad de los 20 registros del archivo `inventario_rag.xlsx` (sin nulos ni duplicados), identificando 3 artículos sin stock (`P003`, `P011`, `P017`) y un inventario valorizado en **S/ 54,110.00**.
2. **Vectorización e Indexación (`HuggingFace` + `ChromaDB`):** Conversión de filas a objetos `Document` e indexación mediante embeddings multilingües normalizados (`sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`).
3. **Recuperación Semántica (`Retriever Top-K`):** Búsqueda por similitud vectorial (`k=3`) con inspección de distancias (ej. `P005` con distancia `0.8517` para consultas de videoconferencia).
4. **Generación Fundamentada (`Gemini 3.5 Flash-Lite`):** Orquestación con `ChatPromptTemplate` restrictivo que obliga a citar el `ID` del producto y abstenerse cuando la evidencia recuperada es insuficiente.

---

## 📊 Resultados Obtenidos (Batería de Pruebas `k=3`)

| Caso | Consulta Evaluada | IDs Recuperados | Estado | Resultado y Evidencia Técnica |
| :---: | :--- | :---: | :---: | :--- |
| **A** | Cámara para videollamadas | `P005, P013, P020` | ✅ Correcto | Recomienda *Webcam Logitech* (`ID: P005`, S/ 180.00, Stock: 6). |
| **B** | Precio de laptop Lenovo | `P001, P007, P003` | ✅ Correcto | Cita *Laptop Lenovo* (`ID: P001`) con precio exacto (**S/ 2,800.00**). |
| **C** | Disponibilidad de impresoras | `P011, P006, P013` | ✅ Correcto | Confirma *Impresora laser* (`ID: P011`) en el catálogo. |
| **D** | Productos agotados | `P004, P012, P020` | ⚠️ Limitación `top-k` | El retriever trajo artículos con stock; el LLM se abstiene correctamente sin inventar. |
| **E** | Venta de teléfonos iPhone | `P020, P015, P016` | ✅ Correcto | Responde *"No dispongo de informacion suficiente"* evitando alucinaciones. |
| **F** | Recomendación teletrabajo | `P018, P008, P012` | ✅ Correcto | Sugiere *Silla ergonomica* (`ID: P012`, S/ 650.00, Stock: 3). |

---

## 🔍 Hallazgo Técnico: Búsqueda Vectorial vs. Filtrado Determinístico

- **Alcance Semántico (`RAG`):** Sobresale en consultas descriptivas y recomendaciones abiertas al asociar intenciones del usuario (ej. *"trabajar desde casa"*) con atributos del producto (`P012`).
- **Límite de Exhaustividad (`Pandas`):** Para consultas globales sobre toda la tabla —como listar **todos** los productos agotados (`P003`, `P011`, `P017`) o calcular la valorización total del almacén (**S/ 54,110.00**)—, el filtrado tabular en Pandas es indispensable frente a la recuperación aproximada `top-k`.

---

## 🚀 Estructura y Ejecución

```text
├── LAB_RAG_Excel_Apellido.ipynb   # Notebook ejecutado con código, pruebas e informe final
├── inventario_rag.xlsx            # Dataset maestro de 20 productos tecnológicos
└── README.md                      # Documentación técnica del proyecto

# <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80ia.doc%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-6a11cb?style=for-the-badge" alt="ia.doc" width="100%">

<p align="center"><img src="https://img.shields.io/badge/-%22%20Explicar%20qu%C3%A9%20son%20los%20agentes%20y%20los%20modelos%20de%20IA.%20%22-5b4b8a?style=for-the-badge" alt="&quot; Explicar qué son los agentes y los modelos de IA. &quot;"></p>

---

<p align="center"><strong>📒 Palabras clave</strong></p>

<p align="center"><img src="https://img.shields.io/badge/-Agentes%20de%20IA-2575fc?style=flat" alt="Agentes de IA"> <img src="https://img.shields.io/badge/-Modelos%20de%20IA-0f766e?style=flat" alt="Modelos de IA"> <img src="https://img.shields.io/badge/-LLM-6a11cb?style=flat" alt="LLM"> <img src="https://img.shields.io/badge/-Autonom%C3%ADa-b45309?style=flat" alt="Autonomía"> <img src="https://img.shields.io/badge/-Entrenamiento-be123c?style=flat" alt="Entrenamiento"> <img src="https://img.shields.io/badge/-Herramientas-4338ca?style=flat" alt="Herramientas"> <img src="https://img.shields.io/badge/-Tokens-7c3aed?style=flat" alt="Tokens"> <img src="https://img.shields.io/badge/-Ventana%20de%20contexto-0369a1?style=flat" alt="Ventana de contexto"> <img src="https://img.shields.io/badge/-Par%C3%A1metros-c2410c?style=flat" alt="Parámetros"> <img src="https://img.shields.io/badge/-Cuantizaci%C3%B3n-4d7c0f?style=flat" alt="Cuantización"></p>

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Agentes%20de%20IA%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-2575fc?style=for-the-badge" alt="Agentes de IA" width="100%">

Un **agente de IA** es un sistema que usa uno o más **modelos de IA** para perseguir un **objetivo** con cierto grado de **autonomía**. Para lograrlo repite un ciclo: observa el contexto, decide el siguiente paso, ejecuta una acción —normalmente con **herramientas** para leer archivos, ejecutar comandos, llamar APIs o navegar la web— y revisa el resultado para corregir o continuar.

El **modelo** aporta la capacidad de decidir; el **agente** aporta el **bucle**, las **herramientas**, el **estado** y las **reglas** que convierten esas decisiones en acciones. Puede planificar o actuar de forma reactiva, y puede conversar o no: lo que lo define es buscar un objetivo mediante acciones.

> ❗ **Para identificar un agente:** debe tener un **objetivo**, un **ciclo de decisión y acción** y uso de **herramientas**. La conversación es opcional.

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Modelos%20de%20IA%20y%20LLM%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-0f766e?style=for-the-badge" alt="Modelos de IA y LLM" width="100%">

Un **modelo de IA** es un componente que se **entrena con datos** para reconocer **patrones** y producir **predicciones, clasificaciones o contenido**; abarca visión, clasificación, predicción y generación. Un **LLM** (*Large Language Model*, modelo de lenguaje) es un tipo de modelo de IA entrenado con grandes volúmenes de texto para predecir y generar texto; es el que suele usarse en chatbots y agentes conversacionales.

El aprendizaje ocurre en el **entrenamiento**, no cuando el modelo responde. Por sí solo, un modelo **no ejecuta acciones ni usa herramientas**: **solo genera una salida**. Puede reproducir contenido visto durante el entrenamiento o equivocarse, así que conviene revisar lo que produce. Un **agente** lo usa como componente para decidir; quien actúa es el agente.

| Concepto | Qué es |
| --- | --- |
| **Token** | Fragmento de texto —palabra, parte de palabra o signo— que el modelo lee y genera; no equivale exactamente a una palabra. |
| **Ventana de contexto** | Cantidad máxima de tokens que el modelo puede tener en cuenta a la vez: incluye instrucciones, conversación previa, documentos y resultados de herramientas. |
| **Parámetros** | Medida del tamaño del modelo; por ejemplo, `7B` o `70B` equivalen a miles de millones. Más parámetros suelen dar más capacidad, pero exigen más memoria y cómputo y no garantizan mejores resultados en cualquier tarea. |
| **Cuantización** | Técnica que reduce la precisión numérica con la que se almacenan los parámetros y se hacen los cálculos del modelo para usar menos memoria y cómputo, a cambio de una posible pérdida de calidad. |

> 💡 **Regla práctica:** si un sistema solo produce una salida, es un **modelo**; si además persigue un objetivo en un ciclo con herramientas, es un **agente**.

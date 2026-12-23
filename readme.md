# <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80ia.doc%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-6a11cb?style=for-the-badge" alt="ia.doc" width="100%">

<p align="center"><img src="https://img.shields.io/badge/-%22%20Explicar%20qu%C3%A9%20son%20los%20agentes%20y%20los%20modelos%20de%20IA.%20%22-5b4b8a?style=for-the-badge" alt="&quot; Explicar qué son los agentes y los modelos de IA. &quot;"></p>

---

<p align="center"><strong>📒 Palabras clave</strong></p>

<p align="center"><img src="https://img.shields.io/badge/-Agentes%20de%20IA-2575fc?style=flat" alt="Agentes de IA"> <img src="https://img.shields.io/badge/-Modelos%20de%20IA-0f766e?style=flat" alt="Modelos de IA"> <img src="https://img.shields.io/badge/-LLM-6a11cb?style=flat" alt="LLM"> <img src="https://img.shields.io/badge/-Autonom%C3%ADa-b45309?style=flat" alt="Autonomía"> <img src="https://img.shields.io/badge/-Entrenamiento-be123c?style=flat" alt="Entrenamiento"> <img src="https://img.shields.io/badge/-Herramientas-4338ca?style=flat" alt="Herramientas"></p>

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Agentes%20de%20IA%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-2575fc?style=for-the-badge" alt="Agentes de IA" width="100%">

Un **agente de IA** es un sistema que usa uno o más **modelos de IA** para perseguir un **objetivo** con cierto grado de **autonomía**. Para lograrlo, repite un ciclo:

- Observa el contexto.
- Decide el siguiente paso.
- Ejecuta una acción, normalmente mediante herramientas como archivos, comandos, APIs o la web.
- Revisa el resultado para corregir o continuar.

El **modelo** aporta la capacidad de decidir; el **agente** aporta el **bucle**, las **herramientas**, el **estado** y las **reglas** que convierten esas decisiones en acciones. **Planificar los pasos** es una capacidad frecuente, pero no obligatoria: hay agentes que actúan de forma más reactiva.

Un agente también puede **conversar** con el usuario; la **conversación** no es lo que lo define, sino la **búsqueda de un objetivo** mediante **acciones**.

> [!IMPORTANT]
> **Cómo identificar un agente:** busca un **objetivo**, un **ciclo de decisión y acción** y el uso de **herramientas**; la conversación es opcional.

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Modelos%20de%20IA%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-0f766e?style=for-the-badge" alt="Modelos de IA" width="100%">

Un **modelo de IA** es un componente que se **entrena con datos** para reconocer **patrones** y, a partir de lo aprendido, produce **predicciones, clasificaciones o contenido**. En el caso de los **modelos generativos**, como los **modelos de lenguaje (LLM)**, su salida son respuestas o texto probable; **no consultan una base de respuestas guardadas**, aunque pueden reproducir contenido visto durante el **entrenamiento** y, por eso, conviene revisar lo que producen.

El aprendizaje ocurre durante el **entrenamiento**, no cuando el modelo responde. Por sí solo, un **modelo** **no ejecuta acciones ni tiene herramientas**: **solo genera una salida**. Un **agente** lo utiliza como componente para decidir el siguiente paso y es el agente quien lleva a cabo las acciones.

Conviene distinguir entre **modelo de IA**, término general que abarca **visión, clasificación, predicción y generación**, y **modelo de lenguaje**, que es el tipo que suele usarse en **chatbots y agentes conversacionales**.

> [!TIP]
> **Para distinguir un modelo de un agente:** si el sistema solo produce una salida, sin ejecutar acciones ni usar herramientas, estás ante un **modelo**.

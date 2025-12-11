# Etapa 0: Estado del Arte e Investigación

Este documento recopila las referencias clave y metodologías para el sistema de recomendación narrativo.

## 1. Perfilado de Usuario (User Profiling)
Objetivo: Extraer rasgos emocionales/estéticos de texto libre.

* **LFM (Language-Based User Profiles) - Zhou et al. (2024)**
    * *Idea clave:* No usar vectores estáticos. Usar el LLM para resumir el historial en lenguaje natural.
    * *Aplicación:* Usaremos esto en la **Etapa 3** para generar el "Párrafo Narrativo".

* **CUP (Concise User Profiles) - Torbati et al. (2023)**
    * *Idea clave:* Los perfiles largos confunden al modelo. Hay que condensar las reseñas en "keywords" y "tonos".
    * *Aplicación:* Pre-procesamiento de reseñas en la **Etapa 2**.

## 2. Gestión Dinámica del Perfil
Objetivo: Que el perfil cambie si el usuario cambia de gusto.

* **PURE (LLM-based User Profile Management) - Bang et al. (2025)**
    * *Idea clave:* Refinamiento iterativo. Cuando el usuario da una nueva reseña que contradice el perfil, el perfil se reescribe.
    * *Aplicación:* Núcleo de nuestra **Etapa 5**.

## 3. Recomendación Explicable (Explainability)
* **Narrative-Driven Recommenders - Eberhard et al. (2025)**
    * *Idea clave:* La explicación debe conectar "Atmósfera de la película A" con "Sentimiento del Usuario B".
    * *Riesgo:* Alucinación (inventar conexiones).
    * *Solución:* Usar RAG (Retrieval) para fundamentar la explicación en datos reales de la sinopsis.
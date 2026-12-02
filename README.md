<img src="./github_pixel_avatar.gif" alt="Avatar pixel art" width="72" align="right">

<img src="https://capsule-render.vercel.app/api?type=venom&height=170&color=0:1a1b27,100:5b2be0&text=Nicol%C3%A1s%20Fajardo%20Daza&fontColor=ffffff&fontSize=40&desc=Data%20Scientist%20%C2%B7%20LLMs%20%C2%B7%20ML%20para%20eventos%20en%20vivo&descSize=16&descAlignY=72" width="100%" alt="Nicolás Fajardo Daza · Data Scientist">

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&duration=2800&pause=900&color=9B7BFF&center=true&vCenter=true&width=620&lines=Convierto+ventas+de+boletas+en+decisiones;Agentes+con+LLM+que+no+se+inventan+cifras;Clustering+%2B+forecasting+para+eventos+en+vivo;Si+no+se+mide%2C+no+se+mejora" alt="Frases que van cambiando">
</p>

---

### Hola, soy Nicolás

Soy científico de datos en **BeatHub**, en el mundo de la boletería y los conciertos. Me gusta estar justo donde se cruzan los datos y el negocio: entender qué pasa con las ventas de un evento y convertirlo en algo que el equipo comercial pueda usar mañana por la mañana, sin pedirle un reporte a nadie.

Hoy dedico casi todo mi tiempo a dos frentes:

**1. Un asistente con IA para el equipo comercial.** Le preguntas en español «¿cómo va la venta del concierto del sábado?» y te responde con cifras reales del data warehouse. Lo que más me gusta del proyecto es que el modelo de lenguaje no toca los números: entiende la pregunta y redacta, el código hace las consultas y un validador revisa cada cifra antes de que salga. Cero alucinaciones numéricas por diseño.

```mermaid
flowchart LR
    P([Pregunta]) --> R[LLM 1<br/>entiende la pregunta]
    R --> S[(SQL determinista<br/>sobre el DW)]
    S --> V{Validador<br/>de cifras}
    V --> L[LLM 2<br/>redacta]
    L --> A([Respuesta<br/>en streaming])
```

**2. Modelos para anticipar cómo se va a vender un evento.** Clustering de eventos, recintos, localidades y públicos, forecasting de ventas y un orquestador que une todo en una sola predicción.

### Lo que me tiene enganchado en 2026

| Tema | Cómo lo aplico |
|---|---|
| **Agentes y LLMs en producción** | Pocas llamadas al modelo, salidas estructuradas y respaldo sin LLM cuando algo falla |
| **Evals antes que opiniones** | Golden sets con respuestas de referencia y métricas de ruteo y exactitud numérica en cada cambio |
| **Observabilidad de LLMs** | Trazas con OpenTelemetry: tokens, costo por pregunta, latencia por etapa y esfuerzo de la base de datos |
| **Text-to-SQL seguro** | Catálogo semántico de métricas y consultas generadas desde plantillas, nunca SQL libre |
| **MLOps sin drama** | CI con pruebas en cada PR, entornos reproducibles y modelos que pasan de notebook a repo limpio |
| **Privacidad por diseño** | Nada de datos personales en logs ni en pruebas; demografía solo agregada |

### Con qué trabajo

<p align="left">
  <img src="https://skillicons.dev/icons?i=py,azure,fastapi,sklearn,docker,githubactions,supabase,git,linux,vscode&theme=dark" alt="Python, Azure, FastAPI, scikit-learn, Docker, GitHub Actions, Supabase, Git, Linux, VS Code">
</p>

![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Azure OpenAI](https://img.shields.io/badge/Azure%20OpenAI-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white)

### Un día normal

```text
08:30  café + revisar qué se movió en el tablero y en los PR del equipo
09:30  modelar: features, clustering, validar contra datos reales
12:00  revisiones de código (las mías y las de mis compañeros)
14:00  el asistente: prompts, evals, medir tokens y tiempos
17:00  documentar lo que decidimos para que nadie tenga que adivinarlo
```

### Actividad

<p align="center">
  <img src="https://streak-stats.demolab.com?user=NicolasFD-BH&theme=tokyonight&hide_border=true" alt="Racha de contribuciones en GitHub">
</p>

<sub>Casi todo mi código vive en repositorios privados de la empresa, así que lo público es la punta del iceberg.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=90&color=0:5b2be0,100:1a1b27" width="100%" alt="">

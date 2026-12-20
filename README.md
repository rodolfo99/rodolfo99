<div align="center">

# 👋 Rodolfo Valencia Rodríguez

### Ingeniería de software · Java · Spring Boot · Angular · APIs y datos

Desarrollo **aplicaciones web con Java, Spring Boot y Angular**, APIs REST y GraphQL y soluciones con PostgreSQL. Trabajo también con **búsqueda de información, sistemas de recomendación, grafos y datos bibliográficos (MARC21, BIBFRAME y RDF)**.

[![GitHub](https://img.shields.io/badge/GitHub-rodolfo99-181717?logo=github)](https://github.com/rodolfo99)
![Java](https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?logo=springboot&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-20%2B-DD0031?logo=angular&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

</div>

---

> 🌐 **[Portafolio profesional en GitHub Pages](https://rodolfo99.github.io/rodolfo99/)** · [Código del sitio](docs/index.html) · [Cómo activar GitHub Pages y solicitar indexación en Google](docs/PUBLICACION-SEO.md). La página web requiere activar Pages en la configuración del repositorio.

---

## 👤 Carta de presentación

Soy **Rodolfo Valencia Rodríguez**, ingeniero en Telemática por la Universidad de Colima. Desde **2005** desarrollo mi trayectoria profesional en esta institución, donde he desempeñado funciones de programación, desarrollo de servicios web y administración de un centro de cómputo, además de participar en el desarrollo de **SIABUC** con JavaScript y React.

Mi experiencia abarca Visual Basic, PHP y tecnologías web. En mis repositorios desarrollo **aplicaciones web con Java, Spring Boot y Angular**, **APIs REST y GraphQL** y soluciones con **PostgreSQL, Apache Solr y Neo4j**. También trabajo con RDF y SPARQL en GraphDB y con la conversión de datos bibliográficos MARC21 a BIBFRAME. Complemento esta práctica con formación de posgrado en ingeniería de software.

En [Aincrad](https://github.com/rodolfo99/SAO-Aincrad-online-mmrpg) integro **modelos de lenguaje mediante Spring AI y Ollama** para generar diálogos de NPC; es una función opcional del prototipo.

Aporto experiencia en el entorno universitario, conocimientos de desarrollo de aplicaciones y documentación que facilita la instalación, el uso y el mantenimiento del software. Me interesa construir soluciones útiles y seguir profundizando en la integración de sistemas, los datos y la inteligencia artificial aplicada. Este portafolio complementa mi currículum con código, guías y evidencias de validación que permiten conocer el alcance de cada proyecto.

### Formación y certificación

- **Ingeniería en Telemática** — Universidad de Colima.
- **Maestría en Ingeniería de Software y Sistemas Informáticos** — UNIR México.
- **Certificación como programador Java.**

### Áreas de interés

- ☕ Java y Spring Boot para APIs REST y GraphQL
- 🅰️ Angular, TypeScript y aplicaciones web
- 🐘 PostgreSQL y persistencia relacional
- 🔎 Apache Solr y búsqueda de información
- 📗 Búsqueda semántica y recomendación de libros con Ollama y pgvector
- 🕸️ Neo4j, GraphDB, RDF y SPARQL
- 📚 MARC21, BIBFRAME y tecnologías para bibliotecas
- 🤖 Integración de modelos de lenguaje con Spring AI y Ollama
- 🐳 Docker y entornos reproducibles

---

## ⭐ Proyectos destacados

### 📚 [Marc2BF — MARC21 → BIBFRAME](https://github.com/rodolfo99/Marc2BF)

Conversor en **Java 21** de registros MARC21 bibliográficos a **BIBFRAME/RDF**, incorporando el motor de conversión de Library of Congress. Soporta ISO2709, MARCXML, RDF/XML, Turtle, N-Triples y JSON-LD, además de validación, reparación de registros y ejecución con Docker.

**Tecnologías:** Java · Maven · MARC21 · BIBFRAME · RDF · XSLT · Docker

---

### 📖 [BiblioFrame — Catalogación y gestión bibliotecaria](https://github.com/rodolfo99/bibliocatalogador)

Sistema de catalogación y gestión bibliotecaria centrado en **BIBFRAME 2.0**, con organización de obras, instancias, ejemplares y autoridades. La **versión 2.1.0** integra un editor de campos, indicadores y subcampos **MARC21**, intercambio MARCXML/ISO2709 y exportación RDF en Turtle, RDF/XML y JSON-LD, con validación de un perfil SHACL.

Combina un servidor **Java 21/Spring Boot y PostgreSQL** con nueve clientes Angular: **Análisis, Inventario, Préstamos, Consultas, Administración, Adquisiciones, Servicios, Repositorio digital y OPAC**. Incluye scripts `.sh` y `.bat` para compilar y arrancar el sistema completo o sus módulos, y **Docker Compose con compilación desde las fuentes** y comprobaciones de salud de PostgreSQL y Spring.

**Documentación:** [Inicio y uso](https://github.com/rodolfo99/bibliocatalogador/blob/main/README.md) · [Compilación en Linux, Windows y Docker](https://github.com/rodolfo99/bibliocatalogador/blob/main/docs/COMPILACION.md) · [Intercambio BIBFRAME/MARC21](https://github.com/rodolfo99/bibliocatalogador/blob/main/docs/INTERCAMBIO-2.1.md) · [Cobertura funcional](https://github.com/rodolfo99/bibliocatalogador/blob/main/docs/COBERTURA-SIABUC9.md).

**Tecnologías:** Java · Spring Boot · Angular · PostgreSQL · BIBFRAME · MARC21 · RDF · Apache Jena · Maven · Docker Compose

---

### 📗 [Lúmina — Recomendador de libros](https://github.com/rodolfo99/catalogadorbusc)

Desarrollé **Lúmina 1.3.0** para comparar métodos de recomendación en una biblioteca con datos ficticios. Puedes cambiar entre cuatro perfiles y ver por separado las sugerencias basadas en los préstamos del lector, en sus **10 búsquedas más recientes** y en los préstamos de lectores con gustos similares. Todos los perfiles comparten las listas de libros más prestados y más buscados.

En el ejemplo, *Datos que cuentan* encabeza las recomendaciones por el préstamo de *Python para todos*. Su ficha explica la similitud entre ambos libros y muestra que cuatro lectores con préstamos en común también pidieron *Datos que cuentan*.

<details>
<summary>Ver la ficha de «Datos que cuentan» en Lúmina</summary>

![La ficha de Datos que cuentan explica la recomendación según las búsquedas, los préstamos y los gustos de otros lectores](https://raw.githubusercontent.com/rodolfo99/catalogadorbusc/main/guia/detalle.png)

</details>

[Instalación y uso](https://github.com/rodolfo99/catalogadorbusc/blob/main/README.md) · [Recomendaciones por préstamo](https://github.com/rodolfo99/catalogadorbusc/blob/main/guia/mas-recomendaciones.jpg) · [Práctica con Python y SQL](https://github.com/rodolfo99/catalogadorbusc/blob/main/guia/LABORATORIO.md)

**Java 21 · Spring Boot · Angular · PostgreSQL · pgvector · Ollama · Docker Compose**

---

### 🛠️ [SIABUC Helpdesk](https://github.com/rodolfo99/helpdesk-siabuc)

Sistema de soporte técnico institucional con **Spring Boot, Angular y PostgreSQL**. La **versión 1.9.3** permite gestionar tickets en cinco estados, con comentarios, adjuntos y seguimiento de plazos (SLA). Cada licencia tiene dos bolsas de tiempo independientes, una para correo y otra para escritorio remoto. El personal registra manualmente los minutos de cada atención y el sistema los descuenta de la bolsa correspondiente.

Desde **Notificaciones**, el administrador configura el correo saliente con SMTP externo o Postfix interno y elige entre el perfil web y los valores de `.env`. La distribución incluye seis pares de lanzadores para Linux (`.sh`) y Windows (`.bat`), entre ellos los de configuración, compilación y arranque.

**Documentación:** [Notas de la versión 1.9.3](https://github.com/rodolfo99/helpdesk-siabuc/blob/main/docs/VERSION-1.9.3.md) · [Alcance actual](https://github.com/rodolfo99/helpdesk-siabuc/blob/main/docs/ALCANCE-ACTUAL.md) · [Manual de uso](https://github.com/rodolfo99/helpdesk-siabuc/blob/main/docs/MANUAL-USUARIO.md) · [Configuración SMTP](https://github.com/rodolfo99/helpdesk-siabuc/blob/main/docs/SMTP-WEB.md) · [Instalación y operación](https://github.com/rodolfo99/helpdesk-siabuc/blob/main/docs/OPERACION.md).

**Tecnologías:** Java · Spring Boot · Angular · PostgreSQL · Docker Compose

---

### 🧠 [Spring Data GraphDB](https://github.com/rodolfo99/Spring-Data-GraphDB)

Implementación orientada a desarrolladores para integrar **Spring Boot con GraphDB/RDF4J**, acompañada de un backend de ejemplo y un cliente Angular.

**Tecnologías:** Java · Spring Boot · GraphDB · RDF4J · SPARQL · Angular · Docker

---

### 🔎 [CRUD Spring Boot + Apache Solr + Angular](https://github.com/rodolfo99/CRUD-Solr-con-cliente-angular)

Aplicación full stack para gestionar y buscar libros mediante **Apache Solr**, una API REST en Spring Boot y un cliente Angular.

**Tecnologías:** Java · Spring Boot · Apache Solr · Angular · REST · Docker

---

### 🕸️ [CRUD Spring Boot + Neo4j + Angular](https://github.com/rodolfo99/CRUD-LIBROS-NEO4J)

Ejemplo completo de persistencia en una **base de datos de grafos** utilizando Spring Data Neo4j y Angular.

**Tecnologías:** Java · Spring Boot · Spring Data Neo4j · Neo4j · Angular · Docker
---

### 🐘 [CRUD Spring Boot + PostgreSQL + Angular](https://github.com/rodolfo99/CRUD-PostgreSQL-Libros-con-cliente-angular)

Aplicación de referencia para un CRUD REST con Spring Data JPA, PostgreSQL y Angular.

**Tecnologías:** Java · Spring Boot · Spring Data JPA · PostgreSQL · Angular · Docker

---

### ⚡ [CRUD GraphQL + PostgreSQL + Angular](https://github.com/rodolfo99/crud-GraphQL-con-cliente-angular)

Aplicación full stack basada en **Spring for GraphQL**, PostgreSQL y Angular, con queries y mutations para administrar un catálogo de libros.

**Tecnologías:** Java · Spring Boot · GraphQL · PostgreSQL · Angular · Docker

---

### 🎮 [The Mana World para Ubuntu 26.04](https://github.com/rodolfo99/The-Mana-World-Ubuntu-26.04)

Adaptación del cliente **Mana** y el servidor **TMWA** para jugar en Ubuntu 26.04, con scripts de instalación, administración local y una primera traducción automática al español de los diálogos de NPC. Basado en las fuentes abiertas originales; la traducción requiere revisión.

**Tecnologías:** C++ · SDL2 · CMake · Bash · Git · Docker Compose

---

### ⚔️ [Aincrad — SAO Aincrad Online MMORPG](https://github.com/rodolfo99/SAO-Aincrad-online-mmrpg)

Proyecto semilla de un **MMORPG 3D inspirado en Sword Art Online**, con servidor autoritativo Java/Spring Boot, cliente web Angular/Three.js y cliente de escritorio **JavaFX + jMonkeyEngine/OpenGL**. Ambos clientes comparten servidor, cuentas, personajes, chat y reglas de juego. Incluye dos pisos jugables, personajes personalizables, cinco razas, clases y especialidades, combate, progresión y PvP con ciudadanía.

- **Cuentas y administración:** registro e inicio de sesión, recuperación por correo y panel root para editar mundo, personajes y catálogos.
- **Economía y oficios:** bolsa persistente, recolección, herrería, sastrería y mercado con compra de armas, ropa y armaduras y venta de recursos.
- **NPC con IA:** integración configurable con Spring AI y Ollama, opcional para jugar.
- **Publicado en GitHub:** fuentes, JAR v0.2.0, Angular compilado, recursos originales, scripts y configuración Docker en `main` desde el 29 de septiembre de 2026.
- **Cliente Java Desktop 0.1.0 publicado:** `client-java/`, fuentes, recursos, pruebas, guías y scripts integrados como carpeta normal en `main` el 30 de septiembre de 2026. Añade renderizado OpenGL con sombras, SSAO y bloom, y administración root nativa; conserva la convivencia con Angular.
- **Ejecución documentada:** arranque con Java 17/21, puerto alternativo 8081, proxy Angular, Docker Compose y reconstrucción con Maven/Node.js.

**Guías:** [Instalación y puerto 8081](https://github.com/rodolfo99/SAO-Aincrad-online-mmrpg/blob/main/docs/ARRANQUE-Y-PUERTOS.md) · [Publicación y actualización](https://github.com/rodolfo99/SAO-Aincrad-online-mmrpg/blob/main/docs/PUBLICACION.md) · [Operación](https://github.com/rodolfo99/SAO-Aincrad-online-mmrpg/blob/main/docs/OPERACION.md) · [Pruebas y límites del servidor/web](https://github.com/rodolfo99/SAO-Aincrad-online-mmrpg/blob/main/docs/VALIDACION.md) · [Uso del cliente Java](https://github.com/rodolfo99/SAO-Aincrad-online-mmrpg/blob/main/client-java/README.md) · [Funciones, gráficos y validación Java](https://github.com/rodolfo99/SAO-Aincrad-online-mmrpg/blob/main/docs/CLIENTE-JAVA.md) · [Fuentes Java y estado publicado](https://github.com/rodolfo99/SAO-Aincrad-online-mmrpg/blob/main/README-FUENTES-JAVA.md)

**Estado — servidor v0.2.0 y cliente Java Desktop 0.1.0:** prototipo fan funcional de dos pisos, con gráficos propios y estilo 3D estilizado. Partida completa con el cliente web en Ubuntu 26.04 realizada y confirmada por el usuario el 29 de septiembre de 2026. El cliente Java tiene comprobaciones documentadas de compilación, contratos y convivencia visual con Angular en Linux x86_64 con Mesa/OpenGL por software; no se presenta esa partida web como validación completa de Java. Siguen pendientes las pruebas de escala masiva y la validación gráfica Java en GPU física y Windows/macOS.

**Tecnologías:** Java · Spring Boot · Angular · Three.js · JavaFX · jMonkeyEngine · OpenGL · Spring AI · Ollama · Maven · Docker Compose

---

## 🧰 Tecnologías

### Backend

![Java](https://img.shields.io/badge/Java-007396?logo=openjdk&logoColor=white)
![Spring](https://img.shields.io/badge/Spring-6DB33F?logo=spring&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?logo=springboot&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?logo=graphql&logoColor=white)

### Frontend

![Angular](https://img.shields.io/badge/Angular-DD0031?logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)

### Datos y búsqueda

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?logo=neo4j&logoColor=white)
![Apache Solr](https://img.shields.io/badge/Apache%20Solr-D9411E?logo=apache-solr&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

### Semantic Web & bibliotecas

`RDF` · `SPARQL` · `GraphDB` · `RDF4J` · `Apache Jena` · `MARC21` · `BIBFRAME` · `JSON-LD`

### DevOps y herramientas

![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)

---

## 📌 Portafolio

| Proyecto | Enfoque | Tecnologías principales |
|---|---|---|
| [Marc2BF](https://github.com/rodolfo99/Marc2BF) | MARC21 → BIBFRAME | Java, RDF, BIBFRAME, Docker |
| [BiblioFrame](https://github.com/rodolfo99/bibliocatalogador) | Catalogación BIBFRAME, edición MARC21, gestión bibliotecaria, repositorio digital y OPAC | Java, Spring Boot, Angular, PostgreSQL, RDF, Docker Compose |
| [Lúmina](https://github.com/rodolfo99/catalogadorbusc) | Búsqueda semántica y recomendación de libros por contenido y filtrado colaborativo | Spring Boot, Angular, PostgreSQL, pgvector, Ollama, Docker Compose |
| [SIABUC Helpdesk](https://github.com/rodolfo99/helpdesk-siabuc) | Tickets y SLA, pólizas, bolsas de tiempo por licencia y configuración SMTP | Java, Spring Boot, Angular, PostgreSQL, Docker Compose |
| [Spring Data GraphDB](https://github.com/rodolfo99/Spring-Data-GraphDB) | Web Semántica / RDF | Spring Boot, GraphDB, RDF4J, Angular |
| [CRUD Solr](https://github.com/rodolfo99/CRUD-Solr-con-cliente-angular) | Búsqueda | Spring Boot, Apache Solr, Angular |
| [CRUD Neo4j](https://github.com/rodolfo99/CRUD-LIBROS-NEO4J) | Grafos | Spring Data Neo4j, Neo4j, Angular |
| [CRUD PostgreSQL](https://github.com/rodolfo99/CRUD-PostgreSQL-Libros-con-cliente-angular) | Base de datos relacional | Spring Data JPA, PostgreSQL, Angular |
| [CRUD GraphQL](https://github.com/rodolfo99/crud-GraphQL-con-cliente-angular) | API GraphQL | Spring GraphQL, PostgreSQL, Angular |
| [The Mana World para Ubuntu 26.04](https://github.com/rodolfo99/The-Mana-World-Ubuntu-26.04) | MMORPG cliente/servidor con diálogos NPC en español (traducción preliminar) | C++, SDL2, CMake, Bash, Docker Compose |
| [Aincrad — SAO Aincrad Online MMORPG](https://github.com/rodolfo99/SAO-Aincrad-online-mmrpg) | Semilla MMORPG 3D con clientes web y Java, dos pisos, mundo editable, economía y NPC con IA opcional | Java, Spring Boot, Angular, Three.js, JavaFX, jMonkeyEngine, OpenGL, Spring AI, Ollama, Docker Compose |

---

## 🔍 Perfil técnico

Palabras clave respaldadas por los proyectos enlazados:

**Ingeniería de software · Java · Spring Boot · Angular · TypeScript · APIs REST · GraphQL · PostgreSQL · Apache Solr · Neo4j · GraphDB · Web Semántica / Semantic Web · RDF · RDF4J · SPARQL · MARC21 · BIBFRAME · Docker Compose · Maven**

En **Lúmina** uso Qwen3 Embedding con Ollama para representar cada libro como un vector. Con **pgvector** calculo la similitud del coseno en PostgreSQL. Si Ollama no está disponible, el recomendador compara las palabras de las fichas mediante **TF-IDF**.

**Integración de modelos de lenguaje (LLM):** Spring AI · Ollama, aplicada a diálogos de NPC en el prototipo Aincrad.

---

<div align="center">

### Construyendo proyectos para aprender, documentar y compartir soluciones técnicas.

**GitHub:** [github.com/rodolfo99](https://github.com/rodolfo99)

</div>


# LlaneraDB 🎵 [V.1.0]

**LlaneraDB** es una plataforma de preservación y difusión digital dedicada a la música llanera venezolana. Diseñada bajo una arquitectura de **Soberanía de Datos**, este sistema elimina la dependencia de infraestructuras externas críticas para garantizar la longevidad del patrimonio cultural.

---

## 🚀 Arquitectura Técnica

El proyecto se aleja de los desarrollos convencionales basados en bases de datos relacionales pesadas, optando por un enfoque **JAMstack**:

* **Core:** [Astro.js](https://astro.build/) (Framework de islas para rendimiento máximo).
* **Data Source:** Archivos JSON locales (Arquitectura de datos estáticos).
* **Streaming:** Integración con la API de YouTube para el consumo de medios.

## 🛠️ Características Principales

1.  **Directorio Cinematográfico:** Interfaz inspirada en plataformas de streaming con efectos de revelado de color en categorías.
2.  **Buscador Táctico:** Filtrado en tiempo real de géneros, artistas y obras sin recargas de página.
3.  **Reproductor Integrado:** Sistema de control global que permite la escucha continua mientras se navega el catálogo.
4.  **Latencia 0:** Al no consultar bases de datos externas en tiempo real, la navegación es instantánea.

## 📁 Estructura del Proyecto

```text
src/
├── components/     # Componentes modulares (Player, Card, etc.)
├── data/           # El núcleo: musica.json (Base de datos local)
├── layouts/        # Estructura base del sitio
└── pages/          # Rutas dinámicas y estáticas

```

## 👥 Equipo de Desarrollo

* **Ing. Karina J. Hernández V.** - *Fundadora / Desarrolladora*. Ingeniera en Sistemas / Docente UNERG.
* **Juan P. González L. P.** - *Colaborador / Desarrollador*. Estudiante de Ingeniería en Informática UNERG.

## 📝 Instalación y Uso

1. Clonar el repositorio.
2. Instalar dependencias:
```bash
npm install

```


3. Iniciar el entorno de desarrollo:
```bash
npm run dev

```



---

**LlaneraDB — 2026** *Preservando la esencia del llano, un bit a la vez.*

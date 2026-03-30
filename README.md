
# LlaneraDB [V.1.0]

**LlaneraDB** es una plataforma de preservación y difusión digital dedicada a la música llanera venezolana. Diseñada bajo una arquitectura de **Soberanía de Datos**, este sistema elimina la dependencia de infraestructuras externas críticas para garantizar la longevidad del patrimonio cultural.

---

## Arquitectura Técnica

El proyecto se aleja de los desarrollos convencionales basados en bases de datos relacionales pesadas, optando por un enfoque **JAMstack**:

* **Core:** [Astro.js](https://astro.build/) (Framework de islas para rendimiento máximo).
* **Data Source:** Archivos JSON locales (Arquitectura de datos estáticos).
* **Streaming:** Integración con la API de YouTube para el consumo de medios.

## Características Principales

1. Seleccion Humana de Repertorio musical
2. Interfaz minimalista y facil de utilizar
3. Inofmracion y creditos de los artistas

## Estructura del Proyecto

```text
src/
├── components/     # Componentes modulares (Player, Card, etc.)
├── data/           # El núcleo: musica.json (Datos de Canciones)
├── layouts/        # Estructura base del sitio
└── pages/          # Rutas dinámicas y estáticas

```

## Datos de canciones 

```json
  {
    "id": "identificacion tipo slug",
    "titulo": "titulo de la categoria",
    "descripcion": "descripcion detallada de la categoria",
    "caracteristicas": "carecteristicas propias del genero musical",
    "historia": "historia y descenlace",
    "portada": "url de imagen",
    "alt-portada": "texto alternativo de portada",
    "canciones": [ // array de canciones
      { 
        "titulo": "titulo de la cancion",
        "artista": "autor de la cancion", 
        "youtubeId": "id de youtube" 
      }
      ]
```

## Equipo de Desarrollo

* **Ing. Karina J. Hernández V.** - *Fundadora / Desarrolladora*. Ingeniera en Sistemas / Docente UNERG.
* **Juan P. González L. P.** - *Colaborador / Desarrollador*. Estudiante de Ingeniería en Informática UNERG.

## Instalación y Uso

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

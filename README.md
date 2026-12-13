# Practica_Optativa

Pequeño proyecto de uso de Git y GitHub para la asignatura optativa del grado superior en ASIR.

## Índice

- [Instalación](#instalación)
- [Estructura](#estructura)
- [Mejoras](#mejoras)
- [Control de versiones](#control-de-versiones)

## Instalación

El proyecto está disponible en el siguiente repositorio: https://github.com/Achere7/Practica_Optativa

Para obtenerlo y visualizarlo:

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/Achere7/Practica_Optativa.git
   ```

2. Entrar en la carpeta del proyecto:

   ```bash
   cd Practica_Optativa
   ```

3. Abrir el archivo `index.html` con un navegador web (doble clic sobre el archivo o desde el menú "Abrir archivo" del navegador).

También es posible descargar el proyecto como ZIP desde el botón "Code" del repositorio en GitHub.

## Estructura

```text
Practica_Optativa/
├── images/
│   ├── bird1.jpg
│   ├── cat1.jpg
│   └── dog1.jpg
├── index.html
└── README.md
```

- `images/`: directorio con las imágenes que se muestran en la galería (`bird1.jpg`, `cat1.jpg` y `dog1.jpg`).
- `index.html`: página principal del proyecto. Contiene la galería de imágenes y el formulario de contacto.
- `README.md`: documentación del proyecto.

## Mejoras

1. **Index básico:** creación de la página principal `index.html`, que sirve de base del proyecto.
2. **Galería de imágenes:** incorporación de las imágenes del directorio `images/`, cada una con su descripción alternativa (atributo `alt`).
3. **Formulario de contacto:** añadido a la página principal para que el usuario pueda enviar un mensaje.

## Control de versiones

### Utilidad de Git

Git es un sistema de control de versiones distribuido. Registra los cambios realizados en los archivos de un proyecto a lo largo del tiempo, lo que permite recuperar versiones anteriores, saber qué se modificó y cuándo, y trabajar en paralelo con otras personas sin pisar su trabajo. Por ejemplo, si al añadir el formulario de contacto se rompe el `index.html`, se puede volver al último commit que funcionaba.

### Diferencia entre Git y GitHub

Git es la herramienta que se instala en el equipo y gestiona el historial de cambios en local, sin necesidad de conexión. GitHub es una plataforma web que aloja repositorios Git en la nube y añade funciones de colaboración, como Pull Requests, Issues o control de permisos. Git puede usarse sin GitHub, y existen alternativas a GitHub como GitLab o Bitbucket.

### Ventajas de trabajar con ramas

Una rama es una línea de desarrollo independiente dentro del mismo repositorio. Permite desarrollar o probar cambios sin afectar a la versión estable (`main`), trabajar en varias tareas a la vez, revisar los cambios antes de integrarlos y descartar una idea fallida sin consecuencias. Por ejemplo, el formulario de contacto podría desarrollarse en una rama propia y fusionarse con `main` solo cuando funcione.
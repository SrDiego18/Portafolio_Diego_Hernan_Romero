# Portafolio Personal — Diego Hernán Romero

Proyecto de la **Guía de Laboratorio No. 1 de Ingeniería Web I**.

## Objetivo

Construir un portafolio personal usando HTML5 semántico y CSS Flexbox,
con un diseño responsivo que funcione en móvil, tableta y escritorio.

## Características

- HTML5 semántico: `header`, `nav`, `main`, `section`, `article`, `aside` y `footer`.
- Un único elemento `main`.
- Navegaciones diferenciadas con `aria-label`.
- Formulario con `label` asociado mediante `for` / `id`.
- Diseño realizado únicamente con HTML y CSS.
- Layout principal desarrollado con Flexbox.
- Tres comportamientos responsivos:
  - Móvil: menos de 600 px — 1 columna.
  - Tableta: desde 600 px — composición de 2 columnas.
  - Escritorio: desde 900 px — 3 columnas.
- Logo de la Universidad Manuela Beltrán.
- Enlaces a dos proyectos reales publicados en GitHub.

## Proyectos mostrados

1. **ChatProject — Guía 8**
   - Java
   - Sockets TCP
   - Hilos
   - Swing
   - Git / GitHub
   - https://github.com/SrDiego18/ChatProject_Guia8

2. **Laboratorio 5 — Figuras POO**
   - Programación Orientada a Objetos
   - Modelado de figuras
   - Java
   - GitHub
   - https://github.com/SrDiego18/Laboratorio5_FigurasPOO

## Estructura

```text
Portafolio_Diego_Hernan_Romero/
├── index.html
├── css/
│   └── style.css
├── img/
│   └── logo-umb.png
├── evidencias/
│   └── README.md
├── .gitignore
└── README.md
```

## Cómo abrirlo en Visual Studio Code

1. Extrae el archivo ZIP.
2. Abre Visual Studio Code.
3. Selecciona **Archivo > Abrir carpeta**.
4. Selecciona `Portafolio_Diego_Hernan_Romero`.
5. Abre `index.html`.
6. Si tienes Live Server: clic derecho sobre `index.html` > **Open with Live Server**.

## Validaciones antes de entregar

### W3C

Validar `index.html` y guardar una captura del resultado.

### WAVE

Abrir la página en el navegador, ejecutar WAVE y guardar una captura donde
se puedan verificar los landmarks y las etiquetas del formulario.

### Capturas requeridas

Guardar en `evidencias/`:

- `01-movil.png`
- `02-tableta.png`
- `03-escritorio.png`
- `04-validacion-w3c.png`
- `05-validacion-wave.png`

## Sugerencia de commits

```bash
git init
git add .
git commit -m "feat: crear estructura semantica del portafolio"

git add .
git commit -m "style: implementar diseño responsivo con flexbox"

git add .
git commit -m "docs: agregar evidencias y documentacion del proyecto"
```

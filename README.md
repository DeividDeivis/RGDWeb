# Rosario GameDevs — sitio web

Landing page de la asociación Rosario GameDevs (RGD).

## Stack
- **HTML5 + CSS3 + JavaScript** (sin frameworks ni build).
- Se sube tal cual a cualquier hosting estático o compartido.

## Estructura
```
/
├── index.html            Página principal (todas las secciones)
├── assets/
│   ├── css/styles.css    Estilos (tokens de marca arriba de todo)
│   ├── js/main.js        Menú mobile, sección activa, año del footer
│   ├── img/
│   │   └── logo/         Logos en SVG extraídos del manual de marca
│   └── fonts/            Para Gotham (si se consigue licencia web)
└── README.md
```

## Ver el sitio en local
Abrir `index.html` en el navegador, o levantar un servidor:
```
python -m http.server 8000
```
y entrar a http://localhost:8000

## Marca
- Naranja `#F15A18` (Pantone Orange 21 C) · Gris `#4C4C4C` (Pantone Cool Gray 11 C)
- Tipografía institucional: Gotham. En la web se usa **Montserrat** como reemplazo libre.

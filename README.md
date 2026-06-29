# Mi Serie Favorita

Proyecto web estático sobre la serie coreana "Aquel año nuestro".

## Descripción

Este proyecto presenta una página principal con información general de la serie y tarjetas de los personajes principales, además de páginas individuales para cada actor y una página de registro.

## Estructura del proyecto

- `miseriefavorita/index.html`: Página principal con navegación, descripción, imagen de la serie y tarjetas de personajes.
- `miseriefavorita/css/bootstrap.min.css`: Archivo CSS de Bootstrap usado para estilos.
- `miseriefavorita/css/style.css`: Estilos personalizados del sitio.
- `miseriefavorita/IMG/`: Carpeta de imágenes utilizadas en el sitio.
- `miseriefavorita/pages/ChoiWoo-shik.html`: Página del personaje Choi Woo-shik.
- `miseriefavorita/pages/Kim Sung-cheol.html`: Página del personaje Kim Sung-cheol.
- `miseriefavorita/pages/KimDa-mi.html`: Página del personaje Kim Da-mi.
- `miseriefavorita/pages/RohJeong-eui.html`: Página del personaje Roh Jeong-eui.
- `miseriefavorita/pages/registro.html`: Página con registro de personajes y formulario.

## Estructura de carpetas

```
miseriefavorita/
├── index.html
├── css/
│   ├── bootstrap.min.css
│   └── style.css
├── IMG/
│   ├── actor1.jpg
│   ├── actor2.jpg
│   ├── actor3.jpg
│   ├── actor4.webp
│   ├── serie favorita.jpg
│   └── img/
└── pages/
    ├── ChoiWoo-shik.html
    ├── Kim Sung-cheol.html
    ├── KimDa-mi.html
    ├── RohJeong-eui.html
    └── registro.html
```

## Características

- Navegación entre la página principal y las páginas de personajes.
- Diseño responsive usando Bootstrap y CSS personalizado.
- Páginas individuales con ficha de personaje y frase destacada.
- Página de registro con tabla de personajes y formulario.

## Tecnologías utilizadas

- HTML5
- CSS3
- Bootstrap 5
- Imágenes WebP / JPG
- Navegación estática con enlaces entre páginas

## Cómo abrir el proyecto

1. Abre la carpeta `miseriefavorita` en tu navegador.
2. Abre el archivo `index.html`.
3. Navega usando los enlaces del menú.

## Recomendaciones

- Usa un servidor local si quieres probar el sitio correctamente, por ejemplo con Python:

```bash
cd miseriefavorita
python -m http.server 8000
```

Luego abre `http://127.0.0.1:8000` en el navegador.

## Autor

- Desarrollado por Rachell Baires - 2026

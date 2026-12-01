# 🪄 El Sombrero Seleccionador — mini juego de Hogwarts

Un mini juego familiar **en español** para descubrir qué casa de Hogwarts encaja más contigo. Consta de 10 preguntas, una asignación de casa, porcentajes de afinidad, un diploma descargable y opción de compartir el resultado.

## 🚀 Publicarlo gratis en GitHub Pages (sin programar)

1. En [GitHub](https://github.com/new), crea un repositorio público, por ejemplo `sombrero-seleccionador`.
2. Descarga el archivo ZIP del proyecto y **descomprímelo**. No subas el ZIP sin extraer: GitHub Pages necesita el archivo `index.html`.
3. En tu repositorio, ve a **Add file → Upload files**. Sube directamente `index.html`, `README.md`, `.nojekyll` y la carpeta `assets` al nivel principal del repositorio. Confirma los cambios con **Commit changes**. Si GitHub no te permite seleccionar la carpeta, arrastra los archivos y carpetas desde el explorador de tu ordenador o sube `index.html` primero (funciona por sí solo si omites el favicon).
4. Ve a **Settings → Pages**. En **Build and deployment**, elige **Source: Deploy from a branch**. Selecciona la rama `main`, la carpeta `/(root)` y pulsa **Save**.
5. Una vez desplegado, el juego estará en:

   `https://TU-USUARIO.github.io/sombrero-seleccionador/`

   Sustituye `TU-USUARIO` y, si usas otro nombre de repositorio, también el nombre final.

### Probarlo antes de publicarlo

Abre `index.html` con doble clic en tu ordenador. No necesita instalar nada, ni servidor, ni conexión a internet para jugar. Cuando lo alojes en GitHub Pages, el botón **Compartir resultado** también incluirá la dirección pública del juego.

## 📁 Archivos

```text
sombrero-seleccionador/
├── index.html           # Juego completo (HTML, CSS y JavaScript)
├── assets/
│   └── favicon.svg      # Icono de la pestaña
├── .nojekyll            # Publicación estática sin Jekyll
└── README.md            # Estas instrucciones
```

## 🎮 Cómo funciona

- Introduce un nombre o deja el campo vacío.
- Responde a 10 preguntas (una opción por pregunta).
- El resultado muestra tu casa y tu afinidad por cada una de las cuatro casas.
- Guarda tu diploma en PNG o comparte el resultado con amigos.
- Repite el juego para otros participantes de la familia.

La puntuación asigna 3 puntos a la casa principal y 1 punto a la secundaria de cada respuesta. Si hay empate, se resuelve tomando la última respuesta cuya casa principal esté empatada. Es solo un juego, no un test oficial.

## 🔧 Editarlo

Todo el juego está dentro de `index.html` y no utiliza librerías externas. Puedes cambiar las preguntas en la constante `questions`, los textos y descripciones en `houses` y los estilos al principio del archivo.

## ℹ️ Aviso

Proyecto de fans no oficial e independiente, inspirado en el universo ficticio de Harry Potter. No está afiliado ni respaldado por sus titulares de derechos.

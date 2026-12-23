# LEVEL UP: cómo publicarla e instalarla

## Antes de empezar
En la app que usás en Claude, andá a Ajustes > Exportar JSON y guardá el archivo. El progreso no pasa solo a la versión nueva.

## Publicar gratis con GitHub Pages
GitHub pide una edad mínima; si sos menor, hacé la cuenta con un adulto.
1. Descomprimí el ZIP.
2. Entrá a github.com, creá un repositorio **público** llamado `level-up`.
3. Elegí "uploading an existing file" (o Add file > Upload files) y arrastrá TODO lo que está adentro de la carpeta, incluidas `icons` y `fonts`. `index.html` tiene que quedar en la raíz. Tocá "Commit changes".
4. Settings > Pages > Source: "Deploy from a branch", rama `main`, carpeta `/ (root)`, Save.
5. Esperá unos minutos. La dirección es `https://TU-USUARIO.github.io/level-up/`.

## Instalar (los nombres de los menús pueden variar un poco)
- **Windows 10, Chrome:** abrí la dirección y tocá el ícono de instalar de la barra, o menú ⋮ > "Instalar".
- **Windows 10, Edge:** menú ⋯ > Aplicaciones > "Instalar este sitio como una aplicación".
- **Android, Chrome:** menú ⋮ > "Instalar app" o "Agregar a la pantalla principal" > Instalar.

Abrila una vez con internet; después funciona sin conexión. Luego importá tu copia en Ajustes.

## Tus datos
- Se guardan en cada dispositivo y navegador. Windows y Android NO se sincronizan: para pasar el progreso, exportá en uno e importá en el otro (reemplaza lo que haya).
- Borrar los datos del sitio o del navegador borra el progreso. Exportá una copia por semana.
- El código publicado es público; tu progreso y diario no se suben. La copia JSON incluye el diario: guardala en privado.

## Actualizar
Subí los archivos cambiados y en `sw.js` pasá `levelup-v1` a `levelup-v2`. Cerrá y volvé a abrir la app (a veces dos veces).

## Probar en la PC sin publicar
En la carpeta: `python -m http.server 8000` y abrí http://localhost:8000. Abrir `index.html` con doble clic no permite instalarla.

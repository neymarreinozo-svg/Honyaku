Honyaku

Mesa de trabajo para traducir manga del japonés al español latino. Es un solo archivo (index.html), gratis y sin cuenta.

Publicarla gratis desde el celular (GitHub Pages)

1. Entra a github.com desde el navegador e inicia sesión (o crea una cuenta gratis).
2. Crea un repositorio nuevo, público, con el nombre honyaku.
3. En el repositorio elige Add file → Upload files y sube index.html. Confirma con Commit changes.
4. Ve a Settings → Pages. En Branch elige main y la carpeta / (root), y guarda.
5. En uno o dos minutos tendrás tu app en https://TU-USUARIO.github.io/honyaku/.
6. Ábrela en el navegador y usa Compartir → Agregar a pantalla de inicio para tenerla como app.

Cómo se usa

• Cargar imagen: elige la página del manga.
• Leer texto: activa el modo, arrastra un rectángulo sobre una burbuja y se crea una línea con el japonés leído. Desactiva el modo para mover la página.
• Marcar burbuja: deja un número sin leer texto.
• Toca una palabra bajo el japonés para ver su significado.
• Borrador da una traducción automática de apoyo. Jisho y DeepL abren el servicio con tu texto.
• El glosario sugiere tus traducciones cuando el término aparece en una línea.
• Copiar traducción reúne todas las líneas numeradas.

Qué usa

• OCR: Tesseract.js con los modelos jpn y jpn_vert.
• Segmentación de palabras: kuromoji.
• Diccionario: API de Jotoba (español cuando existe, inglés si no).
• Borrador: MyMemory (límite diario gratuito, textos cortos).

Todo se descarga de internet la primera vez, así que necesita conexión. Tus líneas y glosario se guardan en el navegador del dispositivo.

Límites

• El OCR falla con letra muy estilizada, efectos o fondos cargados. Corrige siempre el japonés.
• El borrador automático pierde tono y contexto. Úsalo solo como base.
• Si la imagen se recarga, hay que volver a cargarla; las líneas se conservan.

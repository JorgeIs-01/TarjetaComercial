# Tarjeta digital JIS Solutions

## Personalizar

1. Abre `index.html`.
2. Modifica el objeto `PROFILE`:
   - `name`, `title`, `company`
   - `phoneDisplay`, `phoneIntl`, `whatsapp`, `email`
   - `website`, `linkedin`, `instagram`, `address`, `mapsUrl`
3. Sustituye `FORM_ENDPOINT` por tu endpoint (opcional):
   - Formspree: URL HTTPS terminada en tu formulario.
   - Google Apps Script: URL Web App publicada.
   - EmailJS: puede requerir una integración adicional en JavaScript.
4. Cambia los metadatos Open Graph y el título en el `<head>`.
5. Sustituye los textos de servicios si hace falta.

Los datos enviados se guardan en `localStorage` bajo `jis-leads`. El navegador también genera un `.vcf` compatible con agendas de móviles.

## Grabar en un chip NFC

1. Publica primero el sitio y obtén una URL HTTPS definitiva.
2. Instala **NFC Tools** en Android o iPhone.
3. Elige **Escribir** > **Añadir registro** > **URL/URI**.
4. Pega la URL definitiva, por ejemplo: `https://usuario.github.io/tarjeta/`.
5. Pulsa **Escribir** y acerca el chip NFC.

Puedes añadir parámetros UTM al grabar el chip, por ejemplo:

`https://usuario.github.io/tarjeta/?utm_source=nfc&utm_medium=tarjeta&utm_campaign=fraga`

## Hosting gratuito

### GitHub Pages

1. Crea un repositorio público y sube `index.html`.
2. Ve a **Settings** > **Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**.
4. Elige `main` y `/ (root)`; pulsa **Save**.
5. La URL aparecerá en la página de Pages.

### Netlify

1. Entra en Netlify y pulsa **Add new project**.
2. Arrastra la carpeta del proyecto, o conecta el repositorio.
3. No necesitas comando de compilación ni directorio de salida.
4. Netlify publicará el archivo `index.html` con HTTPS.

### Vercel

1. Importa el repositorio desde Vercel.
2. Conserva la opción de proyecto estático.
3. Como directorio raíz usa `.` y no indiques framework.
4. Publica y usa el dominio HTTPS proporcionado.

## Rendimiento

El proyecto usa HTML, CSS y JavaScript sin framework. Inter y el QR externo son recursos que se solicitan bajo demanda o desde CDN. Para una carga aún más rápida, elimina Google Fonts si ya tienes tipografía local y aloja una imagen de perfil real en el repositorio.

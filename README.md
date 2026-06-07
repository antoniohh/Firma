# Firma

Firma de correo electrónico profesional para **Antonio Horrillo Horrillo**.

## Características

- 📧 **Dos versiones sincronizadas**: una optimizada para Gmail y otra para Outlook, con la misma estructura y diseño.
- 🎨 **HTML estático con CSS inline**: todo el estilo está incrustado en línea para garantizar la compatibilidad con clientes de correo.
- 📊 **Maquetación basada en tablas**: necesaria para que los clientes de correo rendericen correctamente la firma.
- 🚫 **Sin JavaScript, CSS externo ni Markdown**: restricciones propias de las firmas de correo electrónico.
- 🖼️ **Iconos sociales**: en Gmail se sirven como SVG desde jsdelivr CDN; en Outlook como PNG desde raw.githubusercontent.com.
- 📸 **Foto de perfil**: misma URL en ambas versiones, servida desde raw.githubusercontent.com.
- 🔤 **Fuente tipográfica**: Futura, Century Gothic o sans-serif como fallback.
- 📦 **Sin dependencias, build, tests ni CI**: proyecto puramente estático.
- 📄 **Licencia Apache 2.0**.

## Archivos

| Archivo | Propósito |
|---|---|
| `signature_gmail_2026.htm` | Firma para Gmail |
| `signature_outlook_2026.htm` | Firma para Outlook |
| `assets/img/` | Iconos e imágenes PNG |

## Uso

Abrir el archivo `.htm` correspondiente en un navegador y copiar el contenido HTML en el editor de firmas del cliente de correo.

## Mantenimiento

- 🔄 Ambos archivos deben mantenerse sincronizados (mismo diseño, tipografía y estructura).
- 🖼️ Al actualizar un icono: reemplazar el PNG en `assets/img/`, confirmar en git y la URL de raw.githubusercontent.com se actualiza automáticamente.
- 🌿 Rama única `main` con historial lineal. Remoto en `github.com/antoniohh/Firma.git`.

## Control de Cambios

### v1.0.1 (2026-06-08)

- 🐛 Corregido `mailto` en Gmail (apuntaba a outlook.com).
- 🖼️ Unificada la foto de perfil en raw.githubusercontent.com para ambas versiones.
- 🔗 Sustituidas las URLs de iconos en Outlook por raw.githubusercontent.com.
- 📝 Añadidos README.md y AGENTS.md.
- 🧹 Limpiados iconos no utilizados en `assets/img/`.

### v1.0.0

- Lanzamiento inicial.

## Autor

**Antonio Horrillo Horrillo** — [antoniohh](https://github.com/antoniohh)

- 🌐 Web: [antoniohorrillo.com](https://www.antoniohorrillo.com)
- 🐦 X: [@tuanhorrillo](https://x.com/tuanhorrillo)
- 💼 LinkedIn: [antoniohh](https://es.linkedin.com/in/antoniohh)
- 📧 Gmail: [antoniohh76@gmail.com](mailto:antoniohh76@gmail.com)
- 📧 Outlook: [antoniohh76@outlook.com](mailto:antoniohh76@outlook.com)

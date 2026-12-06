# Guía rápida: Claude Code para este proyecto

## 1. Qué es Claude Code

Es un asistente de programación. Le dices en español lo que quieres ("hazme una web para una barbería con reservas por WhatsApp") y él escribe el código, lo prueba y lo sube a GitHub. Tú decides qué se hace y revisas el resultado.

Lo puedes usar de tres formas:

- **En la web o en la app de Claude** (lo que estás usando ahora): no necesitas instalar nada.
- **En la terminal**: `npm install -g @anthropic-ai/claude-code` y luego `claude` dentro de una carpeta.
- **En VS Code**: instalando la extensión "Claude Code".

## 2. Cómo pedir bien las cosas

Un buen pedido tiene tres partes:

1. **Qué**: "una landing page para un restaurante de comida típica en Guayaquil".
2. **Para quién**: "clientes que buscan almorzar cerca, la mayoría desde el celular".
3. **Qué debe lograr**: "que escriban por WhatsApp o lleguen con Google Maps".

Después pide cambios concretos: "el botón de WhatsApp más grande", "cambia los colores a verde y blanco".

## 3. Skills que ya tienes y cuándo usarlas

Las skills son conocimientos extra que Claude usa solo cuando hacen falta. Estas son las más útiles para vender webs:

| Skill | Para qué sirve aquí |
|-------|---------------------|
| design-taste-frontend | Que las webs se vean profesionales y no "hechas por IA" |
| gsap-animaciones-web | Animaciones al hacer scroll que impresionan al cliente |
| emil-design-eng | Detalles finos de botones, menús y movimientos |
| threejs-3d-web | Efectos 3D, solo si un cliente paga por algo especial |
| cyber-neo | Revisar la seguridad antes de entregar una web |
| humanizer | Que los textos de venta suenen naturales |
| agency-agents | Pedir ayuda a un "experto" en ventas, TikTok o marketing |
| find-skills | Buscar skills nuevas cuando las necesites |

Para usar una, basta con pedirlo: "usa la skill de diseño para mejorar esta página".

## 4. GitHub en 5 palabras

- **Repositorio**: la carpeta del proyecto en la nube (este es `portafolio-webs`).
- **Commit**: una foto guardada de los cambios.
- **Push**: subir esos cambios a GitHub.
- **Branch**: una copia para probar cambios sin romper lo que funciona.
- **Pull request**: pedir que los cambios de un branch se unan al principal.

Claude hace todo esto por ti; con saber qué significa cada cosa es suficiente.

## 5. Publicar las webs gratis

Este repositorio es **privado**. GitHub Pages gratis solo funciona con repositorios públicos, así que hay dos opciones:

- Hacer público el repositorio (Settings → General → Change visibility). Es lo normal para un portafolio.
- Conectar el repositorio a **Vercel** o **Netlify** (gratis), que publican también desde repositorios privados.

## 6. Para aprender IA mientras trabajas

- Pide a Claude que te **explique** el código que escribió: "explícame esta parte como si fuera mi primera web".
- Curso gratis de Anthropic: https://anthropic.skilljar.com (prompting y Claude Code).
- Documentación de Claude Code: https://docs.claude.com/en/docs/claude-code/overview

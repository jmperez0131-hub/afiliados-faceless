# Automatizaciones (en orden de implementación)

Regla: Claude prepara, tú apruebas. Nada se publica ni se envía sin revisión.

## 1. Informe semanal de productos (empezar en semana 3)
- **Qué hace:** cada lunes revisa tendencias del nicho (Google Trends, Mercado Libre tendencias, Amazon Movers & Shakers) y propone 3–5 candidatos con su puntaje según `scoring/matriz.md`. Los crea en Notion con estado **Candidato** y "sin verificar" en lo que no pudo comprobar.
- **Cómo:** tarea programada de Claude Code (fresca en cada ejecución) con el prompt de `prompts/informe-semanal.md`.
- **Límite:** el Mercado de Afiliados de Hotmart exige sesión iniciada; ese paso lo haces tú (10 min) o se hace con el navegador conectado a tu computador.

## 2. Lote de contenido (empezar en semana 3)
- **Entrada:** 3 ángulos aprobados.
- **Salida:** textos de 15 pines, 5 guiones, descripciones, hashtags.
- **Canva (conector):** generar diseños desde la plantilla de marca.
- **Metricool (conector):** crear publicaciones **para revisión**, no publicadas directamente.
- Prompt: `prompts/lote-contenido.md`.

## 3. Correos (semana 4+)
- Redactar el correo semanal a partir del contenido con mejor rendimiento. Queda como borrador para que lo pegues en MailerLite/Brevo.

## 4. Informe de rendimiento (semana 6+)
- **Entrada:** métricas de Metricool (conector) + CSV de ventas de Hotmart (exportado por ti).
- **Salida:** EPC por canal y por ángulo, recomendación de duplicar o cortar, y actualización de estados en Notion.

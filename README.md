# Sala de Agentes

Oficina isométrica con 12 agentes IA. Click en un agente para chatear 1 a 1,
o "Reunión grupal" para que 3 agentes (uno por piso) debatan un tema.

Tiene **voz**: podés hablarle al agente (botón de micrófono) y el agente
puede responderte leyendo en voz alta (botón de altavoz arriba del chat).
La voz usa la Web Speech API nativa del navegador — gratis, sin librerías
ni keys extra. Funciona mejor en Chrome/Edge.

Usa **Gemini** como backend — 100% gratis, sin tarjeta de crédito.

## Correrlo en tu compu (VS Code)

1. Instalá las dependencias:
   ```
   npm install
   ```

2. Conseguí tu API key gratis en https://aistudio.google.com/apikey
   (entrás con tu cuenta de Google, no pide tarjeta)

3. Copiá `.env.example` como `.env.local` y pegá tu key:
   ```
   cp .env.example .env.local
   ```

4. Como el endpoint `/api/agent` es una Vercel Function, para probarlo
   localmente con las funciones funcionando necesitás la CLI de Vercel
   (no `npm run dev` solo, que es únicamente el frontend):
   ```
   npm install -g vercel
   vercel dev
   ```
   Esto te va a preguntar si querés vincular el proyecto — decís que sí
   y elegís tu cuenta. Te abre el proyecto en `http://localhost:3000`
   con el frontend Y el backend funcionando juntos.

   (Si solo querés ver el diseño sin que respondan los agentes, alcanza
   con `npm run dev`, pero las llamadas a `/api/agent` van a fallar
   porque Vite solo no corre funciones serverless.)

## Deploy a Vercel (gratis)

1. Subí este proyecto a un repo de GitHub.
2. Entrá a vercel.com, importá el repo.
3. En la sección de Environment Variables del proyecto en Vercel,
   agregá `GEMINI_API_KEY` con tu key.
4. Deploy. Listo — todo gratis: hosting en Vercel + inferencia en Gemini.

## Sobre la voz

- El micrófono solo aparece si el navegador soporta `SpeechRecognition`
  (Chrome y Edge sí; Firefox no lo soporta bien todavía).
- La lectura en voz alta usa `SpeechSynthesis`, que sí soportan
  prácticamente todos los navegadores modernos.
- Tocás el ícono de altavoz arriba del panel de chat para prender/apagar
  la lectura automática de las respuestas.
- El reconocimiento está en español argentino (`es-AR`). Si notás que
  reconoce mal, podés cambiar el idioma en `useVoice` dentro de
  `src/SalaAgentes.jsx`.

## Sobre el modelo y los límites gratis de Gemini

Este proyecto usa `gemini-2.5-flash`. Los modelos y límites de Gemini
cambian seguido — si en el futuro ves errores de "modelo no encontrado"
o de cuota, chequeá los modelos vigentes en https://ai.google.dev/gemini-api/docs/models
y ajustá el nombre del modelo en `api/agent.js`.

Para uso personal (vos chateando con los agentes), el tier gratis
alcanza de sobra.

## Estructura

- `src/SalaAgentes.jsx` — el componente principal (la UI, el chat y la voz)
- `api/agent.js` — la función serverless que llama a la API de Gemini
  usando tu key (nunca se expone al navegador)
- `src/main.jsx` — entry point de React

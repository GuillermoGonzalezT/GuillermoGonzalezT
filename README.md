<p align="center">
  <img src="assets/header.svg" width="100%" alt="Guillermo González, Full Stack and Mobile Developer"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/guillermo-gonz%C3%A1lez-toscano/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:guillermogonzalez.t24@gmail.com"><img src="https://img.shields.io/badge/Email-guillermogonzalez.t24%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://www.credly.com/badges/91a2b0d8-5896-477a-822f-5f2a6be4ced4/public_url"><img src="https://img.shields.io/badge/IBM-Cybersecurity_Fundamentals-0F62FE?style=for-the-badge&logo=ibm&logoColor=white" alt="IBM Cybersecurity Fundamentals"/></a>
  <a href="https://apps.apple.com/app/id6810349114"><img src="https://img.shields.io/badge/FreeBall_on_iOS-111111?style=for-the-badge&logo=apple&logoColor=white" alt="FreeBall on the App Store"/></a>
  <a href="https://play.google.com/store/apps/details?id=com.freeballapp.freeball"><img src="https://img.shields.io/badge/FreeBall_on_Android-111111?style=for-the-badge&logo=googleplay&logoColor=white" alt="FreeBall on Google Play"/></a>
</p>

<br/>

I'm a Computer Engineering student at Universidad Católica del Uruguay. I like taking an idea all the way to production: designing it, building the app and the backend, publishing it, and then keeping it running for real users. My main project, FreeBall, is live on both app stores with more than 250 players. Security is where I want to take my career: I treat it as part of the product from the first commit, I built intrusion detection and auditing into FreeBall, and I am working toward a role in cybersecurity.

<br/>

## Projects

<a href="https://apps.apple.com/app/id6810349114">
  <img src="assets/freeball.svg" width="100%" alt="FreeBall"/>
</a>

<table>
<tr>
<td width="50%" valign="top">

#### The product

- Map of volleyball courts across Uruguay, with favorites and courts and photos submitted by the community
- Teams, games and friendlies that players can create and join
- Group chats for every team, game and friendly
- Push notifications for game updates and announcements
- Optional Premium subscription with cosmetic perks
- Location stays on the device and is never sent to the server

</td>
<td width="50%" valign="top">

#### The engineering

- Mobile app in React Native and Expo, for iOS and Android
- Supabase backend: PostgreSQL, auth and database functions
- In-app subscriptions validated through RevenueCat
- Web admin dashboard with analytics, moderation, court and photo review, and broadcast announcements
- Terms, privacy policy and account deletion pages on GitHub Pages

</td>
</tr>
</table>

#### Security

| Measure | What it does |
|---|---|
| **Honey tokens** | Decoy records that no legitimate user should ever touch. Any access fires an instant push alert to the admins and lands in a security panel, tagged by origin (app, browser or script). |
| **Role checks in the database** | Every admin operation goes through a database function that verifies the caller's role on the server, never on the client. |
| **Audit trail** | Actions are logged per role, so changes can be traced and permission abuse is easy to spot. |
| **Safe moderation** | Report queue, suspensions and app-wide announcements, with a preview, the exact recipient count and a send history before anything goes out. |

<p>
  <a href="https://apps.apple.com/app/id6810349114">App Store</a> &nbsp;·&nbsp;
  <a href="https://play.google.com/store/apps/details?id=com.freeballapp.freeball">Google Play</a> &nbsp;·&nbsp;
  <a href="https://guillermogonzalezt.github.io/freeball-legal/">Website</a>
</p>

<br/>

<img src="assets/previa.svg" width="100%" alt="Party Night"/>

<p align="center">
  <img src="assets/party-night.gif" width="560" alt="Party Night gameplay: five mini-games played with bots"/>
</p>

A party game for PC where every phone becomes a motion controller. The game runs on a TV or computer, and players join from their phone's browser by scanning a QR code or typing a 4-letter room code. There is no app to install.

In most phone-as-controller party games the phone is just a touchscreen with buttons. Party Night reads the phone's accelerometer and gyroscope instead, so you play with your hands, Wii Remote style: you swing to bowl, raise the phone to shoot in a western duel, or hold it like the hilt of a lightsaber.

**18 mini-games · up to 8 players · 2D and 3D**

| Mini-game | How you play |
|---|---|
| **Lightsaber Duel** | First-person 3D duels. The blade copies the phone's rotation in real time; clash blades to block, and a fast hit does more damage. |
| **Karting** | 3D split-screen race, 5 laps. Hold the phone flat and turn it like a steering wheel. |
| **Bowling** | Hold THROW, swing your arm back and forward, and let go. Twisting the wrist adds spin. Real bowling scoring. |
| **Bartender** | Point the phone at each ingredient in the recipe, then shake it for 5 seconds. First drink served wins. |
| **Duel** | Phone pointed at the floor. When FIRE appears, raise it toward your rival. Too early and you lose the round. |
| **Fishing** | Pull up when a fish bites, then shake to reel it in without snapping the line. |

Also: Beer Pong, Darts, Skeet Shooting, Rhythm, Arm Wrestling, Balloons, Painter, Splash, Spaceships, Hot Bomb, Minigolf and Plinko.

#### Under the hood

- **Godot 4** host game in GDScript, with 2D and 3D mini-games
- **React + TypeScript** web controller (Vite) that streams the phone's motion sensors
- **Node.js WebSocket relay** with rooms, QR codes and an HTTPS tunnel, since iOS only exposes motion sensors to HTTPS pages
- **Remote play:** a reflex test measures each player's stream delay, and timing-based games compensate for it
- **Spectator mode:** friends watch the game live in their browser over **WebRTC**, with about 0.1 to 0.3 s of delay
- Bots that play every mini-game, used for automated testing
- Spanish and English localization

<br/>

<img src="assets/ola.svg" width="100%" alt="Ola!"/>

**Ola!** is an iPhone app to learn Galician from Spanish, built to prepare for my exchange semester at the Universidade de Santiago de Compostela (January to June 2027). Duolingo, the app I already used for languages, has no Galician course, so I made my own. It covers levels A1 to A2 and some B1 readings, and works fully offline. It is distributed through TestFlight as an internal build, and my cousin, who is also going on exchange to Galicia, uses it with me.

#### Where the content comes from

| Source | Used for |
|---|---|
| **Real Academia Galega** | Vocabulary and grammar follow the official Galician standard; the app points to the RAG dictionary for doubts |
| **Celga certificates** (Xunta de Galicia) | Level and order of the lessons, aligned with the CEFR (Celga 1 is A2) |
| **Proxecto Nós** and **HiTZ** | Neural Galician voices (VITS) for about 930 audio clips; open licenses |
| **Apertium** | Open-source machine translation, with unknown words flagged |

The lessons, vocabulary and readings are my own writing, following those references.

#### Under the hood

- **Expo** and **React Native** in **TypeScript**, with Expo Router
- **SQLite** on the device: content tables are rebuilt when the content changes, while the learner's progress is never touched, with versioned schema migrations
- **Spaced repetition** based on SM-2 (Anki's algorithm), written as a pure function and tested on its own
- Written answers ignore case and punctuation but not accents, which change meaning in Galician; an accent-only mistake counts and shows a warning
- Audio pipeline: speech synthesis in WSL with aHoTTS and mp3 encoding in Python, regenerating only new texts
- **EAS** builds for TestFlight and over-the-air updates, plus a custom config plugin to strip an unused push entitlement

<br/>

## Stack

<p>
  <img src="https://skillicons.dev/icons?i=react,ts,js,nodejs,vite,html,css,supabase,postgres,godot,git,github&theme=dark" alt="React, TypeScript, JavaScript, Node.js, Vite, HTML, CSS, Supabase, PostgreSQL, Godot, Git, GitHub"/>
</p>

Also: Expo, SQLite, EAS, RevenueCat, WebSockets, WebRTC, Chart.js, GitHub Pages, App Store Connect and Google Play Console.

<br/>

## Education

| Program | Institution | Year |
|---|---|---|
| **Computer Engineering** (Ingeniería en Informática) | Universidad Católica del Uruguay | 2024 – 2029 |
| **[Cybersecurity Fundamentals](https://www.credly.com/badges/91a2b0d8-5896-477a-822f-5f2a6be4ced4/public_url)** | IBM SkillsBuild | 2026 |
| **[Full Stack Developer](https://v.pok.tech/r/441c97fe-3cce-45e9-877a-520dd424a91b)** | Universidad Católica del Uruguay | 2025 |
| **[Generative and Multimodal AI](https://www.linkedin.com/feed/update/urn:li:activity:7489001229738512384/)** | UCU × Universidad de Buenos Aires, International Week | 2026 |
| **[Building AI Agents](https://www.linkedin.com/feed/update/urn:li:activity:7489001229738512384/)** | UCU × Universidad de Buenos Aires, International Week | 2026 |
| **[Google: Artificial Intelligence and Productivity](https://www.linkedin.com/in/guillermo-gonz%C3%A1lez-toscano/overlay/Certifications/245107177/treasury/)** | Santander | 2025 |

**Languages:** Spanish (native), English (bilingual), Portuguese (professional), Galician (intermediate), Japanese (basic)

<br/>

<p align="center">
  <a href="https://www.linkedin.com/in/guillermo-gonz%C3%A1lez-toscano/">
    <img src="assets/footer.svg" width="100%" alt="Open to internships and junior roles. Connect on LinkedIn."/>
  </a>
</p>

<p align="center">
  <a href="mailto:guillermogonzalez.t24@gmail.com">guillermogonzalez.t24@gmail.com</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/guillermo-gonz%C3%A1lez-toscano/">LinkedIn</a>
</p>

<details>
<summary><b>Leer en español</b></summary>

<br/>

Soy estudiante de Ingeniería en Informática en la Universidad Católica del Uruguay. Me gusta llevar una idea hasta producción: diseñarla, construir la app y el backend, publicarla y mantenerla funcionando para usuarios reales. Quiero orientar mi carrera hacia la ciberseguridad: la trato como parte del producto desde el primer commit y en FreeBall implementé detección de intrusos y auditoría.

**FreeBall.** App para encontrar canchas de vóley, armar equipos y organizar partidos en Uruguay, que reemplaza a los grupos de WhatsApp. La hice solo, de punta a punta: diseño, app en React Native y Expo, backend en Supabase y PostgreSQL, suscripciones con RevenueCat, panel de administración web y publicación en App Store y Google Play. Hoy la usan más de 250 jugadores. En seguridad implementé honey tokens con alertas push, verificación de roles en la base de datos, auditoría por rol y herramientas de moderación con controles antes de cada envío.

**Party Night.** Juego de fiesta para PC donde cada celular es un control de movimiento. El juego corre en una TV o computadora y cada jugador se une desde el navegador del celu escaneando un QR o con un código de sala, sin instalar nada. A diferencia de otros juegos de este estilo, no se juega con botones en la pantalla: el juego lee el acelerómetro y el giroscopio, como un Wii Remote. Tiene 18 minijuegos para hasta 8 jugadores, entre ellos duelos de sable de luz en 3D, karting con pantalla dividida, bolos con swing real y bartender. Está hecho con Godot 4, un control web en React y TypeScript, y un relay en Node.js con WebSockets; además tiene modo espectador por WebRTC y compensación de demora para jugar a distancia.

**Ola!** App para iPhone para aprender gallego desde el español, que hice para preparar mi intercambio en la Universidade de Santiago de Compostela (enero a junio de 2027): Duolingo no tiene curso de gallego. Cubre A1 y A2, con algunas lecturas B1, y funciona sin conexión. El contenido sigue la norma de la Real Academia Galega y el orden de los certificados Celga de la Xunta; los audios usan voces gallegas neuronales del Proxecto Nós y HiTZ. Está hecha con Expo, React Native, TypeScript y SQLite local, con repetición espaciada tipo SM-2, y se distribuye por TestFlight como build interna.

**Formación.** Ingeniería en Informática (UCU, 2024 – 2029), Cybersecurity Fundamentals (IBM SkillsBuild, 2026), certificación Desarrollador Full Stack (UCU, 2025), cursos de IA Generativa y Multimodal y de Construcción de Agentes de IA (Semana Internacional de la ECI, UCU junto con la Universidad de Buenos Aires, 2026), Google: Artificial Intelligence and Productivity (Santander, 2025).

**Contacto.** guillermogonzalez.t24@gmail.com

**Idiomas.** Español (nativo), inglés (bilingüe), portugués (profesional), gallego (intermedio), japonés (básico).

</details>

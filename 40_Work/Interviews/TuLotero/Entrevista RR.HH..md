## Requisitos:

- ### JavaScript:
	- **Interpretado y JIT (Just-In-Time):** No necesitas compilar el código antes de ejecutarlo; el navegador lo lee y lo ejecuta sobre la marcha.
    
	- **Orientado a Objetos y Prototipos:** Utiliza un sistema basado en prototipos en lugar de las clases tradicionales (aunque hoy en día tiene una sintaxis de clases muy cómoda).
    
	- **Monohilo (Single-Threaded):** Ejecuta una sola tarea a la vez, pero gestiona la asincronía de forma brillante gracias al _Event Loop_ (Bucle de Eventos).
    
	- **Multiplataforma:** Funciona en cualquier navegador web y en prácticamente cualquier sistema operativo gracias a entornos como Node.js.

- ### TypeScript:
	- **Tipado Estático Opcional:** Puedes definir explícitamente qué tipo de datos (strings, números, booleanos, objetos, etc.) acepta una variable, función o componente.
    
	- **Transpilación:** Los navegadores no entienden TypeScript. Por eso, el compilador de TypeScript (`tsc`) traduce el código a JavaScript puro (ES5, ES6, etc.) para que funcione en cualquier entorno.
    
	- **Soporte Avanzado de IDEs:** Al conocer los tipos de datos, los editores como VS Code ofrecen un autocompletado inteligentísimo (IntelliSense), refactorización segura y detección de errores al vuelo.
    
	- **Características de POO:** Facilita la Programación Orientada a Objetos mediante interfaces, clases, genéricos y modificadores de acceso (`public`, `private`, `protected`).

- ### Bundlers:
	- **Webpack:** Es un _Module Bundler_. Coge todo tu árbol de dependencias (archivos TypeScript, componentes Angular, SASS, imágenes) y lo transforma en unos pocos archivos de producción (`.js` y `.css`) súper optimizados y minificados.
    
	- **Gulp y Grunt:** Son _Task Runners_. Servían para automatizar tareas repetitivas mediante código (por ejemplo: compilar SASS a CSS, minificar imágenes, mover archivos de una carpeta a otra). Hoy en día están más en desuso en proyectos nuevos porque Webpack o Vite hacen casi todo esto solos.
	
	- **Esbuild** y **Vite** son las herramientas de nueva generación que sustituyen a Webpack para hacer que el desarrollo Frontend sea **hasta 100 veces más rápido**. Mientras que Webpack se vuelve lento a medida que el proyecto crece, estas herramientas mantienen la velocidad instantánea tanto al arrancar el servidor en local como al compilar para producción.
	
	- ### 1. Esbuild (El Músculo)

		- **¿Qué es?** Un empaquetador (_bundler_) y minificador de código ultra rápido.
		    
		- **¿Por qué es tan rápido?** Está escrito en **Go** (un lenguaje compilado) y aprovecha el multihilo del procesador. Webpack es monohilo y está escrito en JavaScript.
		    
		- **En Angular:** A partir de Angular 17, es el motor por defecto que usa el framework por debajo para compilar el código.
		
	- ### 2. Vite (El Entorno Inteligente)
		
		- **¿Qué es?** Un entorno de desarrollo completo (servidor local + herramientas de producción).
		    
		- **¿Por qué es tan rápido en desarrollo?** No empaqueta todo el código al arrancar. Utiliza **Módulos ES nativos (ESM)**: le dice al navegador que cargue solo el archivo exacto que estás editando en ese momento.
		    
		- **¿Cómo se relacionan?** Vite **utiliza Esbuild por debajo** para procesar las dependencias pesadas de `node_modules` en una fracción de segundo.

- ### Service Workers

	- **¿Qué son?** Es un script que el navegador ejecuta en segundo plano, completamente separado de la página web. Actúa como un **intermediario/proxy** entre la aplicación web, el navegador y la red.
	    
	- **¿Qué hacen?** Interceptan las peticiones de red. Pueden cachear recursos (HTML, JS, imágenes) para que la app cargue instantáneamente o sirva contenido guardado si el usuario se queda sin cobertura en el metro.
	    
	- **Para TuLotero:** Es la pieza clave para que la app sea rápida, eficiente y gestione la caché de los sorteos sin saturar el servidor.

- ### Progressive Web Apps (PWA)

	- **¿Qué son?** Páginas web que utilizan tecnologías modernas (como los Service Workers y un archivo llamado `manifest.json`) para ofrecer una **experiencia idéntica a la de una app nativa** de iOS o Android.
	    
	- **¿Qué hacen?** Permiten que el usuario añada la web a la pantalla de inicio de su móvil, eliminan la barra de navegación del navegador, funcionan sin conexión a internet y permiten transiciones fluidas.
	    
	- **Para TuLotero:** Esto les permite tener una "app móvil" instalable directamente desde la web sin depender al 100% de las restricciones de las tiendas de aplicaciones (App Store / Play Store), las cuales a veces ponen trabas a las apps de apuestas y loterías.

- ### Notificaciones Push (Web Push API)

	- **¿Qué son?** Mensajes que se envían desde un servidor externo al navegador del usuario, incluso cuando este **no tiene la página web abierta**.
	    
	- **¿Cómo funcionan?** Se apoyan obligatoriamente en el _Service Worker_. El servidor (backend) envía la alerta, el Service Worker la despierta en el navegador en segundo plano, y la muestra en la pantalla del móvil o PC.
	    
	- **Para TuLotero:** Es su canal principal de comunicación: _"¡Tu boleto ha sido premiado!"_, _"Bote de 100 millones este viernes"_, etc.

- ### SASS: 

	- ### 1. Variables y Mapas (`$variables` y `map-get`)

		- **Qué son:** Permiten almacenar colores, fuentes, tamaños de espaciado o _breakpoints_ en un solo lugar.
		    
		- **Uso Senior:** En lugar de hardcodear colores, creas un mapa de temas. Es superútil para mantener la consistencia de marca de TuLotero (su característico verde, grises, etc.).
		    

	- ### 2. Mixins vs. Extends (`@mixin` y `@extend`)

		- **`@mixin`:** Es como una función reutilizable que puede recibir parámetros (ej. un mixin para crear botones con diferentes colores de fondo o para gestionar _media queries_ de diseño responsive).
		    
		- **`@extend`:** Permite que un selector herede los estilos de otro.
		    
		- **Detalle Senior:** Un Senior sabe que abusar de `@extend` puede inflar el CSS resultante en la compilación si no se usa con selectores de marcador de posición (`%placeholder`), por lo que generalmente se prefieren los `@mixin`.
    

	- ### 3. Módulos y la regla `@use` (SASS Moderno)
	
		- **Uso Senior:** El antiguo `@import` está obsoleto porque cargaba todos los estilos de forma global (lo que provocaba colisiones de nombres). El SASS moderno utiliza `@use` y `@forward`, lo que permite encapsular los estilos como si fueran módulos de TypeScript, cargando solo lo que cada componente Angular necesita.

	- ### 1. Variables SASS (`$variable`) ➡️ **Estáticas**
	
		- **Cuándo actúan:** En tiempo de **compilación** (cuando Esbuild/Webpack transforma tu código a CSS).
		    
		- **Cómo funcionan:** SASS busca dónde has usado esa variable y **reemplaza el texto** por su valor real. Una vez compilado el proyecto, las variables de SASS **desaparecen**; el navegador nunca llega a verlas.
		    
		- **Ventaja:** Permiten hacer operaciones matemáticas complejas entre variables (ej. `$padding * 2`) y usarlas dentro de estructuras de control de SASS (`@if`, `@each`, mixins).
	    
	
	- ### 2. Variables CSS o Custom Properties (`--variable`) ➡️ **Dinámicas**
	
		- **Cuándo actúan:** En tiempo de **ejecución** (directamente en el navegador del usuario).
		    
		- **Cómo funcionan:** El navegador las entiende de forma nativa. Existen en el árbol del DOM y se heredan de padres a hijos siguiendo las reglas normales de cascada de CSS.
		    
		- **Ventaja:** Puedes cambiarlas **en tiempo real con JavaScript** o mediante clases de CSS (por ejemplo, para cambiar a Modo Oscuro al pulsar un botón).

---

## Preguntas:

- ### Algunos conocimientos en TypeScript.
	- Tengo mas de 5 años de experiencia con typeScript ya que se usa en Angular para tipar.

- ### Que conocieras Gulp, Grunt o Webpack.
	- No he utilizado ni Gulp ni Grunt pero si he utilizado Webpack junto con angular en mi etapa en NTA y ahora utilizo **Esbuild** y **Vite** en Mindsait ya que son los bundlers que se usan a partir de la version 17 de angular.

- ### Que hayas trabajado con las últimas funcionalidades que ofrecen los navegadores modernos como: Progressive Web Apps, Notificaciones push, Service workers…
	- En todos mis trabajos he tenido que tratar con PWAs, Service workers y Notificaciones Push. Por ejemplo en la app actual de minsait utilizamos service worker y firebase para las notificaciones push.

- ### Que trabajes en proyectos OpenSource y compartas código en plataformas como Github.
	- No he trabajado en proyectos OpenSource pero si que suelo hacer pequeños proyectos personales cuando Angular saca una nueva actualización para probar las nuevas características, y también para probar otras tecnologías como react o otras librerias. Estos proyectos los suelo subir a mi Github personal.
	- En NTTData usabamos Gitlab como repositorio remoto y en Minsait usamos bitbucket.

- ### Suelas asistir a eventos relacionados con la programación.
	- De forma presencial no suelo asistir por logística, pero sigo los grandes eventos en diferido por YouTube, como la **JSConf** o la **miduConf**, para estar al tanto de las arquitecturas actuales. Además, me apasiona leer libros técnicos sobre _Clean Code_ y patrones de diseño, programación funcional. Y suelo hacer de vez en cuando algún curso de Udemy de alguna tecnología o librería nueva que salga.

- ### Formes parte de comunidades y grupos locales.
	- No formo parte de comunidades locales presenciales, pero sigo muy de cerca la comunidad técnica a nivel digital a través de canales especializados en YouTube como Midudev, CodelyTV, MoureDev y **Fernando Herrera**. Es el formato que mejor me funciona para estar al día de las novedades de desarrollo y arquitectura.

- ### Seas una persona autónoma que pueda resolver los problemas por ti mismo.
	- Me considero una persona muy autónoma y resolutiva. Cuando encuentro un bloqueo, investigo y propopo la solución por mí mismo de principio a fin. Por ejemplo, en **Minsait** detecté que las pipelines de integración continua se saturaban por la memoria de los tests unitarios; investigué el problema por mi cuenta y reconfiguré todo el entorno de Angular y Karma para ejecutarse en modo _headless_, acelerando los despliegues. No espero a que me den las soluciones, me gusta proponerlas.
	- También corrijo pull-request a juniors.

- ### Que hayas hecho tests unitarios y end-to-end.
	- He realizado test unitarios con jasmine y karma en NTTData y en Minsait. Además, di una charla a mis compañeros de como hacerlos en el proyecto de Minsait y optimice karma para que se corriera correctamente en la pipeline con jenkins sin agotar la memoria y generara los informes correctos de test y de covertura.
	- También he probado jest en proyectos personales.
	- Para test de integración he probado Angular Testing Library.
	- Para test e2e he probado Playwright.

- ### Que estés familiarizado con entornos de integración continua y metodología SCRUM
	- Usamos pipelines de jenkins integrados con bitbucket y sonarQ
	- Seguimos metodologia Scrum y Pizarra Kanban

- ### Conocimientos de Inglés a nivel técnico.
	- Los libros de programacion que leo los leo en ingles, la documentacion tambien la escribo en ingles y uso la IA en ingles.

- ### Uso de la IA:
	- Uso github Copilot en modo ask, agente y con intrucciones deciendole el estilo que queremos para test, desarrollo y que cumpla las reglas de accessibilidad.

- ### Acesibilidad Web:
	- WCAG (Web Content Accessibility Guidelines), minsait seguimos el nivel AA.
	- ### 1. Semántica HTML y Parámetros ARIA

		- **Qué es:** Usar las etiquetas correctas (`<button>`, `<nav>`, `<main>`) en tus componentes de Angular en lugar de hacer todo con `<div>`.
		    
		- **Atributos ARIA:** Cuando la semántica nativa no es suficiente, se usan atributos como `aria-label` (para dar contexto a los lectores de pantalla), `aria-expanded` (para menús desplegables) o `aria-live` (vital en TuLotero para que el lector anuncie dinámicamente un cambio de estado o un número premiado).
    
	- ### 2. Navegación por Teclado (`Tabindex` y _Focus_)
	
		- **Qué es:** Las personas con discapacidad motora no usan el ratón; navegan usando la tecla `Tab`.
		    
		- **Aplicación:** Controlar el orden del foco con `tabindex` y asegurar que el indicador visual de selección (`:focus-visible`) sea perfectamente visible.
	
	- ### 3. Contraste de Colores y Diseño Visual
	
		- **Qué es:** Garantizar que el texto resalte lo suficiente sobre el fondo (el estándar WCAG AA exige un ratio mínimo de **4.5:1** para texto normal).
		    
		- **Tu ventaja con SASS:** Como comentamos antes, aquí puedes recordar que usas variables y funciones de SASS para automatizar y verificar estos ratios de color en la maquetación.    
	
	- ### 4. Tecnologías Asistivas (Text-to-Speech)
	
		- **Qué es:** Facilitar el funcionamiento de los lectores de pantalla (como NVDA o JAWS). En tu experiencia en Minsait, incluso has desarrollado **sistemas de síntesis de voz (text-to-speech)** integrados nativamente, lo que eleva muchísimo tu perfil técnico.

- ### Styles:
	- He usado Bootstrap, Angular Material, PrimeNG, y SASS

---

## Vida Laboral:

- ## AnotherTool:
	- + de madio año
	- Empresa de producto
	- Aplicación de gestión de talleres, gestión de citas reservas, inventario, facturas.
	- Frontend con React, programe calendario de reservas y dashboards de estadisticas del taller con Chart.js
	- React.js / JavaScript / Chakra UI / Chart.js / Git
	
- ### NoFuip:
	- + 4 años
	- Empresa de producto
	- Aplicación blockchain de registro de propiedad intelectual con NFTs
	- Programador fullstack usando Nest.js en el back login oauth2 con discord y front con angular y guardado de NFTs en Etherium y **IPFS (InterPlanetary File System)**.
	- Angular / Nest.js / PrimeNG / Solidity / RxJS / Jest / TypeScript / Node.js / Express.js / web3.js / Git / **IPFS (InterPlanetary File System)**.
	
- ### NTT DATA:
	- 2 años y medio
	- Consultoría
	- Proyecto de gran envergadura para el sector público, concretamente para la **Junta de Andalucía**. Desarrollamos un ecosistema completo para la **tramitación digital de expedientes y subvenciones** que constaba de dos grandes aplicaciones interconectadas:
		1. **La App del Ciudadano (Portal Público):** Una aplicación web orientada a la ciudadanía. Desde aquí, cualquier usuario podía autenticarse de forma segura, abrir expedientes, realizar solicitudes oficiales, tramitar ayudas o subvenciones, y consultar en tiempo real el estado de sus trámites y las respuestas de la administración.
		2. **La App del Funcionario (Backoffice Interno):** La herramienta de gestión interna utilizada por los empleados públicos. Su objetivo era permitir a los funcionarios leer esos expedientes entrantes, cruzarlos con los sistemas de la Junta, tramitarlos, resolver las solicitudes y emitir las respuestas oficiales de vuelta al ciudadano.
	- Programador fullstack, springBoot con microservicios en el back y angular 11 en el frontend
	- Angular / Rxjs / NgRx / Karma / Jasmine / Typescript / Webpack / Java / Spring Boot / BootStrap / Angular Material / SASS / Git / Jira
	
- ## Minsait:
	- 2 Años
	- Consultoria
	- Frontend con angular 17 y 20,
	- Angular 17 / Karma / Jasmine / Jenkins / SonarQube / Leaflet / Keycloak / Azure B2C / Vault / JFrog / Bitbucket / Firebase / Copilot / SASS / ngx-translate

---

## Preguntas formuladas durante la entrevista

- ### SASS:
	- Variables SASS vs Variables CSS
	- Metodos y Caracteristicas de SASS

- ### RXJS:
	- Nombrar Operadores de observables
	- Diferencia entre SwitchMap y MergeMap

- ### Angular:
	- Uso de Animaciones

- ### Reto al que me he enfrentado:
	- Uso del patron factori y adaptador para decidir si usar keycloack o Azure B2C para auth

- ## Como desplegar una app en producción:
	- Con CI/CD
	- Con VPS y/o Docker

- ### Tests:
	- Como y que uso para hacer test unitarios
	- Como y que uso para hacer test de integración
	- Como y que uso para hacer test e2e

- ### Progressive Web Apps:
	- Si se que son y si las he utilizado

- ### Porque busco este cambio
- ### Si conozco a TuLotero de antes
- ### Formularios reactivos

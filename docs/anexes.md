# Conclusiones

El trabajo de los Sprints 1 a 3 permitió construir una respuesta en software a las tres partes del Problem Statement del Distribuidor Logístico de Combustible: la falta de visibilidad sobre el nivel de los tanques, la asignación manual de conductor y cisterna, y la ausencia de un registro centralizado de la entrega. FullTank registra tanques y dispositivos, genera solicitudes automáticas por umbral, verifica la capacidad al asignar recursos y conserva el ciclo de estados de cada entrega. La meta de reducir el tiempo de asignación en 40 % y llegar a cero pedidos sin estado de entrega durante tres meses todavía no se ha medido.

La aplicación web cubre el flujo del distribuidor y del comprador y está desplegada en Vercel, mientras que los web services están desplegados en Render con MySQL en Aiven. En el Sprint 3, la aplicación móvil se alineó con la API y se agregó el rol operario, que permite al conductor iniciar su entrega, registrar la llegada, completarla con el nombre del receptor o declararla fallida. La aplicación móvil no registra una publicación para su distribución.

En la parte IoT, el recorrido ESP32, MQTT, Fog API y backend quedó diseñado e implementado en software: el backend recibe lecturas autenticadas sin duplicados, la Fog API las recibe por MQTT o HTTP y las reenvía, y la aplicación web incorporó un tablero de monitoreo MQTT. Sin embargo, el firmware del ESP32 se retiró del repositorio `backend` en el Sprint 2, la Fog API no tiene una dirección pública registrada y el informe no presenta evidencia de una lectura que recorra el flujo completo desde un dispositivo físico.

Las entrevistas de validación (6.3) están pendientes y no hay datos de uso, por lo que ninguna de las suposiciones ni de las hipótesis Lean UX se considera validada. Para las hipótesis H1 y H2 ya existen la solicitud automática por umbral y la solicitud manual de contingencia, pero falta medir si más del 80 % de los pedidos se generan por umbral y si más del 70 % no requieren corrección. Para H3 y H4 se construyeron la aceptación o el rechazo con notificaciones y la asignación con verificación de capacidad, pero falta medir la reducción del 40 % en el tiempo de decisión y la ausencia de cisternas con capacidad insuficiente. Para H5 y H6 se dispone de los estados de la entrega, el registro del operario y las piezas del flujo desde la lectura hasta el cierre, pero falta comprobar que más del 90 % de los pedidos queden con su estado actualizado y que el ciclo total se reduzca.

El trabajo con repositorios por producto, GitFlow y Conventional Commits permitió reconstruir la evidencia de los tres sprints. En los Sprints 2 y 3 faltan registros de planificación y estimación, y la participación en el código fue desigual entre integrantes.

Como recomendaciones para el Roadmap, primero se deben realizar las entrevistas de validación y las evaluaciones heurísticas, y definir la línea base del proceso manual antes de medir las hipótesis. Luego conviene cerrar el flujo IoT: versionar el firmware del ESP32, probar el dispositivo físico de inicio a fin, desplegar la Fog API y usar un broker privado con TLS, credenciales por dispositivo y control de acceso por _topic_. También se recomienda permitir cambiar, revocar y reasignar la cuenta del conductor, evaluar notificaciones _push_, probar la aplicación móvil en dispositivos reales y publicar una versión distribuible, y considerar la compatibilidad del producto y la ruta en la recomendación de recursos. Finalmente, el equipo debe agregar pruebas de aceptación con Gherkin, conservar la evidencia de ejecución, registrar Sprint Planning, estimaciones, Review y Retrospective, y distribuir tareas verificables entre todos los integrantes.

## Video About-the-Team

# Bibliografía

Adzic, G. (s. f.). _Impact Mapping_. https://www.impactmapping.org/

Aiven. (s. f.). _Aiven for MySQL documentation_. https://aiven.io/docs/products/mysql

Angular. (s. f.). _Angular documentation_. https://angular.dev/

Angular. (s. f.). _Angular Material_. https://material.angular.dev/

Banks, A., & Gupta, R. (Eds.). (2014). _MQTT version 3.1.1_. OASIS. https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html

Brandolini, A. (s. f.). _Introducing EventStorming_. Leanpub. https://www.eventstorming.com/book/

Brown, S. (s. f.). _The C4 model for visualising software architecture_. https://c4model.com/

CareerFoundry. (s. f.). _What are User Flows in User Experience (UX) Design?_ https://careerfoundry.com/en/blog/ux-design/what-are-user-flows/

Chart.js. (s. f.). _Chart.js documentation_. https://www.chartjs.org/docs/latest/

Cirkit Designer. (s. f.). _Cirkit Designer_. https://www.cirkitdesigner.com/

Cohn, M. (s. f.). _User Stories_. Mountain Goat Software. https://www.mountaingoatsoftware.com/agile/user-stories

Cone, M. (s. f.). _The Markdown Guide_. https://www.markdownguide.org/

Conventional Commits. (s. f.). _Conventional Commits_. https://www.conventionalcommits.org/

Cucumber. (s. f.). _Gherkin Reference_. https://cucumber.io/docs/gherkin/reference/

Discord. (s. f.). _Discord_. https://discord.com/

Docker. (s. f.). _Docker documentation_. https://docs.docker.com/

Driessen, V. (2010). _A successful Git branching model_. nvie.com. https://nvie.com/posts/a-successful-git-branching-model/

DZone. (s. f.). _Acceptance Criteria in Scrum: Explanation, Examples, and Template_. https://dzone.com/articles/acceptance-criteria-in-software-explanation-exampl

Eclipse Foundation. (s. f.). _Eclipse Mosquitto_. https://mosquitto.org/

Eclipse Foundation. (s. f.). _Eclipse Paho Java client_. https://eclipse.dev/paho/

Espressif Systems. (s. f.). _Arduino core for the ESP32_. https://docs.espressif.com/projects/arduino-esp32/en/latest/

Evans, E. (2004). _Domain-Driven Design: Tackling Complexity in the Heart of Software_. Addison-Wesley Professional.

Evans, E. (2015). _Domain-driven design reference: Definitions and pattern summaries_. Domain Language. https://www.domainlanguage.com/ddd/reference/

Figma. (s. f.). _Figma_. https://www.figma.com/

Flutter. (s. f.). _Flutter documentation_. https://docs.flutter.dev/

Fowler, M. (2006). _Ubiquitous Language_. https://martinfowler.com/bliki/UbiquitousLanguage.html

FuelCloud. (s. f.). _FuelCloud_. https://www.fuelcloud.com/

GitHub. (s. f.). _GitHub documentation_. https://docs.github.com/

Google. (s. f.). _Google HTML/CSS Style Guide_. https://google.github.io/styleguide/htmlcssguide.html

Google. (s. f.). _Google Java style guide_. https://google.github.io/styleguide/javaguide.html

Gothelf, J., & Seiden, J. (2021). _Lean UX: Designing great products with agile teams_ (3rd ed.). O'Reilly Media.

Gurtam. (s. f.). _Wialon_. https://wialon.com/

HiveMQ. (s. f.). _Public MQTT broker_. https://www.hivemq.com/mqtt/public-mqtt-broker/

HubSpot. (s. f.). _Full List of Meta Tags, Why They Matter for SEO & How to Write Them_. https://blog.hubspot.com/marketing/meta-tags

IBM Design. (s. f.). _As-is Scenario Map_. Enterprise Design Thinking. https://www.ibm.com/design/thinking/page/toolkit/activity/as-is-scenario-map

IBM Design. (s. f.). _Empathy Map_. Enterprise Design Thinking. https://www.ibm.com/design/thinking/page/toolkit/activity/empathy-map

Jones, M., Bradley, J., & Sakimura, N. (2015). _JSON Web Token (JWT)_ (RFC 7519). Internet Engineering Task Force. https://doi.org/10.17487/RFC7519

JUnit. (s. f.). _JUnit user guide_. https://docs.junit.org/current/user-guide/

Mapbox. (s. f.). _Mapbox documentation_. https://docs.mapbox.com/

Mendel, J. (s. f.). _Seriously, what's your (startup's) problem?_ Medium. https://medium.com/@jakemendel/seriously-whats-your-startup-s-problem-b3a884c54ab4

Miro. (s. f.). _Miro_. https://miro.com/

MQTT.js. (s. f.). _MQTT.js_. https://github.com/mqttjs/MQTT.js

ngx-translate. (s. f.). _ngx-translate documentation_. https://ngx-translate.org/

Nielsen Norman Group. (2016). _The Four Dimensions of Tone of Voice_. https://www.nngroup.com/articles/tone-of-voice-dimensions/

OpenAPI Initiative. (s. f.). _OpenAPI specification_. https://spec.openapis.org/oas/latest.html

Oracle. (s. f.). _MySQL 8.0 reference manual_. https://dev.mysql.com/doc/refman/8.0/en/

PlantUML. (s. f.). _PlantUML_. https://plantuml.com/

Preston-Werner, T. (s. f.). _Semantic Versioning 2.0.0_. https://semver.org/

Progressa Lean. (s. f.). _5W+2H - Técnica de análisis de problemas_. https://www.progressalean.com/5w2h-tecnica-de-analisis-de-problemas/

Redgate. (s. f.). _Flyway documentation_. https://documentation.red-gate.com/flyway

Render. (s. f.). _Render documentation_. https://render.com/docs

Rousselet, R. (s. f.). _Riverpod_. https://riverpod.dev/

Schwaber, K., & Sutherland, J. (2020). _The Scrum guide_. https://scrumguides.org/scrum-guide.html

SmartBear Software. (s. f.). _Swagger UI_. https://swagger.io/tools/swagger-ui/

Spring. (s. f.). _Spring Boot reference documentation_. https://docs.spring.io/spring-boot/

springdoc. (s. f.). _springdoc-openapi_. https://springdoc.org/

Structurizr. (s. f.). _Structurizr documentation_. https://docs.structurizr.com/

Three.js. (s. f.). _Three.js documentation_. https://threejs.org/docs/

TNG Technology Consulting. (s. f.). _ArchUnit user guide_. https://www.archunit.org/userguide/html/000_Index.html

Trello. (s. f.). _Trello_. https://trello.com/

UXPressia. (s. f.). _User vs. Buyer Persona: Differences and free template_. https://uxpressia.com/blog/user-persona-vs-buyer-persona-difference

Vercel. (s. f.). _Vercel documentation_. https://vercel.com/docs

Vernon, V. (2016). _Domain-Driven Design Distilled_. Addison-Wesley Professional.

Vitest. (s. f.). _Vitest_. https://vitest.dev/

Zavgar. (s. f.). _Zavgar_. https://zavgar.online/

# Anexos

<h2>Repositorios de la Organización</h2>

**Organización:** [16518-IoT-PrimeFuel](https://github.com/16518-IoT-PrimeFuel)

<table>
  <thead>
    <tr>
      <th>Repositorio</th>
      <th>URL</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Report</td>
      <td><a href="https://github.com/16518-IoT-PrimeFuel/Report">https://github.com/16518-IoT-PrimeFuel/Report</a></td>
    </tr>
    <tr>
      <td>Mobile-app</td>
      <td><a href="https://github.com/16518-IoT-PrimeFuel/Mobile-app">https://github.com/16518-IoT-PrimeFuel/Mobile-app</a></td>
    </tr>
    <tr>
      <td>Frontend</td>
      <td><a href="https://github.com/16518-IoT-PrimeFuel/frontend">https://github.com/16518-IoT-PrimeFuel/frontend</a></td>
    </tr>
    <tr>
      <td>Backend</td>
      <td><a href="https://github.com/16518-IoT-PrimeFuel/backend">https://github.com/16518-IoT-PrimeFuel/backend</a></td>
    </tr>
    <tr>
      <td>Landing Page</td>
      <td><a href="https://github.com/16518-IoT-PrimeFuel/landing-page">https://github.com/16518-IoT-PrimeFuel/landing-page</a></td>
    </tr>
  </tbody>

</table>

<h2>Enlaces públicos del proyecto</h2>

<table>
  <thead>
    <tr>
      <th>Recurso</th>
      <th>Enlace o estado</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Frontend desplegado</td>
      <td><a href="https://primefuel-frontend-three.vercel.app">Frontend</a></td>
    </tr>
    <tr>
      <td>Swagger desplegado con Render</td>
      <td><a href="https://fulltank-backend.onrender.com/swagger-ui.html">Backend</a></td>
    </tr>
    <tr>
      <td>Landing Page desplegada con GitHub Pages</td>
      <td><a href="https://landing-page-five-navy-33.vercel.app/">Landing Page</a></td>
    </tr>
  </tbody>
</table>

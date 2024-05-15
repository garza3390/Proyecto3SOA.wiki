El proyecto propuesto en esta oportunidad incluye varios componentes clave como las funciones en la nube para el frontend, el backend y las funciones específicas para la recomendación de comida, análisis de retroalimentación y la sugerencia de hora de reservas. Para implementar el proyecto se debe integrar la aplicación con Google Cloud Natural Language API para analizar el sentimiento del usuario a través de comentarios y feedback; tambien  se debe de integrar con Firebase para el uso de base de datos. No obstante, el uso de estas infraestructuras, base para el proyecto, conlleva costos asociados que deben ser considerados y optimizados para garantizar la viabilidad económica del proyecto. Es por ello que, a continuación, se presenta un resumen de estos costos, y qué estrategias pueden ser consideradas para optimizarlos.

# Frontend & Backend Cloud Functions

En primer lugar, el uso de Cloud Functions para el frontend y el backend, al menos a un nivel de escala más grande (ya en producción, por ejemplo), implica costos amplios debido a las múltiples solicitudes HTTP entrantes y salientes, así como por el tiempo de ejecución que requieran las funciones, ya que, en el caso de Google Cloud Platform, no solo cobra por el número de solicitudes recibidas y procesadas, si también por la cantidad de tiempo que la función estén activas y procesando solicitudes.

Una oportunidad de mejora seria usar Cloud Run que permite ejecutar contenedores de manera eficiente y escalable, lo que puede ser más rentable en comparación con Cloud Functions para casos de uso específicos, permite ampliar la funcionalidad como en cargas de trabajo, uso de recursos, entre otros.

![image](https://github.com/garza3390/Proyecto2SOA/assets/155667010/3abfb994-bda4-4a06-86b5-8974a79f1a35)

# Google Cloud Natural Language API:

Otro aspecto importante a considerar es la integración con servicios externos, como Google Cloud Natural Language API. Esta API tiene sus propios costos asociados con el análisis de texto y el procesamiento del lenguaje natural. Además, estos costos variarán según la cantidad de texto analizado y la complejidad de las operaciones realizadas. De esta forma, se puede ver que los costos asociados con el Google Cloud Natural Language API pueden tener un impacto significativo en el presupuesto del proyecto, especialmente si se realiza un análisis extenso y frecuente del texto de los comentarios de los usuarios. 

Para esta, una oportunidad de optimización puede ser el desarrollo de un sistema de tokenización y análisis sintáctico personalizado. Este método, aunque puede requerir recursos significativos en términos de tiempo y experiencia en procesamiento de lenguaje natural, una vez desarrollado, el costo operativo puede ser menor en comparación con el uso del Google Cloud Natural Language API, especialmente para proyectos con grandes volúmenes de texto y la necesidad de un control más granular sobre el proceso de análisis de texto.

![image](https://github.com/garza3390/Proyecto2SOA/assets/155667010/568f65b9-64ce-438d-9796-07a40204c953)
 

# Database Firebase:

Como se puede observar en la imagen para firebase no hay cobros para la parte de testing, analitica, chequeo de aplicación, y distribuación de aplicación, sin embargo existen cobtros para el hosting a partir de los 5GB, en la parte de autenticación se pueden utilizar gratuitamente hasta 10 mensajes de texto y hasta 50k MAUs a partir de esto rigen los precios de google cloud disponibles en la página: https://cloud.google.com/identity-platform/pricing

![image](https://github.com/garza3390/Proyecto3SOA/assets/155667010/bf1e8196-d65f-40a2-8280-99a2dde87a8a)

Otro costo que se puede notar es el de firestore que el utilizado en la aplicación para el almacenamiento de datos en las bases de datos json que posee este servicio, se puede almacenar hasta 1 GB de datos en total en la modalidad gratuita, se pueden hasta 20 mil escrituras y 50 mil lecturas, también 20 mil elminaciones gratuitas

![image](https://github.com/garza3390/Proyecto3SOA/assets/155667010/057986fb-ff77-427d-8114-0fdc01a52e17)

Para más información del costo de firebase se recomienda visitar: https://firebase.google.com/pricing?sjid=9848668389647058641-NA

# Otras oportunidades de optimización de costos.

### Uso Eficiente de Recursos:

* Optimizar las Cloud Functions para que utilicen recursos de manera eficiente, como el tiempo de ejecución y la memoria asignada.
* Implementar caché para reducir la necesidad de realizar consultas repetidas a servicios externos, como la recomendación de comida y la sugerencia de hora.

### Monitoreo y Ajuste Continuo:

* Monitorear de cerca el uso de recursos y los costos asociados utilizando herramientas como Stackdriver.
* Ajustar la configuración de recursos según sea necesario para optimizar el rendimiento y reducir los costos.

### Uso de Instancias Interruptibles:

* Si es posible, utilizar instancias interruptibles para cargas de trabajo no críticas, como procesamiento de lotes, para aprovechar los descuentos significativos que ofrecen.

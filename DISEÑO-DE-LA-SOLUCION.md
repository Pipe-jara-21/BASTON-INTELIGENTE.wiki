**DIAGRAMA DE CAJA NEGRA:** Define la estructura general del sistema sin detallar el código interno. Muestra cómo las Entradas (señales de los sensores de distancia superior e inferior, y los datos de ruta y orientación) ingresan al Procesador Central ESP32, el cual funciona alimentado desde el bloque de Energía por baterías de litio 18650 de 3.7V. Tras procesar estas señales y ejecutar los algoritmos de navegación, el microcontrolador genera las Salidas correspondientes hacia el usuario: alertas sonoras mediante un buzzer para obstáculos terrestres, alertas hápticas en el mango del bastón para obstáculos aéreos y guía de navegación táctil en el torso mediante los motores del chaleco. (IMAGEN 1)

<img width="590" height="212" alt="{55B6D8D5-C8B2-4129-8C26-CC7F9C666E4F}" src="https://github.com/user-attachments/assets/bae8a24f-b951-4bcc-842f-8c1919a70953" /> IMAGEN 1

El diagrama ilustra la arquitectura de control de un sistema electrónico accesible gestionado por un ESP32 (Microcontrolador Doble Núcleo), el cual coordina la captura de datos, el control de navegación y la respuesta háptica/sonora. La captura del entorno se realiza mediante Sensores ToF y Ultrasónicos que envían señales eléctricas analógicas o digitales al microcontrolador, mientras que la interacción del usuario final se gestiona a través de un Emulador de Navegación de 4 Direcciones. Tras procesar ambas entradas, el ESP32 envía órdenes a los Motores Hápticos y Zumbadores Piezoeléctricos para generar señales físicas de respuesta (vibración y sonido), todo alimentado por una unidad central de Energía compatible con múltiples fuentes.(IMAGEN 2)

<img width="512" height="414" alt="image" src="https://github.com/user-attachments/assets/2200e6b2-e264-4f18-b264-c0a4e08c8be4" /> IMAGEN 2



**DIAGRAMA DE FLUJO:** Detalla la lógica de decisión en tiempo real durante la marcha del usuario. Inicia al encender el sistema e indicar el avance con el motor frontal, entrando a un bucle de monitoreo que evalúa continuamente la presencia de obstáculos: si el camino está libre, el usuario avanza según la ruta hasta confirmar si llegó a su destino o regresar al incio; si se detecta un obstáculo, el sistema determina si es aéreo (activando la vibración del mango) o terrestre (activando el buzzer). Finalmente, evalúa las vías de escape activando el motor izquierdo o derecho del chaleco para guiar el giro, o el motor trasero en caso de bloqueo total para indicar la detención y reorientación de la ruta, retornando siempre al ciclo de monitoreo continuo.

<img width="467" height="341" alt="{2E14D451-B082-4643-9BC7-344361B3C803}" src="https://github.com/user-attachments/assets/c64085b0-555a-48cc-baf6-5098feaf817d" />



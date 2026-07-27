**DIAGRAMA DE CAJA NEGRA:** Define la estructura general del sistema sin detallar el código interno. Muestra cómo las Entradas (señales de los sensores de distancia superior e inferior, y los datos de ruta y orientación) ingresan al Procesador Central ESP32, el cual funciona alimentado desde el bloque de Energía por baterías de litio 18650 de 3.7V. Tras procesar estas señales y ejecutar los algoritmos de navegación, el microcontrolador genera las Salidas correspondientes hacia el usuario: alertas sonoras mediante un buzzer para obstáculos terrestres, alertas hápticas en el mango del bastón para obstáculos aéreos y guía de navegación táctil en el torso mediante los motores del chaleco.

<img width="590" height="212" alt="{55B6D8D5-C8B2-4129-8C26-CC7F9C666E4F}" src="https://github.com/user-attachments/assets/bae8a24f-b951-4bcc-842f-8c1919a70953" /> 

**DIAGRAMA TECNOLOGICO:** El diagrama ilustra la arquitectura de hardware que conecta el entorno con el usuario mediante el bastón y el chaleco. Los sensores ultrasónicos y ToF capturan las señales físicas del entorno (distancia a obstáculos) y las convierten en señales eléctricas para el microcontrolador ESP32 de doble núcleo. Este procesa los datos en tiempo real junto con el emulador de navegación de 4 direcciones para determinar la ruta. Finalmente, el ESP32 envía señales eléctricas a los motores hápticos y zumbadores piezoeléctricos, transformándolas en estímulos físicos (vibraciones y sonidos) para guiar al usuario, mientras un módulo central de energía alimenta a todos los componentes del sistema.

<img width="512" height="414" alt="image" src="https://github.com/user-attachments/assets/00885936-a65d-4e83-9006-4353e6a4bdd1" />



**DIAGRAMA DE FLUJO:** Detalla la lógica de decisión en tiempo real durante la marcha del usuario. Inicia al encender el sistema e indicar el avance con el motor frontal, entrando a un bucle de monitoreo que evalúa continuamente la presencia de obstáculos: si el camino está libre, el usuario avanza según la ruta hasta confirmar si llegó a su destino o regresar al incio; si se detecta un obstáculo, el sistema determina si es aéreo (activando la vibración del mango) o terrestre (activando el buzzer). Finalmente, evalúa las vías de escape activando el motor izquierdo o derecho del chaleco para guiar el giro, o el motor trasero en caso de bloqueo total para indicar la detención y reorientación de la ruta, retornando siempre al ciclo de monitoreo continuo.

<img width="467" height="341" alt="{2E14D451-B082-4643-9BC7-344361B3C803}" src="https://github.com/user-attachments/assets/c64085b0-555a-48cc-baf6-5098feaf817d" />



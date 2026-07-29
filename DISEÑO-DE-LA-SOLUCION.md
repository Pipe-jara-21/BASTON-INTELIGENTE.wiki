# DIAGRAMAS
## **DIAGRAMA DE CAJA NEGRA:** 
Define la estructura general del sistema sin detallar el código interno. Muestra cómo las Entradas (señales de los sensores de distancia superior e inferior, y los datos de ruta y orientación) ingresan al Procesador Central ESP32, el cual funciona alimentado desde el bloque de Energía por baterías de litio 18650 de 3.7V. Tras procesar estas señales y ejecutar los algoritmos de navegación, el microcontrolador genera las Salidas correspondientes hacia el usuario: alertas sonoras mediante un buzzer para obstáculos terrestres, alertas hápticas en el mango del bastón para obstáculos aéreos y guía de navegación táctil en el torso mediante los motores del chaleco.

<img width="594" height="224" alt="image" src="https://github.com/user-attachments/assets/11606b7e-2110-47bc-99e4-129506303143" /> 

## **DIAGRAMA TECNOLOGICO:** 

Aquí tienes la versión sintetizada:

---

El diagrama ilustra la arquitectura de hardware del sistema. Los sensores ultrasónicos detectan la distancia a obstáculos y envían señales eléctricas al ESP32, que procesa los datos en tiempo real junto con el emulador para determinar la ruta. Para enviar la respuesta al usuario, el ESP32 activa los **motores vibradores**a través de **transistores NPN (2N2222)**, respaldados por **resistencias de 1 kΩ**, estos componentes, junto con la **protoboard** y los **cables de extensión**, no son los principales, pero resultan esenciales para el funcionamiento y protección del circuito. Finalmente, todo el sistema es alimentado por una **batería 18650 de Litio y una powerbank de energia solar .

<img width="512" height="414" alt="image" src="https://github.com/user-attachments/assets/550adb9c-d3b5-4749-a25e-a0c5cb5f1552" />



## **DIAGRAMA DE FLUJO:** 

Detalla la lógica de decisión en tiempo real durante la marcha del usuario. Inicia al encender el sistema e indicar el avance con el motor frontal, entrando a un bucle de monitoreo que evalúa continuamente la presencia de obstáculos: si el camino está libre, el usuario avanza según la ruta hasta confirmar si llegó a su destino o regresar al incio; si se detecta un obstáculo, el sistema determina si es aéreo (activando la vibración del mango) o terrestre (activando el buzzer). Finalmente, evalúa las vías de escape activando el motor izquierdo o derecho del chaleco para guiar el giro, o el motor trasero en caso de bloqueo total para indicar la detención y reorientación de la ruta, retornando siempre al ciclo de monitoreo continuo.

<img width="471" height="345" alt="{1945CE92-F1F3-4753-A5E2-15366F4D51FB}" src="https://github.com/user-attachments/assets/b5fbab4b-00a2-4d95-87bf-926dfc508655" />


# SOSTENIBILIDAD

## **IMPACTO AMBIENTAL:**

El impacto ambiental de este proyecto se genera principalmente por la fabricación y el desecho de los componentes electrónicos utilizados, como la placa ESP32, los sensores ultrasónicos/ToF, los motores hápticos y las baterías recargables de litio 18650. La extracción de materias primas para estos elementos requiere un consumo alto de agua y energía, generando una huella ecológica inicial. Además, durante el armado, pruebas y uso diario del bastón y del chaleco, existe un riesgo constante de que los cables, sensores o conectores sufran daños por caídas, tirones o desgaste físico. Si estas piezas defectuosas o las baterías degradadas terminan en la basura común, se transforman en residuos electrónicos (RAEE) que liberan metales pesados y compuestos químicos nocivos en el suelo y el agua.

<img width="406" height="234" alt="image" src="https://github.com/user-attachments/assets/24ee06cc-fb9b-415d-a55e-48a3953a238b" />




## **ACCIONES DE MITIGACION:**

Para mitigar este impacto de forma práctica, el proyecto adopta un montaje modular mediante soportes ajustables, abrazaderas y conectores rápidos en lugar de sellados con pegamento permanente, lo que facilita reparar, retirar y reutilizar componentes como los sensores y el ESP32 en el chaleco o en posteriores iteraciones. Asimismo, el uso de porta-baterías independientes permite reemplazar únicamente las celdas 18650 que hayan perdido su capacidad de carga, evitando desechar la placa o la estructura completa del bastón. En cuanto a la estructura base, se busca emplear materiales livianos, duraderos y biodegradables o reciclables (como listones de madera tratada o plásticos reutilizados). Finalmente, todos los componentes inservibles y las baterías agotadas se acopiarán de manera separada para ser entregados en contenedores o puntos de reciclaje de residuos electrónicos (RAEE) autorizados.

<img width="286" height="243" alt="image" src="https://github.com/user-attachments/assets/a344c185-a8c2-486d-989b-9af71e480a65" />





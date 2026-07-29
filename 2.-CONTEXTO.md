# Análisis general
## **PROBLEMATICA:** 
Las personas con discapacidad visual enfrentan serias limitaciones de movilidad e independencia al utilizar el bastón tradicional, ya que, aunque es una herramienta fundamental, presenta deficiencias críticas al detectar únicamente obstáculos a nivel del suelo mediante el contacto físico inmediato. Esto deja completamente desprotegida la parte superior del cuerpo ante objetos suspendidos o elevados, lo que aumenta el riesgo constante de sufrir accidentes; asimismo, esta limitación obliga al usuario a depender de un rastreo manual continuo por contacto, lo que genera incertidumbre sobre la ruta a seguir, reduce la fluidez del desplazamiento y afecta negativamente su autonomía en el entorno urbano.

<img width="400" height="400" alt="{1F18A592-843C-4C3B-81E1-F51457852DEF}" src="https://github.com/user-attachments/assets/33c95016-3265-4475-98b4-a4c280e94e1c" />

## **OBJETIVO PRINCIPAL:**
Ofrecer a la persona con discapacidad visual una experiencia de desplazamiento segura, fluida e intuitiva, reduciendo el miedo a sufrir accidentes con la parte superior del cuerpo y devolviéndole la confianza para explorar su entorno de forma independiente.

## **OBJETIVOS ESPECIFICOS:**

* Garantizar la protección integral del cuerpo: Proteger de forma anticipada la cabeza, el rostro y el torso ante objetos suspendidos (ramas, letreros, toldos) que el bastón tradicional no logra detectar.

* Transformar la navegación en una guía clara a través de vibraciones en el cuerpo que le indiquen continuamente hacia dónde girar, eliminando la incertidumbre sobre la ruta a seguir.

* Reducir la necesidad del rastreo constante por contacto físico, sustituyéndolo por un sistema de alertas sonoras y táctiles suaves que no saturen la atención del usuario.

* Permitir que la persona camine con mayor calma, naturalidad y firmeza al no tener que detenerse a tantear continuamente el camino ante cada sospecha de obstáculo.

* Brindar un sistema discreto, cómodo y ergonómico que otorgue al usuario un sentimiento de libertad, seguridad y control total sobre sus movimientos diarios.

<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/0e47c819-d9ef-4861-ac17-ff58b2817a00" />

**ALCANCE**(Lo que SÍ incluye el proyecto):

* Fabricación del bastón inteligente y del chaleco de orientación funcional.

* Cobertura de detección para obstáculos a la altura del suelo, torso y cabeza.

* Alertas sonoras en el bastón para la barrera inmediata y vibraciones en el chaleco para la guía de ruta.

* Uso de microcontroladores ESP32 dedicados a la lectura e interpretación de sensores en tiempo real.

**LIMITACIONES**(Lo que NO incluye):

* No incluye módulo GPS para mapas satelitales o navegación ciudadana de larga distancia (se enfoca en la navegación local y esquive de obstáculos en tiempo real).

* No está diseñado para usarse bajo lluvias y condiciones extremas.

**ROADMAP**
# Fases y proceso

## 🟦**Fase 1(Diseño):** 

* Componentes: Elegimos el ESP32, los sensores, buzzers y motores vibradores.

* Circuitos: Diseñamos e investigamos las conexiones electrónicas adecuadas de todo el sistema.

* Chaleco: Planificamos dónde colocar los motores en el torso para que la vibración sea cómoda y clara.

## 🟩**Fase 2(Hardware):**

* PCB del Chaleco: Fabricamos la placa de circuito para controlar los motores desde el ESP32.

* Bastón: Instalamos los sensores con el angulo adecuado para detectar obstáculos arriba y abajo, más el buzzer y motor del mango.

* Chaleco: Ubicamos el sistema electrónico dentro (PCB con sus respectivos componentes) 

## 🟨**Fase 3(Programación):**

* Lectura de Sensores: Programamos el ESP32 para medir distancias mediante los sensores y responder correctamente frente a los obstáculos.

* Sonidos y Vibración: Nos aseguramos de que sean fácilmente perceptibles ante el usuario, en un entorno con alto ruido

* Navegación: Configuramos la respuesta de los motores vibradores frente al emulador encargado de controlar la dirección y ruta a seguir 

## 🟥**Fase 4(Pruebas y Ajustes):**

* Pruebas Rápidas: Probamos la respuesta ante entornos con diferentes dificultades, incluyendo obstaculos aereos

* Prueba Real: Medimos la comodidad y facilidad de uso en el usuario.

* Entrega: Sistema de asistencia electrónica completamente integrado (bastón + chaleco), calibrado y listo para su presentación. 


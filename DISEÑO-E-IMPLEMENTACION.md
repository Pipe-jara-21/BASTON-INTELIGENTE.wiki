## Diseño e implementación de la estructura física

Más allá de la electrónica, el proyecto necesitaba una estructura física que fuera cómoda, segura y fácil de usar para una persona con discapacidad visual, y que al mismo tiempo se mantuviera como un prototipo, es decir, algo que se pudiera abrir, modificar y reconectar sin dañar el conjunto. Con esa idea se tomaron las decisiones de diseño del bastón, la caja de la electrónica y el chaleco.

### El bastón

Para el cuerpo del bastón se optó por un palo, priorizando la funcionalidad: antes que nada, el dispositivo tenía que seguir sirviendo como un bastón de verdad, es decir, mantener el apoyo y el uso normal al que la persona ya está acostumbrada. Sobre esa base se montó la electrónica.

Los componentes se fijaron alrededor del palo, pero pensando siempre en que se trata de un prototipo. Por eso el montaje se hizo de manera que las piezas se puedan desconectar y retirar con facilidad, sin tener que romper nada, ya que durante el desarrollo era normal tener que reacomodar sensores, revisar conexiones o cambiar partes. Cada elemento quedó ubicado según su función: el sensor inferior orientado hacia el piso, el sensor superior hacia el frente en la parte del mango, el buzzer en el cuerpo del bastón y el motor de vibración en el mango.

### La caja de la electrónica

La electrónica del proyecto (la ESP32, la alimentación y el cableado) no se protegió lo que la hace vulnerable a factores ambientales y le quita facultades en la calle, dejar los componentes expuestos es arriesgado, pero permite reconocer fácilmente los componentes y facilita la explicación del proceso de diseño electrónico.

Al igual que con el resto del montaje, la estructura se pensó como un prototipo. en lugar de sellarla por completo, se dejó de forma que se pueda abrir y acceder a la electrónica cuando sea necesario, ya sea para reconectar algo, corregir una falla, mejorarlo o volver a programar la ESP32. Esa accesibilidad fue clave, teniendo en cuenta que durante el proceso hubo que intervenir el circuito en repetidas ocasiones.

### El chaleco

El chaleco se diseñó con dos criterios principales, pensados en la persona que lo va a usar. El primero es la seguridad: se eligió un chaleco reflectivo, de modo que la persona con discapacidad visual sea visible para los demás, especialmente de noche, cuando el riesgo de no ser vista por vehículos u otros transeúntes aumenta.

El segundo criterio es la comodidad: el chaleco es liviano, para que sea fácil de portar y no represente una carga al llevarlo puesto durante el desplazamiento. Sobre él van montados los tres motores de vibración (el central, el izquierdo y el derecho) junto con la ESP32 que los controla.

### El bastón
El bastón se realizó pegado a un palo de madera de un metro como medida estándar de bastones cercana. con un grosor y peso mayor al promedio por su construcción maciza. esto se reconoce como un punto en contra, porque hace más difícil el transporte de este en todo momento

### Criterio general: un prototipo modificable

En todo el diseño externo primó la idea de prototipo. Antes que un producto sellado y definitivo, se buscó una estructura que se pudiera desconectar, ajustar y reparar con facilidad, porque a lo largo del desarrollo fue necesario cambiar y volver a montar piezas en varias ocasiones. Esa flexibilidad permitió seguir avanzando a pesar de los inconvenientes que se presentaron durante la construcción.


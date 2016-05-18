Esta biblioteca define una clase: **Cloudino**, la que contiene varios métodos mediante los cuales una placa Arduino puede comunicarse y hacer uso de los servicios de comunicación de Cloudino, así como poder programar la ejecución de tareas.

Para hacer uso de esta biblioteca primero necesitamos incluirla y generar una variable que servirá para invocar los métodos de Cloudino, esto mediante las instrucciones:

```
#include <Cloudino.h>
Cloudino cdino;
````
Arduino es un sistema que permite la carga de programas que deberán contener un par de métodos básicos, un void **setup()** que se invocará al iniciar o tras un reset a la placa y un void **loop()** que será invocado dentro de un ciclo continuo, hasta que la tarjeta se apague o reciba un reset.

Durante el método **setup** se configura la forma en que la tarjeta operará, aquí también se configura Cloudino y una vez configurado se deberá invocar su método void **begin()**, también será necesario invocar el método void **loop()** al inicio del loop del Arduino, esto se necesita hacer para incorporar las funciones de esta plataforma.

```
void setup()
{
//… mas instrucciones
   cdino.begin();
}

void loop()
{
   cdino.loop();
//… mas instrucciones
}
```
Para enviar mensajes a la consola de Cloudino se utiliza el método **print**, que recibe la cadena a enviar; si nos encontramos en la pestaña Console del portal, podremos estar viendo los mensajes que el Arduino escribe con este método; el dispositivo siempre estará enviando esta información al servidor, pero sólo cuando se está en la pestaña correcta es posible leer los mensajes.
```
    cdino.print("Hola Mundo!");
```
Cloudino, en su pantalla de configuración nos permite configurar servicios en la nube para interactuar con nuestro dispositivo, y en el portal [Cloudino.io](http://cloudino.io) podemos registrar el dispositivo y obtener un token, que le permitirá el acceso al dispositivo así como lo identificará con su usuario registrado, de esta manera Cloudino puede estar publicando estados de situaciones que puede sensar en sus puertos o actuar en consecuencia a mensajes que recibe desde internet; para recibir mensajes desde el servidor que se configure será necesario agregar la llamada a un método on en el método **setup()** de Arduino, esta llamada requiere de saber a que tópico se va a subscribir y que método deberá invocarse cuando se reciba un mensaje bajo el tópico seleccionado, este método recibirá una cadena con el mensaje que recibió el dispositivo desde el portal. De manera similar, para enviar un mensaje se utilizará el método post al cuál se le proporciona el tópico al cuál escribir y el mensaje a enviar; como ejemplo tenemos el siguiente código:

```
#include  <Cloudino.h>

Cloudino cdino;

void led(String msg)
{
  if(msg=="on")digitalWrite(13, HIGH);
  else digitalWrite(13, LOW);
  cdino.post("led",msg);
}

void setup()
{
  pinMode(13, OUTPUT);
  cdino.on("led",led);
  cdino.begin();
}

void loop()
{
  cdino.loop();
}
```

Otra función interesante es el uso de **timers**, estos existen en varias modalidades: intervalo, temporizador, intervalo por n veces o intervalo por n veces y al terminar invocar un segundo método. Para configurarlos sólo hay que invocar la función correspondiente: **setInterval**, **setTimeout**, o **setTimer**; todas reciben un long sin signo para definir los **milisegundos** a esperar y un método a ejecutar; en el caso de **setTimer** también recibe un entero para la cantidad de repeticiones y opcionalmente un segundo método a invocar al finalizar las repeticiones, como ejemplo tenemos el siguiente código:

```
#include <Cloudino.h>

Cloudino cdino;

const int ledPin =  13;      // the number of the LED pin
int ledState = LOW;          // ledState used to set the LED

void blink()
{
    // if the LED is off turn it on and vice-versa:
    if (ledState == LOW)
      ledState = HIGH;
    else
      ledState = LOW;
    // set the LED with the ledState of the variable:
    digitalWrite(ledPin, ledState);  
}

void setBlink1()
{
  cdino.setTimer(200,blink,4,setBlink2);
}

void setBlink2()
{
  cdino.setTimer(50,blink,4,setBlink1);
}

void setup() {
  pinMode(ledPin, OUTPUT);  
  setBlink1();
  cdino.begin();
}

void loop() {
  cdino.loop();
}
```
Al utilizar **Cloudino** podemos realizar proyectos que interactúan con servicios en la nube sin la necesidad de programar todos los detalles de los protocolos de comunicación, para crear un módulo Cloudino sólo se necesita un **ESP8266** con el **firmware de Cloudino** que se encuentra [aquí](https://github.com/Cloudino/Cloudino-Firmware), y conectarlo por los pines de comunicación serial entre ambas placas de manera cruzada.
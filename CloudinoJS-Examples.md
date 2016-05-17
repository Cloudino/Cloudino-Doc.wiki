## Hello World 
Send Hello World text to the Cloudino Server Console
```
//import Cloudino Object
require("Cloudino");

//Send text to Server Console
Cloudino.print('Hello World');
```

## Timed Hello World 
Send Hello World text to the Cloudino Server Console every second
```
//import Cloudino Object
require("Cloudino");
require("Timer");

var x=0;
//Create timer every second (1000ms)
setInterval(function(){
//Send text to Server Console
Cloudino.print('Hello World '+x);
x++;
},1000);
```

## Blink
Turn the internal led ON and OFF every second
```
require("GPIO");
require("Timer");

pinMode(1, OUTPUT);

var led=0;
setInterval(function(){
  digitalWrite(1, led);
  led=led^1;
},1000);
```
With Comments
```
//import GPIO and Timer
require("GPIO");
require("Timer");

//initialize digital pin 1 as an output.
pinMode(1, OUTPUT);

//Global Variable for led state
var led=0;

//Create timer every second (1000ms)
setInterval(function(){
  //turn the LED on or off based on led variable
  digitalWrite(1, led);
  //change led state
  led=led^1;
},1000);
```
## Read Analog
Read Analog Data and Send to the Cloudino Server Console
```
//import Cloudino, Timer and GPIO
require("Cloudino");
require("Timer");
require("GPIO");

function read()
{
  //read analog data
  //return 10 bits value (0 - 1024) 
  //analog signal from (0 - 1 volts)
  var s=analogRead();
  //Post Analog data to defined Server
  Cloudino.print("sens:"+s);  
}

//Create timer every second (1000ms)
setInterval(read,1000);
´´´

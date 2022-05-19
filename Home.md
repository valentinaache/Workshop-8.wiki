## Integrantes 
### Valentina Gledys Acosta Hernandez y Hans Camilo Correa Castro

# Diagrama de actividades
Se realizó el siguiente diagrama de actividades.

![montaje](https://github.com/valentinaache/Workshop-8/blob/main/montaje.jpeg)

Los componentes de este montaje son los siguientes:
* 2 arduinos
* 1 led
* 1 sensor LM35
* 1 protoboard
* 1 resistencia de 220 ohms

Sin embargo, es importante mencionar que se utilizó el sensor LM35, por lo que no se pudo encontrar el TMP36.

# Componentes
### Arduino

Es una placa de microcontrolador basado en el ATmega328 (hoja de datos). Tiene 14 pines de entrada/salida digital (de los cuales 6 se pueden usar como salidas PWM), 6 entradas analógicas, un resonador de cerámica de 16 MHz, una conexión USB, un conector de alimentación, un encabezado ICSP y un botón de reinicio. 

Resumen de caractesrísticas:
* Microcontroller ATmega328
* Operating Voltage 5V
* Input Voltage (recommended) 7-12V
* Input Voltage (limits) 6-20V
* Digital I/O Pins 14(of which 6 provide PWM output)
* Analog Input Pins 6
* DC Current per I/O Pin 40 mA
* DC Current for 3.3V Pin 50mA
* Flash Memory 32 KB (ATmega328) of which 0.5 KB useb by bootloader
* SRAM 2 KB (ATmega328)
* EEPROM 1 KB (ATmega328)
* Clock Speed 16MHz

Referencia: https://www.farnell.com/datasheets/1682209.pdf

### Sensor LM35

Son dispositivos de temperatura de circuito integrado de precisión con un voltaje de salida linealmente proporcional a la temperatura en grados centígrados. El dispositivo LM35 tiene una ventaja sobre los sensores de temperatura lineales calibrados en Kelvin, ya que no se requiere que el usuario reste un voltaje constante grande de la salida para obtener una escala centígrada conveniente. El dispositivo LM35 no requiere ninguna calibración o ajuste externo para proporcionar precisiones típicas de ±¼°C a temperatura ambiente y ±¾°C en un rango completo de temperatura de −55°C a 150°C. La impedancia de salida baja, la salida lineal y la calibración inherente precisa del dispositivo LM35 hacen que la interfaz con los circuitos de lectura o control sea especialmente fácil. El dispositivo se utiliza con fuentes de alimentación individuales o con fuentes positivas y negativas. Como el dispositivo LM35 extrae solo 60 μA del suministro, tiene un autocalentamiento muy bajo de menos de 0,1 °C en aire en calma. El dispositivo LM35 está clasificado para funcionar en un rango de temperatura de −55 °C a 150 °C. Los dispositivos de la serie LM35 están disponibles en paquetes de transistores TO herméticos.

Características:
* Calibrated Directly in Celsius (Centigrade) 
* Linear + 10-mV/°C Scale Factor 
* 0.5°C Ensured Accuracy (at 25°C) 
* Rated for Full −55°C to 150°C Range 
* Suitable for Remote Applications 
* Low-Cost Due to Wafer-Level Trimming 
* Operates From 4 V to 30 V 
* Less Than 60-μA Current Drain 
* LowSelf-Heating, 0.08°C in Still Air 
* Non-Linearity Only ±¼°C Typical 
* Low-Impedance Output, 0.1 Ω for 1-mA Load


Referencia: https://www.ti.com/lit/ds/symlink/lm35.pdf

# Conectividad

Inicialmente, necesitamos realizar la conexión entre los dos arduinos en una configuración maestro-esclavo a través del I2C. 
Para este paso utilizamos de guía la siguiente página: https://www.luisllamas.es/como-conectar-dos-arduino-por-bus-i2c/

Se establece el codigo Maestro donde se inicializa el bus y el serial para visualizar la consola. Se realizan solicitudes desde el maestro al esclavo, se lee lo recibido y se imprime en la consola el resultado de la temperatura. Se verifica si la temperatura es mayor o menor a 30 para encender el led como indicador.
<pre><code>//Maestro
#include <Wire.h>
const int ledPIN = 13;

void setup()
{
 //by default A5 is the Serial Clock (SCL) 
//and the serial data(SDA) is A4
  pinMode(ledPIN , OUTPUT);
  Wire.begin();        // join i2c bus (address optional for master)
  Serial.begin(9600);  // start serial for output
}

void loop()
{
  Wire.requestFrom(2, 6);    // request 6 bytes from slave device #2
  String txtTemp="";
  while(Wire.available())    // slave may send less than requested
  {
    char tmpChar = Wire.read(); // receive a byte as character
    txtTemp+=tmpChar;
  }
  float tempCelsius=txtTemp.toFloat();
  Serial.println(txtTemp);
  Serial.println(tempCelsius);
  if(tempCelsius>30){
  digitalWrite(ledPIN , HIGH);  
  }
  else {
    digitalWrite(ledPIN , LOW); 
  }
  delay(500);
} </code></pre>

Ahora, el codigo esclavo tiene la misma estructura del maestro pero en este caso, se establece el pin de la salida analógica 0 del led. Se envia la información para el codigo del arduino maestro, se registra el evento para que pueda enviar datos. Luego, se lee y se hace la conversión. Finalmente, recibe la temperatura, la escribe en el bus para que el maestro la reciba.

<pre><code>//Esclavo
#include <Wire.h>
int sensorPin=0; //A0
float tempCenti=0.0;

void setup()
{
 //by default A5 is the Serial Clock (SCL) 
//and the serial data(SDA) is A4
  Serial.begin(9600);
  Wire.begin(2);                // join i2c bus with address #2
  Wire.onRequest(requestEvent); // register event
}

void loop()
{
  int reading=analogRead(sensorPin);
  tempCenti= reading*(5.0*100.0)/1024.0;
  delay(1000);
}

// function that executes whenever data is requested by master
// this function is registered as an event, see setup()
void requestEvent()
{
  String txtTempC= String(tempCenti,2);
  Serial.println(txtTempC);
  Wire.write(txtTempC.c_str());
}
</code></pre>
# Video 
A continuación, el link donde se evidencia la parte del hardware del diagrama de actividades con pruebas y se hace explicación del codigo que fue implementado. 
https://youtu.be/ishlYkmHQI8 
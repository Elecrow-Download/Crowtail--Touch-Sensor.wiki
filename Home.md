The Crowtail- Touch Sensor can help us use our body current to control the electronic device. It is connected to digital I/O port, it can generate a high voltage when we touch the touch pad.

![](https://www.elecrow.com/wiki/images/thumb/b/b4/Crowtail-Touch_Sensor.JPG/400px-Crowtail-Touch_Sensor.JPG)

Specifications:

Operating Voltage:2.0-5.5v;
Output Response Time:60-220 mS;
Used Chipset:TTB223-BA6.

Usage:

1.Hardware connection

![](https://www.elecrow.com/wiki/images/thumb/b/bc/Touch.jpg/600px-Touch.jpg)

2.Copy the demo code to your sketch, then upload to Arduino or Crowduino board.

const int TouchPin=4;
const int ledPin=5;
void setup() {
pinMode(TouchPin, INPUT);
pinMode(ledPin,OUTPUT);
} 
  
void loop() {
int sensorValue = digitalRead(TouchPin);
if(sensorValue==1)
{
    digitalWrite(ledPin,HIGH);
}
else
{
  digitalWrite(ledPin,LOW);
 }
}

3.Touch the touch sensor, you will see the LED lights up.

![](https://www.elecrow.com/wiki/images/thumb/b/ba/Touch_Sensor_result.jpg/500px-Touch_Sensor_result.jpg)


![](https://www.elecrow.com/wiki/images/thumb/e/e3/Touch_Sensor_result1.jpg/500px-Touch_Sensor_result1.jpg)
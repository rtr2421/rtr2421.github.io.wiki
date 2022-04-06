We've got a bunch of sensors, here are some of the ones we've had success with in the past.

## Quadrature rotary encoders

Quadrature Rotary encoders give you a speed or distance, and a direction, of a rotating object. You can run them from 2 DIO ports on the RIO, or plugged into the Talon's data port. We have made adapters to take a normal Dupont connection and convert to the data port on the Talon (JTAG cables + ports work)

[AMT102/103](https://www.cuidevices.com/product/resource/amt10.pdf) rotary encoder, mounts over the rotating pin, a variety of adapters to mate to various sized pins, also can be set with a variety of pulses per turn. First Choice has them, we've also ordered from Digikey. Fairly inexpensive

[Hex Thru Bore](https://www.revrobotics.com/rev-11-1271/) great to put on a rotating hex shaft, 8k pulses per rotation (4*2k)

[SRX Mag Encoder](https://store.ctr-electronics.com/srx-mag-encoder/) great for a drive train, it mounts at the end of a rotating magnet. Works directly with the Talon


## Switches

Switches are used to know when an event has happened or when something got to a certain position. They plug into the DIO port of the RIO. Remember the DIO port has a pull up resistor so is normally on; your sensor needs to ground things out to indicate the device has been tripped. e.g.
```Java
private DigitalInput sensor;
public boolean ballInChute() {
  return ! sensor.get(); // sensor tripped, therefore grounded out signal
}
```

[Beam Break Sensor](https://www.adafruit.com/product/2168) this shoots an IR beam from one unit that's picked up by the other unit. It works well with the RIO, even able to catch a ball flying by. We have been powering the LED side from the 12v/500ma port on the VRM to get the most range. 5V didn't travel far.

Various switches - We have some microswitches and industrial switches. 

[Hall Effect Switches](https://wcproducts.com/products/wcp-sensors) - detects the presence of a magnet. You can mount the magnet on a moving piece and detect when the magnet passes the sensor. We also have a pile of magnets that have screw holes in them

[Proximity Sensor](https://www.rockwellautomation.com/en-us/products/hardware/allen-bradley/sensors-and-switches/presence-sensors/ultrasonic-sensors.html) - We have been given some proximity sensors in KoP that behave like switches. You use a screw to configure the range at which it trips, and it grounds out the signal wire when the distance is less than that.
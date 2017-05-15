The list of features

1. Power supply, unregulated to 5 V
2. Emit visible light
3. Emit infrared signal
4. Receive infrared signal
5. Programming interface

## Power supply
Input is unregulated dc voltage somewhere in [7 V, 12 V] range. This is regulated to 5 volts. Fireflys can be daisy chained.

Needs:
1. Power connector
2. Outgoing power connector(?)
3. Regulator + passives
4. Something else?

## Emit visible light
Configurable color, use rgb led for this. For the first test model, standard 5 mm rgb led with 20 mA elements is sufficient.

Needs:
1. Rgb led element + resistors
2. Lens?
3. Something else?

## Emit infrared signal
Send infrated modulated signal. This should be done with premade emitter for simplicity.

Needs:
1. Infrared led + resistor
2. Perhaps additional driver?

## Receive infrared signal
Receive the sent infrared signal. Again, this should be done with premade receiver for simplicity.

Needs:
1. Infrared receiver unit

## Programming interface
Interface for easily programming the multiple units at the same time.

### Options
_TODO: Choose what to use here?_

#### I2C
_TODO: Devise a plan_

1. All firefly are connected to the same usart bus
2. Each firefly has its address set by dip switch
3. Control box signals which firefly is wants to program by sending its address and the read/write byte as per normal i2c operation
4. The selected firefly flashes to signal successful selection
5. Either read or write is performed
    1. For read, the selected firefly sends the configuration parameters as a sequence of bytes
    2. For write, the control box sends new configuration parameters as a sequence of bytes

#### Usart
Perhaps simple usart communication would work. With protocol like follows:

1. All firefly are connected to the same usart bus
2. Each firefly has its address set by dip switch
2. Control box signals which firefly is wants to program by sending its id as a byte
3. Control box signals if it wants to read or write the firefly
4. The selected firefly flashes to signal successful selection
5. Either read or write is performed
    1. For read, the selected firefly sends the configuration parameters as a sequence of bytes
    2. For write, the control box sends new configuration parameters as a sequence of bytes

#### Infrared
Perhaps the configuration could be sent through the infrared interface?

_TODO: Find out if this is easy or difficult to do_

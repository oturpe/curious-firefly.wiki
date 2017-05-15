The list of features

1. Power supply, unregulated to 5 V
2. Emit visible light
3. Emit infrared signal
4. Receive infrared signal
5. Programming interface

## Power supply
Input is unregulated dc voltage somewhere in [7 V, 12 V] range. This is regulated to 5 volts. Fireflys can be daisy chained.

## Emit visible light
Configurable color, use rgb led for this. For the first test model, standard 5 mm rgb led with 20 mA elements is sufficient.

## Emit infrared signal
Send infrated modulated signal. THis should be done with premade emitter for simplicity.

## Receive infrared signal
Receive the sent infrared signal. Again, this should be done with premade receiver for simplicity.

## Programming interface
Interface for easily programming the multiple units at the same time.

### Options
_TODO: Choose what to use here?_

#### Usart
Perhaps simple usart communication would work. With protocol like follows:

1. All firefly are connected to the same usart bus
2. Each firefly has its id set by dip switch
2. Control box signals which firefly is wants to program by sending its id as a byte
3. Control box signals if it wants to read or write the firefly
4. The selected firefly flashes to signal successful selection
5. Either read or write is performed
    1. For read, the selected firefly sends the configuration parameters as a sequence of bytes
    2. For write, the control box sends new configuration parameters as a sequence of bytes

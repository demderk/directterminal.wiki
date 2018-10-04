
# Types of settings

### DisableUserPreset

* Data type : boolean
* Function : Disable all presets, excludes default.
* Additional attributes : none

### COMPort

* Data type : string
* Function : COM port name.
* Additional attributes :

  * **Question:**
  * Function : When starting, asks the name of the settings
  * Data type : boolean

### BaudRate

* Data type : int
* Function : Baud rate of COM port.
* Additional attributes : none

### Parity

* Data type : Parity

  * Even - Sets the parity bit so that the count of bits set is an even number.
  * Mark - Leaves the parity bit set to 1.
  * None - No parity check occurs.
  * Odd - Sets the parity bit so that the count of bits set is an odd number.
  * Space - Leaves the parity bit set to 0.

* Additional attributes : none

### DataBits

* Data type : int
* Function : COM port data bits.
* Additional attributes : none.

### StopBits

* Data type : int
* Function : COM port stop bits.
* Additional attributes : none

### LineEnding

* Data type : LineEnding

  * NL - Sent messages end with "\n".
  * CR - Sent messages end with "\r".
  * Nope - Sent messages end in nothing.

* Additional attributes : none

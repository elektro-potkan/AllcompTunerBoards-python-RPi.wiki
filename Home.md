Prerequisities
==============
To be able to use this "Library", you need to have `smbus.SMBus` and `RPi.GPIO` python modules installed.

The `RPi.GPIO` is already installed in standard Raspbian releases but you may need to install the `smbus.SMBus` manually by
```bash
sudo apt-get update
sudo apt-get install python-smbus
```
You may also need to load the I2C kernel module at each start by
```bash
sudo modprobe i2c-dev
```

You can check if all is OK then by running the python console
```bash
sudo python
```
and typing in the commands
```python
from smbus import SMBus
from RPi import GPIO
SMBus(1)
```
if there was no `ImportError` nor `IOError` printed after enter, everything is OK. You can exit the console by calling the `quit()` command.


Usage
=====
This "Library" now consists of one source file only - download the file `Board.py`.

To run the Tuners via direct commands, then in the directory, to which you have downloaded the file, run the python console by typing
```bash
sudo python
```

The `sudo` there is necessary, because we need root to be allowed to access the GPIOs and I2C bus. If you are already running under the `root` user, then omit the `sudo` "pre-command".

Now in the python console, you need to import the library first
```python
from Board import Board as Tuner
```
and then initialize a new instance by providing the following command with necessary data
```python
t = Tuner(gpio_en, gpio_stby, i2cbus = None, gpio_mode_bcm = False)
```
Replace:
 - `gpio_en` by the number of GPIO pin, the tuner-board `EN` pin is connected to
 - `gpio_stby` by the number of GPIO pin, the tuner-board `ST-BY` pin is connected to
 - `i2cbus` by the number of I2C bus the tuner-board is connected to (for newer RPIs, it is the `1` bus which is wired in the GPIO header, `0` for the older ones - model B v1) - auto-selection based on the board revision is planned but not implemented yet
 - `gpio_mode_bcm` set to `True` if you entered the GPIO parameters above as real GPIO numbers of the processor - if you used the GPIO-header numbering (see [RPi.GPIO module documentation](http://sourceforge.net/p/raspberry-gpio-python/wiki/BasicUsage/), section"Pin numbering"), then you can simply omit this parametr at all, `False` is the default value

So to initialize an instance by using processor-GPIO-numbering with the GPIO 18 as `EN`, GPIO 17 as `ST-BY` on the newer RPi (I2C bus number 1), the command will look like
```python
t = Tuner(18, 17, 1, True)
```

Now we can work with the methods it provides. Each method is always returning the current setting. If you don't want to change anything, just print the current setup, you can simply run the method providing no parameters or with `None` parameters you don't want to set. However, the return current setting of all methods is currently software-only.

So to power the tuner-board up, run
```python
t.power(True)
```

Then, you will need to tune it, increase the volume and unmute the amplifier by running
```python
t.tune(frequency_in_MHz 30.4 - 108.1)
t.volume(volume_step 0 - 63)
t.mute(False)
```

So to tune it to 95.0MHz and volume step 25, run
```python
t.tune(95)
t.volume(25)
t.mute(False)
```

The actual instance stores internally the setup of the board and it is restoring this setup on each `power(True)` call, so you will get the last setup. It is also possible to change the parameters while the board is off and after powering it on, your setup will be send to the board. The only thing, which does not support this, is the control of the amplifier - you will always need to run the `t.mute(False)` after power-up.

As simply as above, you can also change all of the feautures of the tuner-board except for the finer setting of tunning. For now, there are hardcoded bytes:
- `0x7A 0x01` for the tuner backend chip with the possibility to change the 8th bit from the first byte - enables the I2C bus to tuner frontend chip
- `freq-low freq-high 0x37 0x00` for the tuner frontend chip

The DSP can be completely controlled via simple instance methods.

If you really need to adjust some setting of the tuner chips, then you can "steal" the I2C bus instance from the tuner instance - it is stored in the `_bus` variable. You will find additional info about its methods on the internet. If you need, you can use the method `tuner_enable_frontend_i2c(True/False)` to enable the I2C bus to the frontend chip but this will also change the setting of the backend chip to the hardcoded one...

All available methods:
```python
power(on = None)
reset()
mute(on = None)
volume(vol = None, dB = False)
balance(left = None, right = None, dB = False)
input(input = None, loudness = None, gain = None, dB = False)
bass(level = None, dB = False)
treble(level = None, dB = False)
tune(freq = None)
tuner_enable_frontend_i2c(enable = None)
```
The `dB` parameters in some methods are there bacause the methods controlls volume, gain, etc. When used without the `dB` parameter or when set to `False`, they will accept and also print the setting in steps. The steps alwas starts at 0 meaning lowest volume, no gain, center of the range for bass or treble, etc. The number of steps are the number of different combinations that can be passed to the chips. You can get the highest/ lowest possible step by muting the amplifier and setting them to some really high/low value. The methods will limit the value inside the allowed range and returns the current limited setting. When the `dB` parameter is set to `True`, the method accept/returns the volume... parameters in dB values mentioned in the datasheets.

If you need more info about the methods, look into the file `Board.py` - each method has a comment what it does and what arguments you can pass to it.

To exit the python console, type in
```python
quit()
```
This will also completely disable the tuner-board (when deleting the `t` instance).
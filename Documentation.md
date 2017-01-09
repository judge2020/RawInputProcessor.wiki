## Regular usage: 

```c#
var rawInput = new RawPresentationInput(this, RawInputCaptureMode.ForegroundAndBackground);
_rawInput.KeyPressed += OnKeyPressed;

private void OnKeyPressed(object sender, RawInputEventArgs e)
{
Event = e;
DeviceCount = _rawInput.NumberOfKeyboards;
e.Handled = (ShouldHandle.IsChecked == true);
}

```


## `RawInputEventArgs` object

### RawKeyboardDevice `Device`

#### `string` description

description of the device. a regular keyboard will usually return `HID Keyboard Device`.

#### `intPtr` Handle

handle

#### `string ` Name

Will return the HID of the device. looks something like: ![img](http://i.imgur.com/fIeVzs0.png)

#### `RawDeviceType` Type

Either mouse, keyboard, or HID. 

### bool `Handled`

### Key `Key`

type of [system.windows.input.Key](https://msdn.microsoft.com/en-us/library/system.windows.input.key(v=vs.110).aspx)

### KeyPressState `KeyPressState`

either up or down

### uint `Message`

unsure. all I know is 256 when pressed up, 257 when pressed down.

### int `VirtualKey`

the number that the key has, ex. the virtual key.

 
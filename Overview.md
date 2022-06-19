## The fundamentals
XInputium provides several ways for you to consume its API. It provides its functionality in layers of abstraction, where the more low-level layers offer fewer features, thus being more lightweight, and the more high-level layers providing the most complete set of features. This provides consumers these multiple options for consuming the API, depending on their needs and requirements.

### Low-level
The more low-level way of consuming the API starts with the static members of `XInputDevice` class, which provide you only basic raw data about the current state of an XInput compatible device.

#### Get a device state
`XInputDevice.GetState(userIndex)` static method accepts a constant user index as parameter and returns an `XInputDeviceState` structure that represents the current state of the XInput device currently connected at the specified user index, if any is connected in the system. The returned structure can be compared for equality with another instance of 'XInputDeviceState' to determine if the state has changed.

##### Example
```c#
// Call this on every game/application frame.
XInputDeviceState state = XInputDevice.GetState(XInputUserIndex.One);

if (state.IsConnected)
{
    Debug.WriteLine($"The device is connected. Left joystick: {state.LeftJoystick}");
}
else
{
    Debug.WriteLine("The device is not connected.");
}
```
#### Set a device state
Similarly, `XInputDevice.SetState()` static method can be used to set the state of a connected XInput device, if any. Currently, the only state you can set to the device is the speed of its motors, to adjust the gamepad's vibration.

##### Example
```c#
// Call this whenever you need to change the vibration of the device.
// The device will keep vibrating until you set the motors speed to 0 or your application exits.
if (XInputDevice.SetState(XInputUserIndex.One, 0f, 0.5f))
{
    Debug.WriteLine("The device is connected and its vibration was successfully set.");
}
else
{
    Debug.WriteLine("The device is not connected.");
}
```

### Moderate-level
An `XInputDevice` class instance represents a specific XInput device that may or may not be connected into the system, and abstracts the low-level approach described above. You create an instance of `XInputDevice` class, passing it a specific constant XInput user index, and use its instance members to get and set the state of the device. `XInputDevice` implements `System.ComponentModel.INotifyPropertyChanged` interface, and notifies you when one of its properties' value is changed, and provides events that notify you about changes to the device.

#### Get a device state
`XInputDevice` can provide its events and notification functionality by implementing its own input loop. This input loop works by providing you the `Update()` method, which you would call on every game or application frame. When you call `XInputDevice.Update()` method, the `XInputDevice` instance gets the current state of the associated XInput device — which you can then get using `XInputDevice.CurrentState` property — and moves the old device state (the state on the previous update) to the `XInputDevice.PreviousState` property. These states are the same `XInputDeviceState` structures you would get when calling `XInputDevice.GetState()` static method. During your call to `XInputDevice.Update()` method, `XInputDevice` compares the new state with the old state, and updates its properties, and triggers its events accordingly. For instance, its `Connected` and `Disconnected` events will trigger, if the new state indicates the device was just connected or disconnected.

##### Example
```c#
XInputDevice device = new(XInputUserIndex.One);

// Call this on every game/application frame.
if (device.Update())
{
    Debug.WriteLine($"Is button Start pressed?: {device.CurrentState.IsButtonPressed(XButtons.Start)}");
    Debug.WriteLine($"Was button Start pressed?: {device.PreviousState.IsButtonPressed(XButtons.Start)}");
}
else
{
    Debug.WriteLine("The device state hasn't changed since the last update.");
}
```

#### Set a device state
`XInputDevice` enables you to set the state of the device by providing you members like `LeftMotorSpeed` and `RightMotorSpeed` properties and `SetMotorsSpeed()` method.

##### Example
```c#
XInputDevice device = new(XInputUserIndex.One);

// Call this when you need to set the device vibration.
// This performs one single XInput API call.
device.SetMotorsSpeed(0.5f, 0.8f);

// Alternatively, you can use properties to do the same.
// This performs two XInput API calls, one for each motor.
device.LeftMotorSpeed = 0.5f;
device.RightMotorSpeed = 0.5f;
```

#### Time measurement
Although `XInputDevice` instances implement the concept of an input loop and provide you with a more convenient way of managing input states, their input loop doesn't consider time elapsed between states. Time measurement is implemented by the more abstract objects, described next.

### High-level (recommended)
Most of XInputium features for XInput devices are provided through its high-level objects. The `XGamepad` class encapsulates an `XInputDevice` instance and extends the functionality it provides. `XGamepad` is the class you would use to get the most XInput related features XInputium provides.

While an `XInputDevice` instance represents an XInput device connected at a specific XInput user index, thus representing a unique device, an `XGamepad` instance represents a logical XInput device. What this means is that you can instantiate a new `XGamepad` class and use that single instance throughout the whole lifetime of your game or application. You can set the `XInputDevice` instance an `XGamepad` instance abstracts at any moment, by setting its `XGamepad.Device` property.

##### Example
```c#
// Create an XGamepad that encapsulates the XInputDevice.
XInputDevice device = new(XInputUserIndex.One);
XGamepad gamepad1 = new(device);
Debug.WriteLine($"Using device of user {gamepad1.Device!.UserIndex}.");

// Alternatively, you can do the same by using another constructor.
// This creates an underlying XInputDevice instance implicitly.
XGamepad gamepad2 = new(XInputUserIndex.One);
Debug.WriteLine($"Using device of user {gamepad2.Device!.UserIndex}.");

// Another way of doing this is to set the 'Device' property directly.
XGamepad gamepad3 = new();
gamepad3.Device = new XInputDevice(XInputUserIndex.One);
Debug.WriteLine($"Using device of user {gamepad3.Device.UserIndex}.");
```
#### Get device state
Getting the state of an XInput device using an `XGamepad` instance is similar to how it is in an `XInputDevice` instance. You call `XGamepad.Update()` method on every game or application frame. Alternatively, you can also update its underlying `XInputDevice` directly, by calling `XGamepad.Device.Update()` method. However, `XGamepad` provides you high level properties that abstract the input state and doesn't provide the concept of current and previous state, in contrast to `XInputDevice`. Instead, it uses events to notify you about specific state changes — for instance, when a button is pressed or released, or when a joystick is moved.

##### Example
```c#
XGamepad gamepad = new();  // This uses the first connected device, if any.
gamepad.LeftJoystick.PositionChanged += (s, e)
    => Debug.WriteLine($"Left joystick moved. Position: {gamepad.LeftJoystick.X}, {gamepad.LeftJoystick.Y}");

// Call this on every game/application frame.
gamepad.Update();
```

#### Set device state
To set the device state (the motors' speed) with `XGamepad`, you use `LeftMotorSpeed` and `RightMotorSpeed` properties. However, unlike `XInputDevice`, the motor speed will only be effectively changed during the next call to `XGamepad.Update()` method. This way, only one single XInput API call is performed. If you need to set the motors' speed immediately, you can still use the underlying `XInputDevice`.

##### Example
```c#
XGamepad gamepad = new();  // This uses the first connected device, if any.
gamepad.LeftMotorSpeed = 0.5f;

// Call this on every game/application frame.
// The vibration will only be applied after you call Update() method.
gamepad.Update();
```

#### Time measurement and input loop
`XGamepad` measures elapsed time between calls to its `Update()` method. It needs to be aware of elapsed time to implement some of its features. It uses the concept of an input loop, as implemented by the underlying `XInputDevice`, and extends it with time measurement functionality. However, it abstracts most of the input loop from consumers and offers its state in the form of events.

Because `XGamepad` doesn't adhere to the concept of *get/set state*, its `Update()` method works more as a way to advance the input loop by one more iteration. All input related events of `XGamepad` are fired only during a call to its `Update()` method.

#### Event dispatching
Many XInputium objects that derive from `EventDispatcherObject` use event dispatching to stack events and trigger them all at once when requested. `EventDispatcherObject` implements `System.ComponentModel.INotifyPropertyChanged` interface, to notify consumers about property changes. `XGamepad` inherits indirectly from `EventDispatcherObject` and stacks events until the `Update()` method is called. This means you can change several of its properties with the guarantee that all properties will have their new value when each `PropertyChanged` event is fired, assuming you call `Update()` method after all properties were set.

#### Dynamic events
`XGamepad` notifies you about specific input state changes through regular .NET events. To consume them, you just need to subscribe to these events. However, it also implements the concept of dynamic events. In this context, dynamic events are events that are triggered only when specific conditions you provide are met. This enables you to get notified, for example, when a specific button is held by a specific amount of time, which is something that would not be viable with regular .NET events.

You can subscribe to dynamic events of `XGamepad` by calling their respective registration methods, which by convention are called `Register<EventName>Event()`. These methods return an object that can be used later to unregister the event, if necessary.

##### Example
```c#
XGamepad gamepad = new();

// Subscribe a dynamic event that fires when button A is held for 250ms.
var buttonAHoldEvent = gamepad.RegisterButtonHoldEvent(
    XButtons.A, TimeSpan.FromMilliseconds(250), ButtonHeld);

// Call this on every game/application frame.
gamepad.Update();

// Optionally, unregister the event, later on, when you don't need it anymore.
gamepad.UnregisterInputEvent(buttonAHoldEvent);

// This method will handle the event, just like it would with a regular .NET event.
void ButtonHeld(object? sender, DigitalButtonInputEventArgs<XInputButton> e)
{
    Debug.WriteLine($"Button {e.Button} was held.");
}
```
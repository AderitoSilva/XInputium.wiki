# What is XInputium
XInputium is a .NET library that wraps XInput API and provides Xbox controller support for your .NET based game or application — XInput is the API that allows applications to communicate with an Xbox controller device.

# How XInputium compares to other existing .NET XInput libraries
Although XInputium aims to bring XInput interoperation to .NET, it offers features that go beyond just that. XInputium features a full-fledged input system, that does much of the hard work for you. The core goal of XInputium is to make it as easy as possible for you to consume the library, while you're still getting a full set of features at your disposal.

XInputium also provides more than three different ways of consuming the API. If you want a *plug-and-play* library, that simplifies most of your input related code, by abstracting most of the input logic, you will find classes and types that do just that. On the other hand, if you don't need all this extra functionality and just want to perform basic communication with an XInput device and benefit from this more lightweight approach, XInputium also offers more low-level access to the device.

# Some of the nice features

## XInputium implements `INotifyPropertyChanged` interface
By implementing `System.ComponentModel.INotifyPropertyChanged` interface in many types, XInputium enables you to easily bind your UI code — like XAML — directly to a property. Classes like `Joystick`, `Trigger`, `DigitalButton`, `XGamepad` and `XInputDevice` all implement this interface. XInputium together with [NoesisGUI](https://github.com/Noesis/Managed) is a great mix.

## Event dispatching
`PropertyChanged` event and most other events are triggered only when you update the device state, even if you make changes to properties before you call an update method. This is because XInputium uses an event dispatcher, that stacks events and dispatches them at specific moments, mostly when you update the device state. This behavior guarantees that all properties have their new values when you access them. For instance, if you change PropertyA and then change PropertyB, when you handle the PropertyA's `PropertyChanged` event, PropertyB will already have its new value. The same happens with most other events.
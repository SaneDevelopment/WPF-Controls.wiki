`CommandHelpers` is a static class that provides several methods for handy register of routed commands binding via single call.

## Example

Register handlers and input gestures for command `IncreaseRangeLarge` in [`SimpleNumericRangeSlider`][Simple Range Sliders]:

``` csharp
CommandHelpers.RegisterCommandHandler(
                typeof(SimpleRangeSlider<T, TInterval>),
                IncreaseRangeLarge,
                OnIncreaseRangeLargeCommand,
                IncreaseEndValueCommand_CanExecute,
                new KeyGesture(Key.PageUp));

```





[Simple Range Sliders]: https://github.com/SaneDevelopment/WPF-Controls/wiki/Simple-Range-Sliders

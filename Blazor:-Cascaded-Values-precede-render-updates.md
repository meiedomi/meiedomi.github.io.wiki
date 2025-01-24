Consider this example, where an updated CascadedValue trigger an update (SetParameters) on a nested component even though that component should be destroyed because it should no longer exist when the CascadedValue is such.

Somewhere:
```
<button @onclick="() => MagicNumber++">
  Increase magic number
</button>
<CascadingValue Name="Magic" Value="MagicNumber">
  @if (MagicNumber <= 2)
  {
    <MagicReceiver></MagicReceiver>
  }
</CascadingValue>
```

Looking into the `MagicReceiver`:
```
public sealed partial class MagicReceiver : ComponentBase, IDisposable
{
    [CascadingParameter(Name = "Magic")]
    public int MagicNumber { get; set; }

    protected override void OnParametersSet()
    {
        Console.WriteLine("MAGIC: " + MagicNumber);
    }

    public void Dispose()
    {
        Console.WriteLine("DISPOSED!");
    }
}
```

The console output will be:
```
MAGIC: 1
MAGIC: 2
MAGIC: 3
DISPOSED!
```

The number `3` should not even be observed by the `MagicReceiver`, because technically, the component should no longer exist by that time.

What this means:
* We shall not rely on the order of things, they don't align with the rendering cycle.
* But by not assuming anything outside of the lifecycle of a component, we can stick to a simpler protocol overall.
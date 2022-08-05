## Coroutine Provider
This class provide simple Coroutines support for Non-mono classes in the Unity.
You can use it in Providers, but this is not a good solution. Instead this - use game events.

**Anyway, you can provide coroutine like this:**
```csharp
public class MyNonMonoClass
{
    public MyInitMethod()
    {
        CoroutineProvider.Start(MyCoroutine()); // You can start your coroutine like in Mono
    }

    private IEnumerator MyCoroutine()
    {
        Debug.Log("I think...");
        yield return new WaitForSeconds(1f);
        Debug.Log("It's work!");
    }
}
```
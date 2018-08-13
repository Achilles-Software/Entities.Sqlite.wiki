# The DataContext
Your application must first create a custom data context by declaring a class that is derived from DataContext.

```
    /// <summary>
    /// The Todo app data context.
    /// </summary>
    /// <remarks>
    /// Custom data contexts derive from <see cref="DataContext"/>.
    /// </remarks>
    public class TodoDataContext: DataContext
    {
    }

```
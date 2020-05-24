Everything shown in this page is available in the [WebCounterSample](https://github.com/zHaytam/Blazux/tree/master/samples/WebCounterSample) project, in case you wanna play with it directly.

## Installation

First, install the `Blazux.Web` NuGet package using the Package Manager or the CLI: `Instal-Package Blazux.Web`.

## Creating a state

Blazux only has a single store at the moment, and that store needs a representation of your application's state. In this tutorial, we'll be making a Counter application, so our state is very simple:

```cs
public class State
{
    public int CurrentCount { get; }

    public State(int count)
    {
        CurrentCount = count;
    }
}
```

## Creating an action

Let's create an action that represents the user clicking a button `Increment`:

```cs
public class IncrementCounterAction : IAction
{
    // Actions must implement the marker interface IAction
}
```

## Creating a reducer

Actions are just payloads, they don't contain logic. We use Reducers to handle actions and change the state. Let's create one:

```cs
public static class Reducers
{
    [Reducer]
    public static State Handle(State state, IncrementCounterAction action)
    {
        // We just increment the counter by 1
        return new State(state.CurrentCount + 1);
    }
}
```

Reducers are public static functions that take as input the state and the action and return a state (either the old one or a new one).

## Adding Blazux

Now that we have a state, an action and a reducer that handles it, let's add Blazux to the project:

```cs
// Program.cs
builder.Services.AddBlazux(builder =>
{
    builder.AddReducersFromAssembly(typeof(Reducers).Assembly);
}, new State(0));
```

This tells Blazux to look for reducers in the assembly and gives the store an initial state.

## Adding a counter component

The component (`counter.razor.cs`):
```cs
public class CounterComponent : BlazuxComponent<State>
{
    protected int CurrentCount => UseSelector(s => s.CurrentCount);

    protected void Increment() => Dispatch(new IncrementCounterAction());
}
```

This will subscribe the component to the sub-state `CurrentCount`, whenever its value changes, the component will get re-rendered. The value will change whenever the `IncrementCounterAction` is dispatched.

The HTML (`counter.razor`):
```html
@page "/counter"
@inherits CounterComponent

<h1>Counter</h1>

<p>Current count: @CurrentCount</p>

<button class="btn btn-primary" @onclick="Increment">Click me</button>
```

## Conclusion

As you can see, it's very simple to get started with Blazux.  
You can now start the project and play with the counter!
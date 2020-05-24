Image you have the following component:

```cs
public class SomeComponent : BlazuxComponent<State>
{
    protected Person Person => UseSelector(s => s.CurrentPerson);
}
```

and the following markup:
```html
@inherits SomeComponent

First name: @Person.FirstName<br />
Last name: @Person.LastName<br />
Profession: @Person.Profession<br />
```

Since we're using the `Person` property 3 times in the markup, the `UseSelector` method will get called 3 times (since we're using `=>`, `=` won't work because the value will never get updated).

Now, the performance won't really take a hit, every `UseSelector` call takes ~0.07ms, so you can just ignore it.

However if you want to only make one call (maybe you have multiple complex properties with multiple fields), Blazux gives you that possibility too!

## Rewriting the component

```cs
public class SomeComponent : BlazuxComponent<State>
{
    protected Person _person;

    protected override void OnInitialized()
    {
        base.OnInitialized();

        _entry = Store.UseSelector(s => s.CurrentPerson, nameof(_person));
    }
}
```

Now we can use `_person` in our markup instead of `Person`.  
This will subscribe your component to `CurrentPerson` once, and then update the value of `_person` automatically!

## How it works

When you subscribe using a field name, Blazux will create & compile an Expression Tree that's used to set the value of the field (`c._person = newValue`), and store it alongside the subscription.

When an action is dispatched and that portion of the state is changed, the new value is set in your field and your component is re-rendered, showing the new values.

## Benefits

You only call `UseSelector` once, which removes the overhead of checking whether the component is already subscribed to a portion of the state and invoking the selector (`Func`) every time.

When the state changes, your field is automatically updated and with the same performance as a manual update, since Blazux uses a compiled Expression Tree.

The only "cost" you pay is the time it takes to generate that expression the first time, which is not even noticeable.
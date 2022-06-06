# Working with RenderFragments in Blazor

Re-using code is essential. One way to create re-usable elements in Blazor are components. However, deep nesting may impair performance and too many components may impair performance, too. Each component must be initialised and it's parameters set. For every extra component a page must render, you have to take a certain overhead into account. If you have too many them your UI may feel sluggish.

Luckily, you "can create reusable rendering logic without implementing additional components" ([Microsoft manuals](https://t1p.de/p31fb)). Blazor components can emit markup from code within their `@code` blocks (and outside of them). It is a recommended way to improve performance.

The advantage is clear: we can re-use rendering logic ["without per-component overhead"](https://docs.microsoft.com/en-us/aspnet/core/blazor/performance?view=aspnetcore-6.0#define-reusable-renderfragments-in-code). The disadvantage is that the rendering of parent and fragment is now linked. The parent cannot render itself without rendering the all the fragments' sub-trees and rendering the sub-trees cannot be skipped. There are no component boundaries anymore.

This article is a rather basic introduction. It is intended for Blazor and C# newbies. Experienced developers may find all that in the [Microsoft manuals](https://t1p.de/47whm). This article will cover:

* What RenderFragments actually are?
* Various patterns to define a RenderFragment.
* How to use RenderFragments as template for component parameters.
* Pitfalls and tips.



## Render Fragments

A `RenderFragment` is not a string or block of HTML code. Neither is it a piece of [Razor markup](https://t1p.de/1fymz), even though it looks like that in the code. It is a **delegate**. A delegate is a type (like any class or `int` etc.). Delegates are a reference to a method, like a function pointer. However, in contrast to function pointers delegates are more specific. They are type-safe and can only be used for methods that share the same arguments and the return type (the so-called [signature of the delegate](https://t1p.de/9peha)). So when you call the delegate like a method you actually call the method the delegate references to. Formally, the `RenderFragment` is defined as:

```csharp
public delegate void RenderFragment(RenderTreeBuilder builder);
```

IF we define our own RenderFragment, we create a reference to a method that expects a `RenderTreeBuilder` and returns `void`. 

The advantage of using a delegate is that you can pass it on as parameter to other methods. Any method that implements this pattern `void method(RenderTreeBuilder builder)` can be assigned to a `RenderFragment` property or field. That may not seem necessary as long as we create RenderFragments inside a component to re-use a piece of code. But it will become essential when using RenderFragment for [templated components](#templated-components).


Now, what does a RenderFragment do? When calling the RenderFragment Blazor passes the tree builder. The RenderFragment will use the tree builder to create a DOM structure, i.e. it creates the HTML of your Blazor page.

Most of this is concealed and we do not need to know any of this for simple cases. But it is useful to know when we look at various examples.



## Defining as Delegates

The simplest form to define a RenderFragment:

```csharp
// TYPE 1 - DEFINITION
protected RenderFragment RenderThis = @<span>Use me many times</span>;
```

You can define this anywhere in the `@code` block of a Razor component file (".razor"). This way you define the delegate `RenderThis`. Additionally, this code defines an anonymous function and assigns it to the delegate.

```
@* TYPE 1 - CALL *@
@RenderThis
```

This alternative is very practical for the simplest fragments. Multiple tags and other logic make it hard to read.

A second alternative uses arrow functions. 

The `RenderFragment` delegate must accept a parameter `__builder` of type `RenderTreeBuilder` so that the compiler can generate rendering instructions for the fragment (see [Microsoft manuals](https://t1p.de/47whm)).

```csharp
// TYPE 2 - Arrow Function Delegate
private RenderFragment RenderWelcomeInfo = __builder =>
{
    <p class="welcome">Welcome to your new app!</p>
};
```

Note, that we do not define a method here. This is still a delegate (with an anonymous function assigned). One little but important detail where you can see this is the semicolon after the closing bracket. It would not be there for a method definition.

Use this alternative in the markup section like this:

```
@* TYPE 2 - CALL *@
@RenderWelcomeInfo
```

### Passing an Argument

It is possible to pass an argument to a RenderFragment. Such a RenderFragment represents a segment of UI content for an object of type `TValue`, implemented as a function that returns a RenderFragment and is defined like this:

```csharp
public delegate RenderFragment RenderFragment<TValue>(TValue value);
```

Hence, we can now pass an argument `LitSource` that assumes the type `TValue` = `Source`.  The type `Source` has the properties `Title` and `Url`.

```csharp
// TYPE 3: Parametrized Arrow Function Delegate
private RenderFragment<Source> RenderLiteratureSource = LitSource => __builder =>
{
    <li class="source">
        <a href=@LitSource.Url>
            <span class="stitle">@LitSource.Title</span>
        </a>
    </li>
};
```


Calling this delegate requires the parameter:

```
@* TYPE 3 - CALL *@
@RenderLiteratureSource(SomeSource)
```




# REVIEW FROM HERE #



## Functions may return RenderFragments

In order to create a RenderFragment in a function you need to mix C# and Razor code. The `return` statement uses a Razor snippet that starts with an `@`. 

```csharp
// TYPE 4: Method
private RenderFragment RenderNow(string ClassName)
{
    if (ClassName == "time")
    {
        return @<p class="now">⏲ @DateTime.Now.ToString("T")</p>;
    }
    else if (ClassName == "date")
    {
        return @<p class=@ClassName>📆 @DateTime.Now.ToShortDateString()</p>;
    }

    return @<p>I cannot show you date or time because I was not given a format that I understand.</p>;
}
```

What we ca do in the `return` statement is limited.

Calling this delegate requires the parameter:

```
@* TYPE 4 - CALL *@
@RenderNow("date")
```



## RenderTreeBuilder Syntax

If you want to use RenderFragments in [code-behind files](https://t1p.de/ogoe2) this is the solution you have to fall back to.

```csharp
private RenderFragment RenderItem(RenderTreeBuilder builder, int item)
{
    builder.OpenElement(0, "li");               // opening tag <li>
    builder.SetKey(item);                       //
    builder.AddContent(1, item.ToString());     // add content
    builder.CloseElement();                     // closing tag </li>
};
```

In a sense this is the "true form" of any RenderFragment. .NET transpiles the .razor files into C# code before compiling it. To create a rendering tree it uses the [RenderTreeBuilder](https://t1p.de/i3mrt) (here the `builder`) and creates the DOM tree by a series of method calls. For example, the simple RenderFragment from before 

```csharp
protected RenderFragment RenderThis = @<span>Use me many times</span>;
```

will be translated by the transpiler to something like this:

```csharp
protected RenderFragment RenderThis = 
    (__builder) => {
        __builder.AddMarkupContent(25, "<span b-8ck0zyxt8e>Use me many times</span>");
    }
```

If you want to use this syntax please refer to the [Microsoft manuals about render tree construction](https://t1p.de/i3mrt) and the [RenderTreeBuilder class reference](https://t1p.de/mrdce). But you should probably just stick to Razor markup. In most cases the RenderTreeBuilder syntax

* is more error prone,
* will be harder to read,
* will be a nightmare to change and maintain (see also [Sainty, 2019](https://t1p.de/qp7s8)).




### Re-use RenderFragments across Components

RenderFragments can also be used across multiple components.

To make RenderTreeBuilder code reusable across multiple components, declare the RenderFragment delegate as `public` and `static`:

```csharp
public static RenderFragment SayHello = __builder =>
{
    <h1>Hello!</h1>
};
```



## Mixing C# with Markup

Creating RenderFragments makes it necessary to combine C# with Razor markup. That can be somewhat finicky. 



## Templated Components

> "event callbacks aren't supported."

A templated component is defined by specifying one or more component parameters of type `RenderFragment` or `RenderFragment<TValue>`. In it's simplest form the parent uses the child component and adds some content. In this example we have a document as parent and a `<Title/>` as child.

```xml
@* Document Component (Parent) *@
<Title>About Blazor</Title>
```

The Blazor `Title` component specifies a parameter with the name `ChildContent`. This is the default name that. The compiler takes any content between the component tags `<Title>...</Title>` and passes it on as `ChildContent`.

```csharp
@* Title Component (Child)*@
<h1>@ChildContent</h1>

@code {
    // This way we can a parent component can provide arbitrary content to a child to render.
    [Parameter]
    public RenderFragment ChildContent { get; set; }
}
```

It is possible to use other parameter names than `ChildContent` but the compiler will not be able to handle it without further instructions. If we define the `Title` component like this:

```csharp
@* Title component (Child)*@
<h1>@Text</h1>

@code {
    // This way we can a parent component can provide arbitrary content to a child to render.
    [Parameter]
    public RenderFragment Text { get; set; }
}
```
...we will have to tell the compiler what to do. The parent component will have to look like this:

```xml
@* Document Component (Parent) *@
<Title><Text>About Blazor</Text></Title>
```

That way a child component can define as many fragments as necessary. It is very practical to create layout and container components like cards, 

That way  and pass the over to a child

If you want to know more about templated components I recommend the [section "Templating components with RenderFragments" at Blazor University](https://blazor-university.com/templating-components-with-renderfragements/).




## Pitfalls

### Multiple Tags

You cannot seem to use multiple tags like this:

```csharp
return @<span>@Values</span> <span>@OtherValues</span>;
```

... will throw a syntax error. In this syntax you always need a single superordinate tag. In this example we can use the pseudo `<text />` tag provided by Blazor:

```csharp
return @<text> <span>@Value</span> <span>@OtherValue</span> </text>;
```

... will not only solve the problem. It will also render exactly how we wanted it, to:

```html
<body>
    <span>99.123</span> <span>0.0012</span>
</body>
```


The arrow function delegate will allows several tags, too:

```csharp
private RenderFragment RenderWelcomeInfo = __builder =>
{
    <p class="welcome">Welcome to your new app!</p>
    <p>How are you?</p>
};
```

### Debugging

When I wrote this the debugging support leaves much to be desired (June 2022). Syntax and compiler errors are often cryptic and sometimes even misleading. For example, if you forget the trailing semicolon at the end of the line you Visual Studio will show the  error in a generated "Pages_Index_razor.g.cs" (when your code file is Index.razor). It will not lead you to the error and you have to find the missing semicolon yourself.

```csharp
protected RenderFragment RenderThis = @<span>Use me many times</span>
```

One can temporarily access the generated files by adding `<EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>` to the project file (the .csproj file, as [provided by Mr Magoo](https://t1p.de/ae1ln)).



# Sources

Blazor University (). [Passing placeholders to RenderFragments](https://blazor-university.com/templating-components-with-renderfragements/passing-placeholders-to-renderfragments/). Accessed 2022-06-05.


Microsoft (2022) [ASP.NET Core Blazor performance best practices](https://docs.microsoft.com/en-us/aspnet/core/blazor/performance?view=aspnetcore-6.0). Accessed 2022-06-05.

Microsoft (2022) [ASP.NET Core Blazor advanced scenarios (render tree construction)](https://docs.microsoft.com/en-us/aspnet/core/blazor/advanced-scenarios?view=aspnetcore-6.0). Accessed 2022-06-06.

Sainty, Chris (2019). [Building Components Manually via RenderTreeBuilder](https://t1p.de/qp7s8). Accessed 2022-06-06.

Selorm, X. (2021) [Initialize a RenderFragment in a partial class in C# Blazor](https://stackoverflow.com/questions/69169660/initialize-a-renderfragment-in-a-partial-class-in-c-sharp-blazor). StackOverflow. Accessed 2022-06-05.

[Convert string to RenderFragment](https://stackoverflow.com/questions/71408390/convert-string-to-renderfragment). StackOverflow. Accessed 2022-06-05.

[Set RenderFragment default content in code behind](https://stackoverflow.com/questions/71610431/set-renderfragment-default-content-in-code-behind). StackOverflow. Accessed 2022-06-05.

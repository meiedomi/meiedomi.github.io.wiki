Generics require detailed rules to handle `T?` for any type parameter `T`. The rules are necessarily detailed because of history and the different implementation for a nullable value type and a nullable reference type. [Nullable value types](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/nullable-value-types) are implemented using the [System.Nullable<T>](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1) struct. [Nullable reference types](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/nullable-reference-types) are implemented as type annotations that provide semantic rules to the compiler.

* If the type argument for `T` is a reference type, `T?` references the corresponding nullable reference type. For example, if `T` is a string, then `T?` is a `string?`.
* If the type argument for `T` is a value type, `T?` references the same value type, `T`. For example, if `T` is an `int`, the `T?` is also an `int`.
* If the type argument for `T` is a nullable reference type, `T?` references that same nullable reference type. For example, if `T` is a `string?`, then `T?` is also a `string?`.
* If the type argument for `T` is a nullable value type, `T?` references that same nullable value type. For example, if `T` is a `int?`, then `T?` is also a `int?`.
* For return values, `T?` is equivalent to `[MaybeNull]T` for argument values, `T?` is equivalent to `[AllowNull]T`. For more information, see the article on [Attributes for null-state analysis](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/attributes/nullable-analysis) in the language reference.

You can specify different behavior using [constraints](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters):

* The `class `constraint means that `T` must be a non-nullable reference type (for example `string`). The compiler produces a warning if you use a nullable reference type, such as `string?` for `T`.
* The `class?` constraint means that `T` must be a reference type, either non-nullable (`string`) or a nullable reference type (for example `string?`). When the type parameter is a nullable reference type, such as `string?`, an expression of `T?` references that same nullable reference type, such as `string?`.
* The `notnull` constraint means that `T` must be a non-nullable reference type, or a non-nullable value type. If you use a nullable reference type or a nullable value type for the type parameter, the compiler produces a warning. Furthermore, when `T` is a value type, the return value is that value type, not the corresponding nullable value type.

Special case:
```csharp
// Here, T? still is just T in case T is value type (i.e. Box<int> results in a Value of type int still, not int?)
// The reason for this is that the compiler cannot know in advance whether T will be a reference or value type.
// Thus, it has be conservative and just assume that it is a reference type.
public class Box<T>
{
    public T? Value { get; set; } = default!;
}
 
// Here, T? actually is Nullable<T>
public class Box<T> where T : struct
{
    public T? Value { get; set; } = default!;
}
```
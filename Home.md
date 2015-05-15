## Ensuring arguments
#### Simplest use
```csharp
public void Foo(Bar bar)
{
    Ensure.Argument(bar).NotNull();   // throws ArgumentNullException
}
```
#### Specifying the argument name
```csharp
Ensure.Argument(bar, "bar").NotNull();  // throws ArgumentNullException with ParamName = "bar"
```
#### Using an expression
_Note that this overload should be avoided in performance critical scenarios_
```csharp
Ensure.Argument(() => bar).NotNull();   // throws ArgumentNullException with ParamName = "bar"
```
## Ensuring other (non-argument) values
```csharp
Ensure.Value(bar).NotNull();    // throws InvalidOperationException
```
## Ensuring not equals
```csharp
Ensure.Argument(0).Not(0);         // throws ArgumentException
Ensure.Value("foo").Not("foo");    // throws InvalidOperationException
```
## Ensuring not default
```csharp
Ensure.Argument(Guid.Empty).NotDefault();      // throws ArgumentException
Ensure.Value(DateTime.MinValue).NotDefault();  // throws InvalidOperationException
```
## Comparables
```csharp
Ensure.Argument(1).GreaterThan(10);          // throws ArgumentOutOfRangeException
Ensure.Argument(1).GreaterThanOrEqualTo(10); // throws ArgumentOutOfRangeException
Ensure.Argument(10).LessThan(1);             // throws ArgumentOutOfRangeException
Ensure.Argument(10).LessThanOrEqualTo(1);    // throws ArgumentOutOfRangeException

Ensure.Value(1).GreaterThan(10);             // throws InvalidOperationException
Ensure.Value(1).GreaterThanOrEqualTo(10);    // throws InvalidOperationException
Ensure.Value(10).LessThan(1);                // throws InvalidOperationException
Ensure.Value(10).LessThanOrEqualTo(1);       // throws InvalidOperationException

// Inclusive between (0 <= bar <= 100)
Ensure.Argument(0).Between(1, 100)          // throws ArgumentOutOfRangeException
Ensure.Value(101).Between(0, 100);          // throws InvalidOperationException
```
## Inclusion
```csharp
Ensure.Argument(0).In(new[] { 1, 2, 3 });                // throws ArgumentException
Ensure.Value(99).In(Enum.GetValues(typeof(DayOfWeek)));  // throws InvalidOperationException
```
## Collections
```csharp
Ensure.Argument(new int[0]).NotEmpty();            // throws ArgumentException
Ensure.Value(Enumerable.Empty<int>()).NotEmpty();  // throws InvalidOperationException
```
## Strings
```csharp
Ensure.Argument("   ").NotBlank();      // throws ArgumentException
Ensure.Value((string)null).NotBlank();  // throws InvalidOperationException

Ensure.Argument("foo").Matches(new Regex("^oo"));  // throws ArgumentException
Ensure.Value("foo").Matches(new Regex("^oo"));     // throws InvalidOperationException

Ensure.Argument("foo").Matches("^oo");  // throws ArgumentException
Ensure.Value("foo").Matches("^oo");     // throws InvalidOperationException

Ensure.Argument("foo").DoesNotMatch(new Regex("^f.o"));  // throws ArgumentException
Ensure.Value("foo").DoesNotMatch(new Regex("^f.o"));     // throws InvalidOperationException

Ensure.Argument("foo").DoesNotMatch("^f.o");  // throws ArgumentException
Ensure.Value("foo").DoesNotMatch("^f.o");     // throws InvalidOperationException
```
## Custom conditions
```csharp
Ensure.Argument(42).Satisfies(x => x == 6 * 9 );   // throws ArgumentException
Ensure.Value("foo").Satisfies(x => x.Length == 5); // throws InvalidOperationException
```
## Custom exceptions
```csharp
Ensure.Argument(new int?()).NotNull("foo");  // throws ArgumentNullExceptionwith with Message = "foo"
Ensure.Value(1).Not(1, "bar");               // throws InvalidOperationException with Message = "bar"

Ensure.Argument(5).GreaterThan(6, 
    x => new ApplicationException(x.ToString())); // throws ApplicationException with Message "5"
```
## Chaining
```csharp
Ensure.Argument("foo")
    .NotNull()
    .DoesNotMatch("[0-9]", "Should not contain numeric characters")
    .GreaterThanOrEqualTo("aardvark", s => new SamuelJohnsonException(s)); 
```
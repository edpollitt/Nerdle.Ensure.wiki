## Installation
```csharp
Install-Package Nerdle.Ensure
```
## Ensuring arguments
#### Simplest use
```csharp
public void Foo(Bar bar)
{
    // throws ArgumentNullException
    Ensure.Argument(bar).NotNull();   
}
```
#### Specifying the argument name
```csharp
// throws ArgumentNullException with ParamName = "bar"
Ensure.Argument(bar, "bar").NotNull();  
// or in C# 6.0 ...
Ensure.Argument(bar, nameof(bar)).NotNull();  
```
#### Using an expression
_Note that this overload should be avoided in performance critical scenarios_
```csharp
// throws ArgumentNullException with ParamName = "bar"
Ensure.Argument(() => bar).NotNull();   
```
## Ensuring other (non-argument) values
```csharp
// throws InvalidOperationException
Ensure.ValueOf(bar).NotNull();    
```
## Ensuring not equal
```csharp
// throws ArgumentException
Ensure.Argument(0).Not(0);         
// throws InvalidOperationException
Ensure.ValueOf("foo").Not("foo");    
```
## Ensuring not default
```csharp
// throws ArgumentException
Ensure.Argument(Guid.Empty).NotDefault();
// throws InvalidOperationException      
Ensure.ValueOf(DateTime.MinValue).NotDefault();  
```
## Comparables
```csharp
// throws ArgumentOutOfRangeException
Ensure.Argument(1).GreaterThan(10);          
Ensure.Argument(1).GreaterThanOrEqualTo(10); 
Ensure.Argument(2).LessThan(1);             
Ensure.Argument(2).LessThanOrEqualTo(1);    

// throws InvalidOperationException
Ensure.ValueOf(1).GreaterThan(2);             
Ensure.ValueOf(1).GreaterThanOrEqualTo(2);    
Ensure.ValueOf(2).LessThan(1);                
Ensure.ValueOf(2).LessThanOrEqualTo(1);       

// Inclusive (0 <= x <= 100), throws ArgumentOutOfRangeException
Ensure.Argument(0).Between(1, 100);  
// Inclusive (0 <= x <= 100), throws InvalidOperationException         
Ensure.ValueOf(101).Between(0, 100);     
```
## Collections
```csharp
// throws ArgumentException
Ensure.Argument(new int[0]).NotEmpty();   
// throws InvalidOperationException         
Ensure.ValueOf(Enumerable.Empty<int>()).NotEmpty();  
```
## Collection inclusion
```csharp
// throws ArgumentException
Ensure.Argument(0).In(new[] { 1, 2, 3 });                
// throws InvalidOperationException
Ensure.ValueOf("foo").In(new[] { "bar", "baz" });  
```
## Strings
```csharp
// throws ArgumentException
Ensure.Argument("   ").NotBlank();
// throws InvalidOperationException   
Ensure.ValueOf((string)null).NotBlank();

// throws ArgumentException
Ensure.Argument("foo").Matches(new Regex("^oo"));
Ensure.Argument("foo").Matches("^oo");  
Ensure.Argument("foo").DoesNotMatch(new Regex("^f.o")); 
Ensure.Argument("foo").DoesNotMatch("^f.o");
   
// throws InvalidOperationException   
Ensure.ValueOf("foo").Matches(new Regex("^oo"));     
Ensure.ValueOf("foo").Matches("^oo");     
Ensure.ValueOf("foo").DoesNotMatch(new Regex("^f.o"));
Ensure.ValueOf("foo").DoesNotMatch("^f.o");
```
## Arbitrary conditions
```csharp
// throws ArgumentException
Ensure.Argument(42).Satisfies(x => x == 6 * 9 );   
// throws InvalidOperationException
Ensure.ValueOf("foo").Satisfies(x => x.Length == 5); 
```
## Custom exceptions
```csharp
// throws ArgumentNullException with Message = "foo"
Ensure.Argument((string)null).NotNull("foo");  
// throws ArgumentOutOfRangeException with Message = "bar"
Ensure.Argument(2).Between(0, 1, "bar");  
// throws InvalidOperationException with Message = "baz"
Ensure.ValueOf(1).Not(1, "baz");               

// throws CustomException with Message = "Value is 5"
Ensure.Argument(5).LessThan(4, 
           x => new CustomException("Value is " + x)); 
```
## Chaining
```csharp
Ensure.Argument("foo")
  .NotNull()
  .DoesNotMatch("[0-9]", "Should not contain numeric characters")
  .GreaterThanOrEqualTo("aardvark", s => new SamuelJohnsonException(s)); 
```
_NotNull should almost always be chained before other conditions to avoid null reference exceptions being thrown from within the library, as most conditions are not null safe._
## Extending
The library can be extended consistently in your own project by implementing the following extension method signatures:
```csharp
public static Ensurable<T> MyCondition<T>(
    this Ensurable<T> ensurable, 
    string exceptionMessage = null) 

public static Ensurable<T> MyCondition<T>(
    this Ensurable<T> ensurable, 
    Func<Ensurable<T>, Exception> exceptionFactory) 
```
See the following section (Enums) for a full example.

## Enums
Specific enum validation is not included in the library due to the problem of adequately enforcing the generic constraint at compile time. Validation could be done with something like the following:
```csharp
// throws InvalidOperationException
Ensure.ValueOf((DayOfWeek)99).In(
    Enum.GetValues(typeof(DayOfWeek)).Cast<DayOfWeek>())
```
An example of how enum support could be added to your own project if desired would be to implement something like the following:
```csharp
public static class EnumExtensions
{
    public static Ensurable<T> DefinedEnum<T>(
        this Ensurable<T> ensurable, 
        string message = null) 
            where T : struct, IComparable, IConvertible, IFormattable
    {
        EnsureGenericIsEnum(ensurable);
        return ensurable.Satisfies(x => 
            Enum.IsDefined(typeof(T), (T)ensurable), message ?? 
            string.Format("{0} is not a defined value of {1}.", 
                ensurable, typeof(T)));
    }

    public static Ensurable<T> DefinedEnum<T>(
        this Ensurable<T> ensurable, 
        Func<Ensurable<T>, Exception> exceptionFactory) 
            where T : struct, IComparable, IConvertible, IFormattable
    {
        EnsureGenericIsEnum(ensurable);
        return ensurable.Satisfies(x => 
                       Enum.IsDefined(typeof(T), (T)ensurable), 
            exceptionFactory);
    }

    static void EnsureGenericIsEnum<T>(Ensurable<T> ensurable)
    {
        ensurable.Satisfies(x => typeof(Enum).IsAssignableFrom(typeof(T)),
            string.Format("Type {0} is not an enum.", typeof(T))); 
    }
} 
```
Which would provide validations like the following: 
```csharp
// throws ArgumentException with Message = 
//   "99 is not a defined value of System.DayOfWeek."
Ensure.Argument((DayOfWeek)99).DefinedEnum();
// throws InvalidOperationException with Message = "foo"
Ensure.ValueOf((DayOfWeek)99).DefinedEnum("foo");
// throws CustomException
Ensure.ValueOf((DayOfWeek)99).DefinedEnum(_ => new CustomException());
```
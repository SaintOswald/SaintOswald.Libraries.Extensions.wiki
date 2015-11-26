<sub>[Home](https://github.com/SaintOswald/SaintOswald.Libraries.Extensions/wiki) > String Extensions</sub>

## Requirements

Make the StringExtensions library available for use:

`using SaintOswald.Libraries.Extensions.StringExtensions;`

## Extensions

* [CollapseWhiteSpace()](#collapsewhitespace)
* [EverythingAfterLast()](#everythingafterlast)
* [EverythingBeforeFirst()](#everythingbeforefirst)
* [IsNullOrEmpty()](#isnullorempty)
* [IsNullOrWhiteSpace()](#isnullorwhitespace)
* [RemoveDiacritics()](#removediacritics)
* [Repeat()](#repeat)
* [ToPluralForCount()](#topluralforcount)
* [ToSlug()](#toslug)
* [ToTitleCase()](#totitlecase)
* [ToUpperFirst()](#toupperfirst)
* [TrimEndWhiteSpaceAndPunctuation()](#trimendwhitespaceandpunctuation)
* [TrimStartWhiteSpaceAndPunctuation()](#trimstartwhitespaceandpunctuation)
* [Truncate()](#truncate)
* [TryParseTo\<T\>()](#tryparseto)
* [ValueOr()](#valueor)

#### CollapseWhiteSpace()

>         /// <summary>
>         /// Collapses white space in the specified string by replacing all non-space white space
>         /// characters with a space (i.e. " ").  Replaces consecutive spaces with a single space
>         /// and trims leading and trailing spaces
>         /// </summary>
>         /// <param name="str">The string to collapse white space for</param>
>         /// <returns>The specified string with white space collapsed</returns>

```c#
public void TestCollapseWhiteSpace()
{
    AreEqual("Test Collapse White Space", "Test\tCollapse\r\nWhite Space".CollapseWhiteSpace());
}
```

#### EverythingAfterLast()

>         /// <summary>
>         /// Returns everything after the last occurrence of the specified delimiter
>         /// </summary>
>         /// <param name="str">
>         /// The string to return everything after the last occurrence of the delimiter for
>         /// </param>
>         /// <param name="delimiter">The delimiter to return everything after</param>
>         /// <param name="comparisonType">
>         /// The String Comparison Type to use (optional - defaults to StringComparison.Ordinal)
>         /// </param>
>         /// <returns>
>         /// Returns everything after the last occurrence of the specified delimiter if it exists
>         /// within the given string, otherwise returns null
>         /// </returns>
>         /// <exception cref="System.ArgumentException">
>         /// Thrown when the specified delimiter is null or empty
>         /// </exception>

```c#
public void TestEverythingAfterLast()
{
    AreEqual("example.com", "test@example.com".EverythingAfterLast("@"));
}
```

#### EverythingBeforeFirst()
#### IsNullOrEmpty()
#### IsNullOrWhiteSpace()
#### RemoveDiacritics()
#### Repeat()
#### ToPluralForCount()
#### ToSlug()
#### ToTitleCase()
#### ToUpperFirst()
#### TrimEndWhiteSpaceAndPunctuation()
#### TrimStartWhiteSpaceAndPunctuation()
#### Truncate()
#### TryParseTo<T>()
#### ValueOr()
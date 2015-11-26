<sub>[Home](https://github.com/SaintOswald/SaintOswald.Libraries.Extensions/wiki) > String Extensions</sub>

## Requirements

Make the StringExtensions library available for use:

`using SaintOswald.Libraries.Extensions.StringExtensions;`

## Extensions

* [CollapseWhiteSpace()](#collapsewhitespace)
* EverythingAfterLast()
* EverythingBeforeFirst()
* IsNullOrEmpty()
* IsNullOrWhiteSpace()
* RemoveDiacritics()
* Repeat()
* ToPluralForCount()
* ToSlug()
* ToTitleCase()
* ToUpperFirst()
* TrimEndWhiteSpaceAndPunctuation()
* TrimStartWhiteSpaceAndPunctuation()
* Truncate()
* TryParseTo\<T\>()
* ValueOr()

## CollapseWhiteSpace()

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

## EverythingAfterLast()
## EverythingBeforeFirst()
## IsNullOrEmpty()
## IsNullOrWhiteSpace()
## RemoveDiacritics()
## Repeat()
## ToPluralForCount()
## ToSlug()
## ToTitleCase()
## ToUpperFirst()
## TrimEndWhiteSpaceAndPunctuation()
## TrimStartWhiteSpaceAndPunctuation()
## Truncate()
## TryParseTo<T>()
## ValueOr()
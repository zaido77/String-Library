# String Library

`clsString` is a simple, header-only C++ library designed to extend the functionality of the standard `std::string`. It provides a rich set of methods for common string manipulation tasks, such as case conversion, character and word counting, splitting, trimming, and replacing. The library offers both static methods for one-off operations and a `clsString` class wrapper for an object-oriented approach.

## How to Use

Simply include the `clsString.h` header file in your project. You can then use the functionality through the `clsString` class or by calling the static methods directly.

### Example

```cpp
#include <iostream>
#include "clsString.h"

int main()
{
    // --- Object-Oriented Approach ---
    clsString myString("  hello world!  ");

    // Trim whitespace from both ends
    myString.Trim();
    std::cout << "'" << myString.Value << "'" << std::endl;
    // Output: 'hello world!'

    // Capitalize the first letter of each word
    myString.UpperFirstLetterOfEachWord();
    std::cout << myString.Value << std::endl;
    // Output: Hello World!
    
    // Count the number of vowels
    std::cout << "Vowel count: " << myString.CountVowels() << std::endl;
    // Output: Vowel count: 3


    // --- Static Method Approach ---
    std::string testStr = "another test string.";
    std::string upperStr = clsString::UpperAllString(testStr);
    std::cout << upperStr << std::endl;
    // Output: ANOTHER TEST STRING.

    // Split a string into words
    std::vector<std::string> words = clsString::Split("one two three", " ");
    for (const std::string& word : words)
    {
        std::cout << word << std::endl;
    }
    // Output:
    // one
    // two
    // three

    return 0;
}
```

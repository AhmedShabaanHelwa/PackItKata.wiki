## Features
1. Add PackingList entity
2. Upgrade from .NET Standard 2.0 to .NET 6 [issue \#5](https://github.com/AhmedShabaanHelwa/PackItKata/issues/5)
3. Add unit tests for the solution, starting from Domain. [issue \#7](https://github.com/AhmedShabaanHelwa/PackItKata/issues/7)
4. Support exceptions in the solution. [issue #10](https://github.com/AhmedShabaanHelwa/PackItKata/issues/10)

## Issues
1. Primitive obsession code smell in entities. [issue \#2](https://github.com/AhmedShabaanHelwa/PackItKata/issues/2)
2. Encapsulation abuse in PackIt.Domain.Entities.PackingList class. [issue \#3](https://github.com/AhmedShabaanHelwa/PackItKata/issues/3)

## Testing
>This is a direct exercise of TDD for me and I tried my best to recall knowledge gained from the MarsRover TDD Kata.
1. **Domain layer testing**
- 1. Entities tests
- - 1. PackingList entity tests
- - - 1. List name **should not** be either null, empty or white space(s). [issue #11](https://github.com/AhmedShabaanHelwa/PackItKata/issues/11)
- 2. **Value objects**
- - 1. PackingListName
- - - 1. Packing list name **should** capable of being implicitly converted from **value object** to **string**. [issue #11](https://github.com/AhmedShabaanHelwa/PackItKata/issues/11)
- - - 2. Packing list name **should** capable of being implicitly converted from **string** to **value object**. [issue #11](https://github.com/AhmedShabaanHelwa/PackItKata/issues/11)
- - - 3. Packing list name **should not** be either null, empty or white space(s). [issue #11](https://github.com/AhmedShabaanHelwa/PackItKata/issues/11)
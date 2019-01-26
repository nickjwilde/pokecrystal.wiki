# Tips, Hints, and Common Pitfalls

## Table of Contents
* [Pokémon Name Errors After Changing to Lowercase](https://github.com/pret/pokecrystal/wiki/Tips,-Hints,-and-Common-Pitfalls#pok%C3%A9mon-name-errors-after-changing-to-lowercase)

### Pokémon Name Errors After Changing to Lowercase

This can be caused by changing the name `FARFETCH'D` to `Farfetch'd`, because `'d` is counted as a single character. The fix is to ensure that you add an `@` at the end of the string to replace the now-missing character so that the line reads `db "Farfetch'd@"` 
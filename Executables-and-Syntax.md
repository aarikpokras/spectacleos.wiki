## Important
Some executables, due to errors, do not automatically have execute permissions. To allow this, run
```console
chmod -R 755 spectacleos
```
when you are outside of the spectacleOS directory.
## Executables
Intended to be directly used:
* `specs`
* `migrator`

Intended to be indirectly used:
* `cmdhelpS0`
* `cmdhelp`
* `checkupdates`
* `sboot`
## Syntax
### `migrator`
Requires no syntax, just directly run
### `specs`
`./specs`

         [ -h ]         help
         [ start ]      starts spectacleOS
         [ -sboot ]     Opens directory checker (Deprecated)
         [ -updates ]   Check for updates
         [ -tutorial ]  Tutorial (Requires compilation)

### See also
[Running and Compilation](https://github.com/aarikpokras/spectacleos/wiki/Running-and-Compilation#compiling-certain-spectacleos-programs)
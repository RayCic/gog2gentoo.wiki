### Things which should be done
(Maybe someday)

1. Think of automatic or semiautomatic way of generating game's dependency list

    ~~_AFAIK simplest way to get game's dependencies is to run `ldd` on game's executable file, but unfortunately it shows also "dependencies of dependencies"_~~

    _AFAIK simplest way to get game's dependencies is to run `readelf -d` on game's executable file. But any way there exists many problems which I do not know how to detect automatically: required slot of required dependencies containing multiple slots, required USE flags of dependencies_
2. Think how to create system which periodically re-fetch all games' installation files and then rebuild all of them
3. For games which support multiple languages - implement support for LINGUAS variable AKA language stripping.

    _Only game I know which is smart enough to not miss behave if some language files missing is [[The Witcher 2|gog‐witcher2]]_
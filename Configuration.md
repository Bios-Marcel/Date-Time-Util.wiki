# Configurable:
* [**Initial Year**](https://github.com/Bios-Marcel/Date-Time-Util/wiki/Configuration#initial-year)


# Initial Year
Defines the initial year, this important when using methods like `DaysToDate`/`DateToDays`, since it will affect the result.
By default, this is set to `1`.


Either you change the defintion of INITIAL_YEAR inside of the include


> ```Pawn
#if !defined INITIAL_YEAR
	#define INITIAL_YEAR 1
#endif
> ```

or you put

> ```Pawn
#define INITIAL_YEAR NUMBER
> ```

before including the library.
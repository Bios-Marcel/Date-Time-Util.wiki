The only configurable thing as of now is the first year (minimal year, 1 by default), which you can do by doing the following.

Either you change the defintion of INITIAL_YEAR inside of the include

`#if !defined INITIAL_YEAR`
	`#define INITIAL_YEAR 1`
`#endif`

or you put `#define INITIAL_YEAR NUMBER` before including the library.
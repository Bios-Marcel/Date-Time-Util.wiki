Down below is a list of all functions including their description, parameters and what they return.

# Functions:
* [**isTimeInPastOf**](https://github.com/Bios-Marcel/DateUtil/wiki/Functions#istimeinpastof)
* [**isDateInPastOf**](https://github.com/Bios-Marcel/DateUtil/wiki/Functions#isdateinpastof)
* [**isTimeInPast**](https://github.com/Bios-Marcel/DateUtil/wiki/Functions#istimeinpast)
* [**isDateInPast**](https://github.com/Bios-Marcel/DateUtil/wiki/Functions#isdateinpast)
* isDateTimeInPastOf
* isDateTimeInPast

## isTimeInPastOf

Tells if the first time is in the past of the second time.

> * **Parameters**
>  * hour: the hour of the first time
>  * minute: the minute of the first time
>  * second: the second of the first time
>  * hour2: the hour of the second time
>  * minute2: the minute of the second time
>  * second2: the second of the second time
> * **Returns**
>  * the difference between the two times or `-1` if one of the times were invalid 

## isDateInPastOf

Tells if the first date is in the past of the second date.

> * **Parameters**
>  * year: the year of the first date
>  * month: the month of the first date
>  * day: the day of the first date
>  * year2: the year of the second date
>  * month2: the month of the second date
>  * day2: the day of the second date
> * **Returns**
>  * the difference between the two dates or `-1` if one of the dates were invalid 

## isTimeInPast

Tells if the time is in the past.

> * **Parameters**
>  * hour: hour of the time
>  * minute: minute of the time
>  * second: second of the time
> * **Returns**
>  * `1` if the time is in the past 
>  * `0` if the time is not in the past 

## isDateInPast

Tells if the date is in the past.

> * **Parameters**
>  * year: year of the date
>  * month: month of the date
>  * day: day of the date
> * **Returns**
>  * `1` if the date is in the past 
>  * `0` if the date is not in the past 
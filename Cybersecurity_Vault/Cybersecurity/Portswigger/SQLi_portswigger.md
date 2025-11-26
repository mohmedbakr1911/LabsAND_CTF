## UNION based attackes



**The most important step to make a SQLi based on UNION queries is to  find out the ==The number of COLUMNS== **



**HOW??**  -> Using ==ORDER BY== #number

**With incrementing this number we will find an error which means we found the limit of columns 

-----------

	SELECT NULL,NULL,NULL from .....
**NULL is fitting with any column whatever its datatypes so we can bypass any errors**




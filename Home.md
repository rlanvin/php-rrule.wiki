This library offers a small, complete, and very fast, implementation of the recurrence rules documented in the [iCalendar RFC](https://tools.ietf.org/html/rfc5545). It is heavily based on [python-dateutil](https://labix.org/python-dateutil).

### Notes

* Unlike documented in the RFC, and like in the Python version, the starting datetime (`DTSTART`) is not the first recurrence instance, unless it does fit in the specified rules. This behavior makes more sense than otherwise and is easier to work with. This will only change the results if `COUNT` or `BYSETPOS` are used.
* The higher the frequency, the longer it takes to compute occurrences. So whenever possible, you should always use the lowest frequency possible. For example, to get "every day in january" it is slightly faster to write `['freq' => 'yearly',`bymonth' => 1,`bymonthday' => range(1,31)]` rather than `['freq' => 'daily','bymonth' => 1]`.
* Computing all occurrences of rule might get noticeably slow with very high frequencies (`MINUTELY` or `SECONDELY`) if the rule last a long period of time (such as many years).
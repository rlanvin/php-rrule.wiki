This library offers a small, complete, and very fast, implementation of the recurrence rules documented in the [iCalendar RFC](https://tools.ietf.org/html/rfc5545). It is heavily based on [python-dateutil](https://labix.org/python-dateutil).

## Classes

- [RRule](RRule): The base class that implements a RRULE string and calculates occurrences.
- [RSet](RSet): A recurrence set to combine multiple RRULE, EXRULE, RDATE and EXDATE. <sub><sup>(version >= 1.1)</sub></sup>

## Interface

- [RRuleInterface](RRuleInterface): Any `RRule` or `RSet` object will implement this interface and have these methods. <sub><sup>(version >= 1.1)</sub></sup>
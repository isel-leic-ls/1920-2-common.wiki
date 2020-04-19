## Introduction ##

This document describes the requirements for the second phase of the Software Laboratory project.

## Requirements ##

### Command request structure ###

On phase 1, the command request structure was composed by three components: method, path and parameters.

~~~
{method} {path} {parameters}
~~~

For phase 2, this structure is added with a new _optional_ component, called _headers_, placed after the path and before the parameters.

~~~
{method} {path} {headers} {parameters}
~~~

The headers component is composed by a sequence of name-value pairs, where each pair is separated by the '|' character. 
The name is separated from the value by the ':' character.
An example is

~~~
accept:text/plain|file-name:rooms.html
~~~

### Multiple visualisation formats ###

All the `GET` method commands must support the `accept` header, defining the format for the outputted representation:

* `text/plain`- plain text, similar to what was used in the first phase.
* `text/html` - Hypertext Markup Language (HTML).

An usage example is `GET /rooms accept:text/html`

If the `accept` header is absent, then the `text/plain` format should be used.

The `GET` methods must also support the `file-name` header, defining the file system location for the outputted representation.
If this header is absent, then the representation is written into the standard output.

###  Command changes ###

* New command `OPTION /` - presents a list of available commands and their description.

* New command `GET /time` - presents the current time.

* New command `PUT /rooms/{rid}/bookings/{bid}` - receives `begin`, `duration`, and `uid` and changes the identified booking accordingly.

* New command `DELETE /rooms/{rid}/bookings/{bid}` - removes the identified booking.

* The command `GET /rooms` must accept the following parameters:
  * `begin` and `duration` - if both are present, then only returns rooms that are available on the period starting at `begin` and with `duration` lenght. 
  * `capacity` - if present, then only returns rooms allowing at least `capacity` persons.
  * `label` - if present, then only returns rooms with the provided label. Can appear more than once.

## Report ##

The technical report created for phase 1 should be updated and/or extended with the relevant technical information.
The sections developed for phase 1 can be improved or changed.
There should **not** be a separate report for phase 2.
The goal is to have a single report, updated through all the project phases.

There isn't any template for phase 2.

## Delivery date ##

The phase 2 must be delivered until the end of week 8 (25 April), via the creation of a 0.2.0 tag on the GitHub repository.

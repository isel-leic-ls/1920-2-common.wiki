# Project #

## Goal ##

The Software Laboratory project is comprised by the analysis, design and implementation of an information system to manage rooms and associated bookings. Its development is divided into 4 phases, with incremental requirements published before the beginning of each phase.

## Domain and functionality ##

* A _rooms_ is a physical space that one or more people can use.
It is characterized by:
  * An unique name.
  * A location.
  * A person capacity.
  * A set of labels, characterizing the room facilities (e.g. video projector availability)

* A _booking_ is a reservation of a room for a time interval
  * It has a begin instant.
  * It has an end instant.
  * It has a reservation owner.
  * The _minute of hour_ values for the begin and end instants needs to be multiple of 10.
  * The minimum duration is 10 minutes.

* A _label_ is a characteristic that can be associated to rooms (e.g. video projector availability, easy access)
  * Each label has an unique name.
  * The same label can be associated to zero or more rooms.
  * A room can have zero or more labels.

* An _user_ is a person that can book rooms
  * It has a non-unique name.
  * It has an unique email.

## Management application

On the first phase, the interaction with the information system is done via the execution of commands on a console application.

If the application is executed with empty arguments, then it should enter into an interactive mode. In this mode, the application repeatedly reads a line from the standard input and executes the corresponding command. This repetition is stopped by the execution of the EXIT command.

If the application is called with arguments, then these are interpreted as a command. After the execution of the command defined by those arguments, the application must terminate.

Each command is defined using the following generic structure

```
{method} {path} {parameters}
```

where

* the `method` defines the type of action to perform (e.g. `GET` or `POST`).
* the `path` defines the resource on which the command is executed (e.g. `/rooms` or `/labels/456`).
* the `parameters` is a sequence of `name=value` pairs, separated by `&` (e.g. `name=LS3&label=monitors&label=ac`). The same name can appear multiple times.

Example: `POST /rooms name=LS3&location=Building+F+floor+-1&label=monitors&label=windows` 

## Phase 1 requirements

For phase 1, the management application must support the following commands.

### Room management

* `POST /rooms` - creates a new room, given the following parameters
  * `name` - the rooms's name.     
  * `description` - the rooms's description.
  * `location` - the room's location.
  * `capacity` - the room's person capacity.
  * `label` - the set of labels for the room.

  This command returns the room's unique identifier.
  
  Example: `POST /rooms name=LS3&location=Building F+floor+-1&label=monitors&label=windows` 

* `GET /rooms` - returns a list with all existing rooms.

* `GET /rooms/{rid}` - returns the detailed information for the room identified by `rid`.

### Booking management

* `POST /rooms/{rid}/bookings` - creates a new booking, given the following additional parameters
  * `begin` - the begin instant for the booking period.     
  * `duration` - the booking duration.
  * `uid` - the identifier of the user making the booking.

	If successful, this command returns the booking unique identifier.

* `GET /rooms/{rid}/bookings/{bid}` - returns the detailed information for the `bid` booking. 

### User management

* `POST /users` - creates a new user, given the following parameters
  * `name` - the user's name.     
  * `email` - the user's email.

  Returns the user's unique identifier.

* `GET /users/{uid}` - returns the detailed information for the `uid` user.

* `GET /users/{uid}/bookings` - returns the list of all bookings owned by the `uid` user.

### Label management

* `POST /labels` - creates a new label, given the following parameters
  * `name` - the label's name.

  Returns the label's unique identifier.

* `GET /labels` - returns a list with all the labels.

* `GET /labels/{lid}/rooms` - returns a list with all the rooms having label `lid`.

### Other

* `EXIT /` - terminates the application.

## Path templates ##

In the previous command definitions, the command's path is defined by a _path template_, which is a string such as `/room/{rid}`, that simultaneously defines:
* A predicate over strings.
  * E.g. the string `/room/ls3` satisfies the template `/rooms/{rid}`.
  * E.g. the string `/labels/video-projector` does not satisfy the template `/rooms/{rid}`.
* A way to extract parameter values from a path that satisfies the predicate.
  * E.g. given the string `/rooms/ls3/bookings/42` and the template `/rooms/{rid}/bookings/{bid}`, then the _path parameter_ `rid` is `ls3` and the _path parameter_ `bid` is `42`.

## Non-functional requirements ##

The following non-functional requirements will be highly valued. 
* Readability.
* Testability, including on machines not belonging to the development team.

## Additional information ##

See [docs](https://github.com/isel-leic-ls/1920-2-common/tree/master/docs) for additional information about designing and implementing this application.

## Report

The phase 1 delivery must include a technical report, present in the repository `docs` folder, using the following [template](https://github.com/isel-leic-ls/1920-2-common/blob/master/docs/templates/tech-report-phase-1.md).

## Delivery date ##

The project must be delivery until ~March 28 (end of week 5)~ April 4 (end of week 6), via the creation of a `0.1.0` tag on the GitHub repository.
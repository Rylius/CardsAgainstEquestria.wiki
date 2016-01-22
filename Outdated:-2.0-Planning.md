# Ignore all of this
Rewriting isn't feasible due to severe lack of time. I'll be rewriting individual portions of the site.

# General
* Single Page App - framework? React/Aurelia?

## Testing
* Unit test everything
  * Mocha?
  * Tape? (need to try first)

* CI server?
  * Enforce coding style
  * Run unit tests, reject commit on failure

# Code
## General
* [JavaScript guidelines](https://github.com/airbnb/javascript) (19.2 is debatable)
* Use ES6
* Avoid inheritance, prefer composition

## Backend
* Node 4.x

## Frontend
* Generate ES5 with babel
* SCSS compiled to CSS

# Architecture
## Backend
### Deck storage
* Decks are stored as JSON files
  * Standardize!
  * Size limit!

### Deck import
* API to register importers

## Communication
* WebSockets with fallback to non-blocking Ajax polling
  * https://github.com/theturtle32/WebSocket-Node or https://github.com/websockets/ws
  * Custom wrapper on clients
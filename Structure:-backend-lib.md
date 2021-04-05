This contains most of the library files for the backend (and sometimes the frontend).

## [`logger`](https://github.com/dothq-extensions/adblock/blob/main/src/backend/lib/logger.ts)
Contains `console.log` abstractions to get around eslint for intentional logs.

## [`remoteFunctions`](https://github.com/dothq-extensions/adblock/blob/main/src/backend/lib/remoteFunctions.ts)
Allows for calling of "functions" on the background thread from other threads.
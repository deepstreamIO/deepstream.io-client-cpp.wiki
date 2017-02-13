Implemented:
- Messaging Parsing
- Error Handler
- Connection + authorization
- Events + event listening
- Abstract websockets interface
- POCO WebSocket implementation

Incomplete:
- Listening API is incorrect, the `ListenFn` should have the (optional?) function parameters `accept` and `reject`, see javascript client
- The WebSocket interface should perhaps be more abstract to increase portability
- Presence implementation is unfinished and not properly tested
- The authorisation data (`login(std::string auth, Buffer)`) should be a `Buffer` for consistency

Not implemented:
- Client reconnection after failure https://deepstream.io/info/specs/events/
- Message acknowledgements (requires timers) https://deepstream.io/info/specs/events/
- Records + record listening
- RPCs
Welcome to the SmartCity-RailLights wiki!

Main Vars
Role = client/device name
Status = green/red

Dependencies used:
- @grpc/grpc-js
- @grpc/proto-loader
- path
- node-schedule
- express: FrontEnd
- ejs: FrontEnd
- dayjs (time format)
- bootstrap

Functionality
- Connect to Server: When running the client/device the server print the name as signal that its being detected => PRINT IN BOTH ✅
- Time stamp: for the events => PRINT IN BOTH ✅
- Schedule change of lights: toggle in the lights at settled times as trains schedule => PRINT IN BOTH ✅
- Track of events: all events or/and get save to a txt file => SAVING ✅

Maybes:
- Add the print of the status when connecting to server

To Research/implement:
- Connect the functions to buttons:
  * button to connect and print the status on screen
  * button to events happening?
  * button to cut the execution in case of errors?
- Display the events to frontEnd
- How to cut the execution of a client/device from frontEnd in order to reset it


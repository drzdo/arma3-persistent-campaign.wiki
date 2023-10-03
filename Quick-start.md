Here's the fastest way to start.

- create new mission
- copy-paste scripts into the directory with `mission.sqm`
- that's it, no more additional setup is needed
- set up your mission however you want
- play the mission
- when mission is over but before showing "MISSION COMPLETE" and players started disconnecting - to save it you have two options:
  - write `/save` in chat
  - or write `call zdo_persist_save_fnc_saveAllAndShowMessage` in debug console
- in approximately 5 seconds the data will be saved to your local machine, and you will see the message about it
- now mission can be finally completed.

In editor:

- open back your original mission
- in debug console execute `call zdo_persist_editor_fnc_loadAllFromProfile`
- this will load everything into the layer named `Loaded <save time>`
- then you decide what to keep, to delete or to change
- and it is time to built the next mission based on the results of the previous one

![image](https://github.com/drzdo/arma3-persistent-campaign/assets/146330747/f446277b-8926-4478-b2a0-5881cea2f048)

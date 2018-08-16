## TODO
```backup.sh```
- [x] Add a "check variables" statement before the script executes anything... (should stop some bugs)
   * Only checks ```savemethod```&```autoupdate```for now
- [ ] Remove pushover dependency
- [x] Add option to toggle logging on or off
- [ ] Add function to use RCON instead of screen 
- [ ] Add cron file instructions
- [ ] **FIX** Pushover command leaving junk in terminal screen

***

```minecraft-server.service```
- [ ] Add an RCON version instead of screen
   * Use this awesome CLI [Rcon-cli](https://github.com/itzg/rcon-cli)
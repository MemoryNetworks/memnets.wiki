### Use Library to select models 

if the MemNets app is open, click on the *Library* (Book) icon to switch to other models directly w/o having to run separate main class 

### Script editor issue with JavaFX 11+ 

the *--module-path* messes with the in-app script editor.  

if you see compilation failures like "can't find javafx..."

try re-running the script.  

in most cases, you can get past fx errors and still successfully run a script with javafx dependencies  

*Big caveat: you can't directly reference javafx 11+...  you must use the scala api for javafx*

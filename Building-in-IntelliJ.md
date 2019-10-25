### To build in IntelliJ IDEA, follow these steps:

1. Close any current project to get *Welcome to IntelliJ IDEA* dialog
2. Import Project (page 1) 
   - navigate go to home dir 
   - *import from external model* checked 
   - *sbt* selected  
3. Import Project (page 2)
   - can keep all defaults except JDK
   - make sure Project JDK matches `FxVersion` in your **local** [project/Build.scala](https://github.com/MemoryNetworks/memnets/blob/master/project/Build.scala)
   - finish
3. Will take about 1-2 min to parse and create 
   - content of *Sync* tab at bottom show *memnet syncing*
4. Upon successful completion, should be able to open *memnet [memnet-root]* to see lots of modules
5. Build
6. In *fx* module
   - your **local** [DemosFX.scala](https://github.com/MemoryNetworks/memnets/blob/master/fx/src/main/scala/memnets/fx/demo/DemosFX.scala) 
   - Right-click on any _FX object and select *Run ...*


*The IntelliJ SBT support is outstanding!*
*NOTE: tested using IntelliJ IDEA Community 2019.2.3* 

The kotlin project in build.sbt will build EMPTY ja

You must manually build memnets-kotlin.jar in IntelliJ using these steps

0. Follow the steps to [build kotlin](https://github.com/MemoryNetworks/memnets/wiki/Building-in-IntelliJ) 

1. kotlin module and dependencies/libs are all setup (except for Kotlin runtime)
2. open *File -> Project Setting -> Modules*
3. click on *memnets-kotlin* where modules listed
4. in *Sources* tab on right, add *src\main\kotlin* as Source (only kotlin dir should be blue)
5. now open any kotlin file in **local** [kotlin demo dir](https://github.com/MemoryNetworks/memnets/tree/master/kotlin/src/main/kotlin/memnets/fx/demo) by double-clicking
   -  e.g., *src\main\kotlin\memnets\demo.fx\KCustomDemoFX.kt*
6. at top will set *Kotlin not configured*, click *Configure* on top right
7. select *Java* from *Configure* drop-down
8. can say *any module using kotlin* or just *kotlin* module
9. IntelliJ will add *\lib* to root dir with Kotlin runtime
10. can now right-click to run any KDsl*FX file
    -  if JAVAFX 11+, still need to use VM options in *Edit Configurations* [See JavaFX 11+](https://github.com/MemoryNetworks/memnets/wiki/Running-JavaFX-11---in-IntelliJ)



*NOTE: if sync build.sbt with IntelliJ after these steps, need to start at 2 again*

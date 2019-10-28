## Adding JavaFX 11+ --module runtime flag 

### Create *Appliation* configuration 

0.  Make sure your *JAVAFX_LIB* environment variable is set 
    - See [build.sbt](https://github.com/MemoryNetworks/memnets/blob/master/build.sbt)
1.  *Run -> Edit Configurations...*
2.  Use '+' icon to add *Application* configuration
    -  *Main class*: memnets.fx.demo.LorentzFX
    -  *VM options*: the rightmost expand icon allows multi-line paste 
3.  Copy and paste vm options shown here

```
--module-path ${JAVAFX_LIB}
--add-modules=ALL-MODULE-PATH
--add-opens=javafx.graphics/com.sun.javafx.css=ALL-UNNAMED
--add-exports=javafx.graphics/com.sun.javafx.scene=ALL-UNNAMED
--add-exports=javafx.graphics/com.sun.javafx.scene.traversal=ALL-UNNAMED
--add-exports=javafx.graphics/com.sun.javafx.css=ALL-UNNAMED
--add-exports=javafx.graphics/com.sun.javafx.geom=ALL-UNNAMED   
```
*no plans to add proper support for java modules in the near term*

### or Right-click to run

1.  navigate in the left *Project* window to your **local** [demo directory](https://github.com/MemoryNetworks/memnets/blob/master/fx/src/main/scala/memnets/fx/demo)
2.  open file and right-click to *Run* any object in *DemosFX.scala* or any *Dsl_FX.scala* 
     -  if javafx missing, you'll see something like: *java.lang.NoClassDefFoundError: javafx/application/Application*
     -  still need *Run -> Edit Configurations...*, but IDE created *Application/LorentFX* 
     -  need to paste in *VM options* above 

*NOTE: don't currently have a good/clean way to share the downloaded javafx jars SBT uses to the `--module` directory java needs at runtime.  Suggestions welcome*
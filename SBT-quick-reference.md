in Bash shell:

```bash
sbt clean
sbt test
sbt "project fx" "run"
sbt "project awt" "run"
sbt package
sbt reload
sbt publishLocal
sbt publishM2 (local)
```

in SBT shell:

```sbtshell
+ compile (CrossVersions)
++ 2.12.9 (change to version)
show discoveredMainClasses
projects // list projects
project fx // switch to "fx" project 
show runtime:fullClasspath // debug
```

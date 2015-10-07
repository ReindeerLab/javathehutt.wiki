### Clone repository
```
WORK_DIR=/work/dir/as/you/like/javathehutt
clone https://github.com/ReindeerLab/javathehutt.git $WORK_DIR
```

### Setup IDE
```
cd $WORK_DIR

# If you use eclipse
sh gradlew eclipse

# If you use IntelliJ IDEA
sh gradlew idea

# If you use Windows, use gradlew.bat
```

### Run
```
sh gradlew bootRun
```
## Generate Angular Bundle 
- Execute command
```
ng build --prod
```
- Copy the generated Dist folder files to resources -> public in the Maven Project

## Configure JAR packaging on build configuration 
- Create Project Artifact **(Build -> Build with Artifacts -> Artifacts)**
- Generate JAR from modules **(Build -> Build with Artifacts -> Artifacts -> Generate With Modules)**
- Check Project Manifest 

## Build
Generate Build **(Build -> Build with Artifacts -> Build)**
```
mvn Build
```


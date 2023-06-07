Chrysalis is very simple to integrate into your mod if you wish to use it!

## How to Integrate Chrysalis

![image](https://github.com/Sydokiddo/chrysalis/assets/94016034/50439124-ebb0-4f28-a9a0-e2432412f33c)

_The first step you're going to want to do is to list this line in your build.gradle within the dependencies tab:_

**include modImplementation("maven.modrinth:chrysalis:${project.chrysalis_version}")**

_(The include is not necessary and can work fine without it, but without it, you'll need to download Chrysalis separately to run your mod once it has been exported.)_

![image](https://github.com/Sydokiddo/chrysalis/assets/94016034/9f59e44c-9e57-41bb-9215-85f0f1b7b2bc)

_Next, you're going to want to put this in your gradle.properties file:_

**chrysalis_version=(Version Number)**

_Do make sure that the version number you've inputted is the correct version of Chrysalis that you're trying to implement!_

![image](https://github.com/Sydokiddo/chrysalis/assets/94016034/f3925bc9-ff27-49c8-9888-c985538594c2)

_Last step you're going to want to do is to put this line in your fabric.mod.json file underneath the "depends" tab:_

**"chrysalis": "(Version Number)"**

_Make sure both inputted version numbers are identical, and once you've done all three of these steps, you can build your project and it will download Chrysalis into it for you!_
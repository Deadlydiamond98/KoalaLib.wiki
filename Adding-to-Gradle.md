# 1.20.1

To add the library to your Project in 1.20.1 add the following

build.gradle
```
repositories {
    maven {
	name = "Modrinth"
        url = "https://api.modrinth.com/maven"
    }
}

dependencies {
    modImplementation "maven.modrinth:magic-bar-lib:${magic_bar_lib_version}"
}
```

gradle.properties
```
magic_bar_lib_version=1.0.0
```

fabric.mod.json (Only if you want the mod to scream at you for not having Magic Bar Lib installed)
```
{
    "depends": {
        "magic-bar-lib": ">=1.0.0"
    }
}
```
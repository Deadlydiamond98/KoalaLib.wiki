Important: You also need to add MidnightLib!

# 1.20.1

To add the library to your Project in 1.20.1 add the following

build.gradle
```
repositories {
    maven {
        url "https://cursemaven.com"
    }
}

dependencies {
    modImplementation "curse.maven:magicbarlib-1075641:${magic_bar_lib_version}"
}
```

gradle.properties
```
magic_bar_lib_version=5591358
```

fabric.mod.json
```
"depends": {
    "midnightlib": ">=1.0.0"
}
```
# 1.21

To add the library to your Project in 1.21 add the following

build.gradle
```
repositories {
    maven {
        url "https://cursemaven.com"
    }
}

dependencies {
    modImplementation "curse.maven:magicbarlib-1075641:${magic_bar_lib_version}"
}
```

gradle.properties
```
magic_bar_lib_version=5591375
```

fabric.mod.json
```
"depends": {
    "midnightlib": ">=1.0.0"
}
```
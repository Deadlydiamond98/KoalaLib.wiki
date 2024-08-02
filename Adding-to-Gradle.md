# 1.20.1 / 1.21

To add the library to your Project in 1.20.1 / 1.21 add the following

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
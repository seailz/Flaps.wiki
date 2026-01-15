## For server owners
Simply download [the latest release](https://github.com/seailz/Flaps/releases) and add the plugin to your server.

## For developers
To use Flaps in your plugin (allowing you to control when effects activate), add the following repository and dependency to your build system, replacing `LATEST_VERSION` with the [latest release](https://github.com/seailz/Flaps/releases):

**Gradle**
```gradle
	dependencyResolutionManagement {
		repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
		repositories {
			mavenCentral()
			maven { url 'https://jitpack.io' }
		}
	}
```

```gradle
	dependencies {
	        compileOnly 'com.github.seailz:flaps:LATEST_VERSION'
	}
```

**Maven**
```xml
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
```

```xml
	<dependency>
	    <groupId>com.github.seailz</groupId>
	    <artifactId>flaps</artifactId>
	    <version>LATEST_VERSION</version>
            <scope>provided</scope>
	</dependency>
```

Then, add `depend: [ Flaps ]` to your plugin.yml file so that Flaps loads first.
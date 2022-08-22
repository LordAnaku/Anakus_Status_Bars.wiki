## Repositories
```gradle
repositories {
	maven { url "https://s01.oss.sonatype.org/content/repositories/releases" } 
	maven { url "https://maven.shedaniel.me/" }
	maven { url "https://maven.terraformersmc.com/" }
}
```
## Dependencies
```gradle
dependencies {
	// Anaku's Status Bar
	modImplementation "io.github.lordanaku:anakus_status_bars:${project.anaku_status_bars_version}"

	// ModMenu
	modImplementation "com.terraformersmc:modmenu:${project.modmenu_version}"

	// Cloth Config
	modApi("me.shedaniel.cloth:cloth-config-fabric:${project.cloth_version}") {
		exclude(group: "net.fabricmc.fabric-api")
	}
	include "me.shedaniel.cloth:cloth-config-fabric:${project.cloth_version}"
}
```
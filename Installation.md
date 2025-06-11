## Requirements

Before installing Brain4J, make sure you have:

- **Java 21+** installed on your system.
- **Gradle** or **Maven** for dependency management.

## Installation Methods

### **Using Gradle**

Add the following to your `build.gradle` file:

```groovy
repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.brain4j-org.brain4j:brain4j-core:latest-version'
    implementation 'com.github.brain4j-org.brain4j:brain4j-math:latest-version'
}
```

### **Using Maven**

Add this to your pom.xml:

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.brain4j-org.brain4j</groupId>
        <artifactId>brain4j-core</artifactId>
        <version>latest-version</version>
    </dependency>
    <dependency>
        <groupId>com.github.brain4j-org.brain4j</groupId>
        <artifactId>brain4j-math</artifactId>
        <version>latest-version</version>
    </dependency>
</dependencies>
```

Replace latest-version with the most recent release (2.9.0 as of 04/06/25)

## Next Steps

Check out [[Getting Started]]
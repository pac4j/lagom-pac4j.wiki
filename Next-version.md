The next version 1.1.0-SNAPSHOT is under development.

Maven artifacts are built via Travis: [![Build Status](https://travis-ci.org/pac4j/lagom-pac4j.png?branch=master)](https://travis-ci.org/pac4j/lagom-pac4j) and available in the [Sonatype snapshots repository](https://oss.sonatype.org/content/repositories/snapshots/org/pac4j). This repository must be added in your build system. 

1) **SBT** (`build.sbt`)

```scala
resolvers ++= Resolver.sonatypeRepo("snapshots")
```

2) **Maven** (`pom.xml`)
```xml
<repositories>
  <repository>
    <id>snapshots-repo</id>
    <url>https://oss.sonatype.org/content/repositories/snapshots</url>
    <releases><enabled>false</enabled></releases>
    <snapshots><enabled>true</enabled></snapshots>
  </repository>
</repositories>
```
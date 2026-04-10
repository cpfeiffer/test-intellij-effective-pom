This repository demonstrates a difference of the effective pom in plain maven
`mvn help:effective-pom` vs. the same functionality in IntelliJ.

By using the maven-tiles-plugin with the net.kemitix.tiles:pmd:3.2.0 tile
(see https://repo1.maven.org/maven2/net/kemitix/tiles/pmd/3.2.0/pmd-3.2.0.xml)
the pom is extended with the contents of the pmd tile, as evidenced by
`mvn help:effective-pom`

The effective pom in IntelliJ via Maven -> Show Effective POM lacks all the
content of the pmd tile.

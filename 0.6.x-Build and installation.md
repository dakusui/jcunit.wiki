# Installation
JCUnit requires Java SE6 or later.
It is tested using ```JUnit``` (4.12) and ```mockito-core``` (1.9.5).

## Maven coordinate
First of all, you will need to link JCUnit to your project.
Below is a pom.xml fragment to describe jcunit's dependency.
Please add it to your project's pom.xml

```xml

    <dependency>
      <groupId>com.github.dakusui</groupId>
      <artifactId>jcunit</artifactId>
      <version>[0.6.0,)</version>
    </dependency>

```


## Building from source
You can build ```combinatoradix``` by getting the source code from github.

```

    $ git clone https://github.com/dakusui/jcunit.git
    ...
    $ cd combinatoradix
    ...
    $ mvn install
    ...
    $
```

You will find a compiled jar file ```jcunit-{X.Y.Z}-SNAPSHOT.jar``` under
 ```target/``` directory. Place the file somewhere handy and include it in your classpath.

To use the jar file created by this procedure in a maven based project, include
following dependency in your pom.xml

```xml

    <dependency>
      <groupId>com.github.dakusui</groupId>
      <artifactId>jcunit</artifactId>
      <version>0.5.8-SNAPSHOT</version>
    </dependency>

```

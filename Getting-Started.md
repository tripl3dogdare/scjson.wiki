# Installation

~~You can install ScJson as a project dependency by adding the following to your `build.sbt` file:~~ I'm working on it!

```scala 
resolvers += "jitpack" at "https://jitpack.io"
libraryDependencies += "com.github.tripl3dogdare" %% "scjson" % "1.0"
```

# Importing

ScJson can be fully imported using the following statement:

```scala
import com.tripl3dogdare.scjson._
```

It's recommended to always use the full wildcard import, as this provides access to the JSON AST types, implicit conversions, and DSL syntax for creating JSON.
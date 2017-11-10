# Installation

You can install ScJson as a project dependency by adding the following to your `build.sbt` file:

```scala
resolvers += "ScJson releases" at "https://github.com/tripl3dogdare/scjson/raw/master/releases/"
libraryDependencies += "com.tripl3dogdare" %% "scjson" % "1.0"
```

# Importing

ScJson can be fully imported using the following statement:

```scala
import com.tripl3dogdare.scjson._
```

It's recommended to always use the full wildcard import, as this provides access to the JSON AST types, implicit conversions, and DSL syntax for creating JSON.
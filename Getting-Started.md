# Installation

Work is being done on getting ScJson available through standard SBT dependency management. For now, you can download [the latest release](https://github.com/tripl3dogdare/scjson/releases) and add it as an [unmanaged dependency](http://www.scala-sbt.org/0.13/docs/Library-Dependencies.html), or download [the source file](https://github.com/tripl3dogdare/scjson/blob/master/src/main/scala/com/tripl3dogdare/scjson/ScJson.scala) and add it to your own project.

# Importing

ScJson can be fully imported using the following statement:

```scala
import com.tripl3dogdare.scjson._
```

It's recommended to always use the full wildcard import, as this provides access to the JSON AST types, implicit conversions, and DSL syntax for creating JSON.

See the [[API Reference|api-reference]] for details on usage.
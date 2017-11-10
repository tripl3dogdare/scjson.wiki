# Importing

```scala
import com.tripl3dogdare.scjson._
```

# Type Listings

These are all the types used by ScJson. Inherited methods are not listed on subclasses for the sake of brevity.

- `type JsonMap = Map[String, JsonValue[_]]`
  - The underlying type of a JsonObject. Used for written simplicity.
- `type JsonList = List[JsonValue[_]]`
  - The underlying type of a JsonArray. Used for written simplicity.
- `sealed abstract trait JsonValue[T <% JsonValue[_]]`
  - Superclass of all JSON types.
  - Fields:
    - `val value:T`
      - Contains the base value represented by this JsonValue.
  - Methods:
    - `def mkString:String` 
      - Converts this JsonValue to it's JSON-formatted string representation.
    - `def as[A <% JsonValue[_]]:A` 
      - Typecasts this JsonValue to another type. A more type-safe shortcut for `asInstanceOf`, as it doesn't allow values that can't be converted to JSON.
- `sealed abstract class JsonCollection[K <: JsonValue, T <% JsonValue[_]] extends JsonValue[T]`
  - A JSON collection such as an array or object.
  - Methods:
    - `def getTyped[A <% JsonValue[_]](key:K):A`
      - Gets a value from the collection as the specified JSON type.
    - `def getObject(key:K):JsonObject` 
      - Shortcut for `getTyped[JsonObject](key)`.
    - `def getObj(key:K):JsonObject` 
      - Shortcut for `getObject(key)`.
    - `def getArray(key:K):JsonArray` 
      - Shortcut for `getTyped[JsonArray](key)`.
    - `def getArr(key:K):JsonArray` 
      - Shortcut for `getArray(key)`.
    - `def getString(key:K):JsonString` 
      - Shortcut for `getTyped[JsonString](key)`.
    - `def getInt(key:K):JsonInt` 
      - Shortcut for `getTyped[JsonInt](key)`.
    - `def getFloat(key:K):JsonFloat` 
      - Shortcut for `getTyped[JsonFloat](key)`.
    - `def getBoolean(key:K):JsonBoolean` 
      - Shortcut for `getTyped[JsonBoolean](key)`.
    - `def getNull(key:K):JsonNull` 
      - Shortcut for `getTyped[JsonNull](key)`.
    - `def |(key:K):JsonCollection[JsonValue[_]]` 
      - Gets the JSON collection mapped to the given key.
      - Example: `person | "contacts" | 2`
      - Javascript equivalent: `person.contacts[2]`
    - `def $(key:K):JsonValue[_]` 
      - Gets the JSON value mapped to the given key.
      - Example: `person | "contacts" | 2 $ "phone"`
      - Javascript equivalent: `person.contacts[2].phone`
- `case class JsonObject(value:JsonMap) extends JsonCollection[JsonString, JsonMap]`
- `case class JsonArray(value:JsonList) extends JsonCollection[JsonInt, JsonList]`
- `sealed abstract trait JsonAtom[T] extends JsonValue[T]`
  - Any JSON value that is not a collection.
  - Methods:
    - `override def toString:String`
      - Delegates to `toString` on the raw value.
- `case class JsonString(override val value:String) extends JsonAtom[String]`
- `case class JsonInt(override val value:Int) extends JsonAtom[Int]`
- `case class JsonFloat(override val value:Float) extends JsonAtom[Float]`
- `case class JsonBoolean(override val value:Boolean) extends JsonAtom[Boolean]`
- `case class JsonNull extends JsonAtom[Null]`
- `case class JsonParseError extends Exception("Error while parsing JSON")`

# DSL Methods

These methods are automatically in scope when ScJson is imported.

## `parseJson(from:String):JsonValue[_]`

Parses a string to JSON.

- Parameters:
  - `from:String` The string to convert to JSON.
- Returns:
  - `JsonValue` The parsed JSON, ready to use.
- Throws:
  - `JsonParseError`

## `obj(pairs:(String, JsonValue[_])*):JsonObject`

Shorthand method to create a JSON object. Equivalent to `JsonObject(Map[String, JsonValue[_]](...))`.

Example: 

```scala
obj(
  "key1" -> "value1",
  "key2" -> 63,
  "key3" -> true
) // => JsonObject(Map(...))
```

- Parameters:
  - `pairs:(String, JsonValue[_])*` The key/value pairs to convert to JSON.
- Returns:
  - `JsonObject` The converted object.

## `arr(elems:JsonValue*):JsonArray`

Shorthand method to create a JSON array. Equivalent to `JsonArray(List[JsonValue[_]](...))`.

Example:

```scala
arr(
  "Dave",
  123,
  false
) // => JsonArray(List(...))
```

- Parameters:
  - `elems:JsonValue[_]*` The elements of the array to convert to JSON.
- Returns:
  - `JsonArray` The converted array.

# Implicit conversions

All implicit conversion methods used by ScJson take the form `from2to(from:From):To`. They are listed here in shorthand form for simplicity.

## Raw values to JSON

| From Type | implicitly | To Type |
| :--- | :---: | ---: |
| JsonMap | `map2json` | JsonObject
| JsonList       | `arr2json` | JsonArray
| String                 | `str2json` | JsonString
| Int                    | `int2json` | JsonInt
| Float                  | `flt2json` | JsonFloat
| Boolean                | `bln2json` | JsonBoolean
| Null                   | `nul2json` | JsonNull

## JSON to raw value

| From Type | implicitly | To Type |
| :--- | :---: | ---: |
| JsonObject  | `json2map` | JsonObject
| JsonArray   | `json2arr` | JsonArray
| JsonString  | `json2str` | String
| JsonInt     | `json2int` | Int
| JsonFloat   | `json2flt` | Float
| JsonBoolean | `json2bln` | Boolean
| JsonNull    | `json2nul` | Null
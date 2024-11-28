# Getting Started with LightDB

Welcome to the LightDB Getting Started tutorial. This guide will walk you through setting up and using **LightDB**, a high-performance embedded database. We'll use a sample application to explore its key features.

---

## Prerequisites

Ensure you have the following:

- **Scala** installed
- **SBT** (Scala Build Tool) installed
- Familiarity with **ScalaTest** for unit testing

---

## Setup

### Add LightDB to Your Project

Add the following dependency to your `build.sbt` file:

```scala
libraryDependencies += "com.yourorganization" %% "lightdb" % "1.0.0"
```

Replace `"1.0.0"` with the latest version available.

---

## Project Structure

Your project should have the following structure:

```
src
├── main
│   └── scala
│       └── YourApp.scala
└── test
    └── scala
        └── spec
            └── AbstractBasicSpec.scala
```

---

## Example: Defining Models and Collections

### Step 1: Define Your Models

LightDB uses **case classes** and **DocumentModel** for schema definitions. Here's an example of defining a `Person` and `City`:

```scala
case class Person(
  name: String,
  age: Int,
  city: Option[City] = None,
  nicknames: Set[String] = Set.empty,
  friends: List[Id[Person]] = Nil,
  _id: Id[Person] = Person.id()
) extends Document[Person]

object Person extends DocumentModel[Person] with JsonConversion[Person] {
  override implicit val rw: RW[Person] = RW.gen

  val name: I[String] = field.index("name", _.name)
  val age: I[Int] = field.index("age", _.age)
  val city: I[Option[City]] = field.index("city", _.city)
  val nicknames: I[Set[String]] = field.index("nicknames", _.nicknames)
  val friends: I[List[Id[Person]]] = field.index("friends", _.friends)
}
```

```scala
case class City(name: String)

object City {
  implicit val rw: RW[City] = RW.gen
}
```

### Step 2: Create the Database Class

Define the database with collections for each model:

```scala
class MyDatabase extends LightDB {
  lazy val people: Collection[Person, Person.type] = collection(Person)
  lazy val cities: Collection[City, City.type] = collection(City)
}
```

---

## Using the Database

### Step 1: Initialize the Database

Instantiate and initialize the database:

```scala
val db = new MyDatabase
db.init()
```

### Step 2: Insert Data

Add records to the database:

```scala
val adam = Person(name = "Adam", age = 21)
db.people.transaction { implicit transaction =>
  db.people.insert(adam)
}
```

### Step 3: Query Data

Retrieve records using filters:

```scala
db.people.transaction { implicit transaction =>
  val peopleIn20s = db.people.query.filter(_.age BETWEEN 20 -> 29).toList
  println(peopleIn20s)
}
```

---

## Testing with ScalaTest

LightDB integrates well with testing frameworks like ScalaTest. Here's how you can write tests:

```scala
class PersonSpec extends AbstractBasicSpec {
  "The database" should {
    "insert and retrieve a person" in {
      val db = new MyDatabase
      db.init()

      val adam = Person(name = "Adam", age = 21)
      db.people.transaction { implicit transaction =>
        db.people.insert(adam)
      }

      db.people.transaction { implicit transaction =>
        val retrieved = db.people(adam._id)
        retrieved should be(adam)
      }
    }
  }
}
```

---

## Features Highlight

1. **Transactions:** 
   LightDB ensures atomic operations within transactions.

2. **Indexes:** 
   Support for various indexes, like tokenized and field-based, ensures fast lookups.

3. **Aggregation:** 
   Perform aggregations such as `min`, `max`, `avg`, and `sum`.

4. **Streaming:** 
   Stream records for large-scale queries.

5. **Backups and Restores:**
   Backup and restore databases seamlessly.

---

## Advanced Queries

### Aggregations

```scala
db.people.transaction { implicit transaction =>
  val results = db.people.query
    .aggregate(p => List(p.age.min, p.age.max, p.age.avg, p.age.sum))
    .toList
  println(results)
}
```

### Grouping

```scala
db.people.transaction { implicit transaction =>
  val grouped = db.people.query.grouped(_.age).toList
  println(grouped)
}
```

---

## Backup and Restore

Backup your database:

```scala
DatabaseBackup.archive(db, new File("backup.zip"))
```

Restore from a backup:

```scala
DatabaseRestore.archive(db, new File("backup.zip"))
```

---

## Clean Up

Dispose of the database when done:

```scala
db.dispose()
```

---

## Conclusion

This guide provided an overview of using **LightDB**. Experiment with its features to explore the full potential of this high-performance database. For advanced use cases, consult the API documentation.
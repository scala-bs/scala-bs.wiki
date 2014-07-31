This page contains our notes for the first meeting.


## Talks


### Scala for Java Programmers

+ (bei allen Beispielen: Ausführliche Typen, etc.)
+ Was heißt _Scala_?
+ Woher kommt Scala?
+ Wie alt ist Scala?
+ Scala läuft auf der JVM
+ Scala ist Typesafe
+ Java Code nehmen und in Scala umformen
+ Hallo World Program (kein Main, build in Singletons)
+ Vererbung
+ Traits
+ for-Comprehensions
+ More complex Java Example umformen in Scala
+ Zusammenfassen: Regeln, die man beachten muss, um Java Code in Scala umzuformen
+ Message: Java Programmers can code Scala intuitively


### Awesome Scala

+ No Boilerplate: Semikolon, Punkte und Typen weglassen. Rapid Prototyping.
+ Implicits
+ for-comprehensions auseinander nehmen (wie sind die implementiert)
    + Examples for Monads
    + Higher Order Functions (vs. Java8)
    + Functional programming in Scala
+ Parallel Collections
+ Pattern Matching
+ Message: But wait, there is more (maybe more in the future)!
    + Macros
    + DSLs


### Beyond Scala’s Standard Library

+ sbt
    + build.sbt (Maven)
    + compile (continuous compilation), run, package (build JAR), assembly (extensible, runnable JAR)
    + Activator
+ Akka
    + Standard Beispiel (1 Master, 2 Worker, Textlänge) (son typisches Map Reduce Beispiel)
    + Routing
    + Remote
    + Cluster
+ ScalaTest
    + kleines Beispiel, das zeigt, wie viel geiler das im Vergleich zu JUnit ist.
+ Message: Und es gibt noch so viel mehr.
    + Spray.io
    + Play
    + scalaz
    + Spores
    + maybe more
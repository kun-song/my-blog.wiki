Welcome to the blog-gitbook-sk wiki!

http://www.sczyh30.com/posts/Distributed-System/distributed-system-base/

```scala
val dir = new File("/Users/satansk/Projects/github/redis-in-action/src/main/java/com/satansk/redis");

dir.listFiles()
  .map(Source.fromFile)
  .map(_.getLines)
  .map(_.filter(isAnnotation))
  .foreach(_.foreach(println))

def isAnnotation(x: String): Boolean =
  if (x.contains("@Path") || x.contains("@GET") || x.contains("@POST")) true
  else false
```
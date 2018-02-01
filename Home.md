Welcome to the blog-gitbook-sk wiki!

http://www.sczyh30.com/posts/Distributed-System/distributed-system-base/

https://doc.akka.io/docs/akka-http/10.0.11/scala/http/routing-dsl/directives/basic-directives/extractUri.html#extracturi

// tests:
Get("/") ~> route ~> check {
  // tests are executed with the host assumed to be "example.com"
  responseAs[String] shouldEqual "Full URI: http://example.com/"
}
Get("/test") ~> route ~> check {
  responseAs[String] shouldEqual "Full URI: http://example.com/test"
}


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
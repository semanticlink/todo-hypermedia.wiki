
## Contents

* [aws setup](aws-configure.md)
* [api.todo.semanticlink.io](aws-api.todo.semanticlink.io.md)
* [todo.semanticlink.io](aws-todo.semanticlink.io.md)
* [cdn.semanticlink.io](aws-cdn.semanticlink.io.md) and [cache invalidation](aws-publish-cache-invalidation.md)
* [Auth0](autho.md)

## Deployment




                  Security      Networking                  Compute          Storage         Database       Management
                                & Content Delivery




                                +----------+                               +------------+
    AWS                  cdn    |          |                               | S3         |
          +-+--+----------------+Cloudfront+-------------------------------+            |
            ^  |         todo   |          |                               |  javascript|
            |  +----------------+          +-------------------------------+  html      |
            |  |                +----------+                               |            |
            |  |                                                           |    zip     |
            |  |                                                           +-----+------+
            |  |                      +----------+         +----------+          |           +---------+    +---------+
            |  |                      |          |         |          |          |           |DynamoDb |    | Cloud   |
            |  |           api.todo   | API      |         | Lambda   |  <-------+           |         |    | watch   |
            |  +----------------------+ Gateway  +---------+          |                      |         |    |         |
            |                         |          |         |          +----------------------+         |    |         |
            |                         +----------+         +--------+-+                      +---------+    +----+----+
            |                                                       |                                            |
            |     +----------+                                      |                                            |
            |     |          |                                      +--------------------------------------------+
            +-----+ Cert     |                                                    logs
                  | Manager  |
                  |          |
                  |          |
                  +----------+
                  +----------+
                  | IAM      |
                  |          |                       todo --> todo.semanticlink.io
                  |          |                       cdn  |-> cdn.semanticlink.io
                  +----------+                       api  --> api.semanticlink.io


    Dreamhost     +-----------+
                  | CNAME     |
                  | records   |
                  | (todo, api, cdn)
                  +-----------+


                  +-----------+
    Auth0         |           |
                  | SPA (todo)|
                  | App (api) |
                  |           |
                  | Users     |
                  |           |
                  +-----------+


## Login to [aws console](https://console.aws.amazon.com)

![](img/2018-08-25_134355.png)
![](img/2018-08-25_134413.png)

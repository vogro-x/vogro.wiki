Sometimes we need to organize multiple handlers into a group, they have the same URL prefix, and there may be global middleware in the group.
`Context::makeGroup()`

``` C++
auto userGroup = server.makeGroup("/user", [](vogro::Context &ctx) {
        ctx.response->addBody("hello from group global handler<br>");
        ctx.Next();
});
{
    userGroup->Get("/get", TestHandler1, TestHandler2, TestHandler3);

    userGroup->Post("/post", [](vogro::Context &ctx) {
            ctx.response->addBody("post");
     });

     userGroup->Put("/put", [](vogro::Context &ctx) {
        ctx.response->addBody("put");
    });

    userGroup->Delete("/delete", [](vogro::Context &ctx) {
        ctx.response->addBody("delete");
    });
}
```
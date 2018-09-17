Welcome to the vogro wiki!
# Quick Start
``` c++
#include "handlers.hpp"
#include "https.hpp"
int main()
{
    vogro::Server server(12532, 4,"secret/server.crt","secret/server.key");

    server.Use([](vogro::Context& ctx) {
        std::cout << "coming................" << std::endl;
        ctx.setValue("key", "hhhhhh");
        ctx.Next();
    });

    server.addRoute("/", "GET", [](vogro::Context& ctx) {
        ctx.response->addBody("<h1>Index Page</h1>");
        return;
    });

    server.addRoute("/username/{str:name}/", "GET", [](vogro::Context& ctx) {
        auto name = ctx.request->getPathParam("name");
        auto key = ctx.getValue("key");
        ctx.response->addBody(name);
        ctx.response->addBody(key);
        return;
    });

    server.addRoute("/course/{str:coursename}/user/{int:id}/", "GET", [](vogro::Context& ctx) {
        auto coursename = ctx.request->getPathParam("coursename");
        auto id = ctx.request->getPathParam("id");
        ctx.response->addBody("coursename:" + coursename + ",id: " + id);
        return;
    });

    server.addRoute("/a/post/", "POST", [](vogro::Context& ctx) {
        auto json = ctx.request->GetJsonTree();
        auto name = json.get<std::string>("name");
        ctx.response->addBody(name);
        return;
    });

    server.onError(404, [](vogro::Request& request, vogro::Response& response) {
         response.addBody("<h1>Custom Not Found</h1>");
         return;
    });

    auto userGroup = server.makeGroup("/user", [](vogro::Context& ctx) {
        ctx.response->addBody("hello from group global handler<br>");
        ctx.Next(); 
    });
    {
        userGroup->Get("/get", TestHandler1, TestHandler2, TestHandler3);

        userGroup->Post("/post", [](vogro::Context& ctx) {
            ctx.response->addBody("post");
        });

        userGroup->Put("/put", [](vogro::Context& ctx) {
            ctx.response->addBody("put");
        });

        userGroup->Delete("/delete", [](vogro::Context& ctx) {
            ctx.response->addBody("delete");
        });
    }


    server.Get("/ggg",TestHandler1,TestHandler2,TestHandler3);

    server.runServer();

    return 0;
}


```
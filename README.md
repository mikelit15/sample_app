# Phoenix Tutorial sample app

This exercise from Binh Tran's *Phoenix Tutorial: Learn Web Development with Phoenix* gives a beginning Elixir developer a short request to trace from URL to response. Visit `/` and the entire page reads `hello, world!`.

![The browser displays hello, world! at the top left.](docs/screenshots/home.png)

## Where the greeting comes from

When the browser requests `GET /`, the Phoenix router matches the path to `PageController.hello/2`. The action calls `html/2` with the greeting. You can see the same lowercase text and comma in a browser or in the response body from `curl http://localhost:4000/`. [Router](lib/sample_app_web/router.ex) · [Page controller](lib/sample_app_web/controllers/page_controller.ex)

The controller also has a `home/2` action that renders a HEEx template. Editing that template changes what `home/2` would render. To change the page at the current URL, edit the text in `hello/2`. The controller test still expects the welcome page from the original template. [Home template](lib/sample_app_web/controllers/page_html/home.html.heex) · [Controller test](test/sample_app_web/controllers/page_controller_test.exs)

## What Phoenix does for a one-line page

The request carries a connection object and a map of parameters into the controller. The function's second argument is named `_params` because the action does not use it. Try `/?name=Ada` locally. Nothing in the action reads `name`, so the response is still `hello, world!`. A refresh repeats the same request without creating a record. PostgreSQL is part of the project's standard setup, but the greeting itself never queries it.

To compare the response with a rendered page, point the same route at `:home` in a local copy. The browser will then show the generated template the test is looking for. Keeping the URL fixed makes it easier to see what the controller contributes.

## Check the route from a terminal

With the server running, request the root and then the path that matches the action's name.

```sh
curl -i http://localhost:4000/
curl -i http://localhost:4000/hello
```

The first request returns status 200, an HTML content type and the body `hello, world!`. The second returns 404. The router only exposes `hello/2` at `/`. To see which path Phoenix registered, run `mix phx.routes` and find the `GET /` entry beside `PageController :hello`. This also explains why adding a name to the root's query string leaves the greeting intact while adding a path segment changes the result.

## Run locally

Use Elixir 1.19.1, Erlang/OTP 28.1.1 and a local PostgreSQL role that can create `sample_app_dev`. From the repository root, run `mix setup`, then `mix phx.server`. The setup task prepares the database and assets. [Development database settings](config/dev.exs) · [Open the greeting](http://localhost:4000/)

# Phoenix Tutorial sample app

This is the sample application for Binh Tran's *Phoenix Tutorial: Learn Web Development with Phoenix*. At this stage, the public home page displays `hello, world!` The project is a small example of how a Phoenix router hands a request to a controller.

## Run locally

Use Elixir 1.19.1 with Erlang/OTP 28.1.1, the pair in the [buildpack configuration](elixir_buildpack.config). Start PostgreSQL on localhost. Check that the database settings in [config/dev.exs](config/dev.exs) match a local PostgreSQL role that can create `sample_app_dev`.

Start the app from the repository root.

```sh
mix setup
mix phx.server
```

If Mix prompts to install Hex or Rebar, accept the prompts. The setup alias fetches dependencies, creates the development database, runs migrations and seeds, and builds the browser assets.

Open [the home page](http://localhost:4000/) or check the response from a second terminal.

```sh
curl http://localhost:4000/
```

The response body is `hello, world!`, including the lowercase letters and comma. Press Ctrl+C to stop the server.

![The browser displays hello, world! in lowercase at the top left.](docs/screenshots/home.png)

*The browser renders the controller's HTML response directly.*

## Trace the request

The [router](lib/sample_app_web/router.ex) sends `GET /` to `PageController.hello/2`. The [controller](lib/sample_app_web/controllers/page_controller.ex) returns the greeting directly with `html/2`. The generated [home template](lib/sample_app_web/controllers/page_html/home.html.heex) belongs to the separate `home/2` action.

The [page controller test](test/sample_app_web/controllers/page_controller_test.exs) still checks for the generated Phoenix welcome text at `/`. That expectation differs from the greeting served by the current route.

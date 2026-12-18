# asio-load-balancer

A round-robin HTTP load balancer in C++17 on **Boost.Asio**.

It accepts client connections, picks the next backend in rotation (a mutex-guarded index, so it is safe across threads), connects to it asynchronously, forwards the request, and relays the response back. All I/O is non-blocking on one `io_context`, using `async_connect`, `async_read_until` and `async_write` with shared ownership of each socket pair.

```
LoadBalancer/   backend selection and request/response proxying
Networking/     TCP server, connection and HTTP server wrappers
main.cpp        configures the backend list and starts the event loop
```

## Building

Needs CMake 3.27+ and Boost.

```sh
cmake -B build && cmake --build build
./build/LoadBalancerApp
```

Set the backends in `main.cpp`.

**Next steps:** health checks, least-connections selection, and streaming bodies larger than one buffer.

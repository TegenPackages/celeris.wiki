# Celeris Wiki

## Overview

Celeris is a high-performance backend technology built with C++. Inspired by the Latin word for "fast" or "rapid," Celeris is designed to provide a modern and efficient way to build backend APIs. It combines the power of C++ with a clean, developer-friendly API similar to popular frameworks like FastAPI and Node.js.

## Features

- **High Performance**: Utilizes the speed of C++ to deliver fast and efficient API handling for high-demand applications.
- **Dynamic Routing**: Easily define routes with support for both GET and POST methods.
- **JSON Handling**: Built-in support for JSON serialization and deserialization using the nlohmann JSON library.
- **Extensible**: Modular design allows for easy addition of new features and extensions.

## Installation

To get started with Celeris, follow these steps:

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/Alazar42/Celeris.git
   ```

2. **Build the Project**:
   ```bash
   cd Celeris
   mkdir build && cd build
   cmake ..
   make
   ```

## Getting Started

Here’s a basic example of setting up a simple server with Celeris:

```cpp
#include "celeris/celeris.hpp"
#include <nlohmann/json.hpp>

int main() {
    // Create a Celeris server instance
    Celeris app(8080);

    // Define a simple GET route
    app.get("/hello", [](const Request& req, Response& res) {
        nlohmann::json json_response = {{"message", "Hello, world!"}};
        res.set_json(json_response);
    });

    // Define a POST route
    app.post("/echo", [](const Request& req, Response& res) {
        nlohmann::json json_request = nlohmann::json::parse(req.body);
        res.set_json(json_request);
    });

    // Start the server
    app.listen();

    return 0;
}
```

## Contributing

Celeris is in active development, and contributions are welcome! To contribute:

1. **Fork the Repository**.
2. **Create a New Branch**:
   ```bash
   git checkout -b feature-branch
   ```
3. **Make Your Changes**.
4. **Submit a Pull Request**.

## License

Celeris is licensed under the GNU General Public License. See the [LICENSE](LICENSE) file for more information.

## Contact

For questions, issues, or feature requests, please open an issue on GitHub or contact us at [alazartesfaye42@gmail.com](mailto:alazartesfaye42@gmail.com).
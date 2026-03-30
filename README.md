# Nginx HTTP Match Location Module

## Overview

The **ngx_http_match_location_module** is a custom Nginx module that provides a variable `match_location`, which returns the name of the location block that matches the current HTTP request.

This module is useful for debugging or logging purposes, allowing you to inspect which location block is handling a specific request.

## Features

- **Custom Variable**: Adds a new Nginx variable `$match_location` that dynamically retrieves the name of the matched location block.
- **Lightweight**: Minimal overhead with a simple implementation.
- **Integration**: Fully integrates with Nginx's variable system.

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd ngx_http_match_location_module
   ```

2. Compile the module with Nginx:
   ```bash
   ./configure --add-module=/path/to/ngx_http_match_location_module
   make
   make install
   ```

3. Restart Nginx:
   ```bash
   sudo nginx -s reload
   ```

## Configuration

To use the module, simply reference the `$match_location` variable in your Nginx configuration. For example:

```nginx
http {
    server {
        listen 80;

        location /example {
            add_header X-Match-Location $match_location;
        }
    }
}
```

In this example, the `X-Match-Location` response header will contain the name of the matched location block.

## Implementation Details

- **Variable Registration**: The module registers the `$match_location` variable during the preconfiguration phase using the `ngx_http_add_variable` function.
- **Variable Handler**: The `ngx_http_match_location_variable` function retrieves the name of the matched location block from the `ngx_http_core_loc_conf_t` structure.
- **Caching**: The variable is marked as non-cacheable (`v->no_cacheable = 1`) to ensure the value is always up-to-date for each request.

## Code Structure

- `ngx_http_location_module.c`: Contains the implementation of the module, including variable registration and handler logic.

## Limitations

- The module does not define any configuration directives.
- The `$match_location` variable is non-cacheable, which may slightly impact performance under high load.

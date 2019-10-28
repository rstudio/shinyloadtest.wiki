`shinyloadtest::record_session()` attempts to determine whether or not the target application requires authentication. The following sequence diagram roughly illustrates the interactions that occur when the target application requires authentication.

[[/images/auth_flow.png|Authentication sequence diagram]]

[Sequence diagram](https://bramp.github.io/js-sequence-diagrams/) code:
```
Title: record_session() with authentication

participant user
participant browser
participant slt
participant app

slt->app: servedBy() GET app/
app->slt: HTTP response

Note over slt: Infer server type

slt->app: isProtected() GET app/
app->slt: HTTP response

Note over slt: Infer whether protected

slt-->user: Prompt for username
user-->slt: Provide username
slt-->user: Prompt for password
user-->slt: Provide password

slt->app: postLogin() POST
app->slt: HTTP response

Note over slt: Store cookies from response

slt-->browser: Open localhost:8600
browser->slt: GET localhost:8600/

Note over slt: Convert httpuv request to cURL handle
Note over slt: Overwrite cookie header with stored cookies

slt->app: Get app/
app->slt: HTTP response

Note over slt: Store new cookies from response
Note over slt: Convert cURL response to Rook response

slt->browser: HTTP response
```



[Sequence diagram](http://weidagang.github.io/text-diagram/) code:
```
object user browser slt app

slt->app: servedBy() GET app/
app->slt: HTTP response

note left of slt: Infer server type

slt->app: isProtected() GET app/
app->slt: HTTP response

note left of slt: Infer whether protected

slt->user: Prompt for username
user->slt: Provide username
slt->user: Prompt for password
user->slt: Provide password

slt->app: postLogin() POST
app->slt: HTTP response

note left of slt: Store cookies from response

slt->browser: Open localhost:8600
browser->slt: GET localhost:8600/

note left of slt: Convert httpuv request to cURL handle
note left of slt: Overwrite cookie header with stored cookies

slt->app: Get app/
app->slt: HTTP response

note left of slt: Store new cookies from response
note left of slt: Convert cURL response to Rook response

slt->browser: HTTP response
```

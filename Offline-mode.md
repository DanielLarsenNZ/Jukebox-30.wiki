I was having trouble with the Jukebox 30 app today so thought would "quickly whip up an Offline Mode page". 
Of course _"quickly whip up"_ is a developer's euphemism for half a day of learning and discovery, going down all sorts
of tangental cul-de-sacs, but finally I arrived at solution.

## Offline mode for an Angular + Node.js + Express app

*As an operator*, I would like to turn on an "Offline" maintenance mode where all requests are responded to with a human and
machine readable response, so that I can conduct maintenance on the site without stopping the service.

My reasons for this are UX and SEO related. A user would rather know that the site is offline for good reason than
get a "host not found" error. Googlebot would rather see a 503 than no response at all. [HTTP Status 503 is the status
code of choice](http://moz.com/blog/how-to-handle-downtime-during-site-maintenance) for website maintenance.

### Implementation

The Jukebox 30 app is essentially an API with a static index page. The rest is Angular. The first request returns 
`index.html` which bootstraps the Angular app. In Offline Mode, I don't want the Angular app to start, I just want
to display a new completely static `offline.html`.

I also want to intercept any `/api` calls and return HTTP Status 503 when offline.

#### Tasks

1. AppSetting called "OfflineMode". [When "true", Offline Mode is on](https://github.com/DanielLarsenNZ/Hacking-on-Azure/blob/9810928ba708cf40b8159b02ff9d9a5979434f19/Jukebox.Web/app.js#L33).
2. Remove the default static `index.html` and rename it to `_index.html` so that it is not served by default.
3. Now we need a route for "/". Add a [route handler](https://github.com/DanielLarsenNZ/Hacking-on-Azure/blob/9810928ba708cf40b8159b02ff9d9a5979434f19/Jukebox.Web/app.js#L51) 
that checks if isOffline and if so, returns the static `offline.html` instead of the static `_index.html`.
4. Add [Express middleware](https://blog.safaribooksonline.com/2014/03/10/express-js-middleware-demystified/) to intercept any API calls and return HTTP status 503.

### IIS HTTP Errors

One gotcha is that since we are using [iisnode](https://github.com/tjanczuk/iisnode), IIS has it's own
builtin handlers for HTTP Errors and will rewrite your response body if you return an HTTP 503 status. 
This is _really annoying_ but [easily fixed](http://serverfault.com/a/278262) with the `httpErrors` element of `system.webServer` in `web.config`:

```xml
<system.webServer>
    <!-- ... -->
    <httpErrors existingResponse="PassThrough" />
</system.webServer>
```

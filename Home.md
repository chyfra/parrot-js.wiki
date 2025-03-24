# ParrotJS Documentation

Before you get started, if you notice any inconsistency with this documentation, please let me know through issues.

## What is ParrotJS?

ParrotJS is a CLI Node.js application that helps you mock an API for developement needs. Usually, when working on a frontend application, the main pain point for developers is to ensure consistent and reliable communication between the frontend application and the backend. ParrotJS aims to help the developer worry less about the API and focus on getting things done in the frontend.

### The problematic

Usually, for every frontend application, there is a backend(s) that communicates with it through some sort of API, usually in HTTP(s). A simplification of the this scenario would be as follows:

```text
  [Frontend App] <==HTTP(s)==> [Backend]
```

During the developement phase, it's less common to take into consideration the dev workflow. The frontend & backend team will just agree to either:
- Query the backend through a temporary dev server
- Clone the backend project, build it and run it
- Run a docker image with the full backend
- Etc...

This may lead to some common and very often occuring issues like:
- The backend being unavailable thus slowing down the frontend team
- A bloated workspace with backend tools that the frontend might not need
- Difficulty to build/deploy/troubleshoot locally the backend
- Lots of precious resourses wasted (especially valuable CPU and RAM)
- Difficulty mocking APIs for the frontend 
- Etc...

### Solution

What if we had a proxy of some sort that would query the Backend when available and respond with the latest cached response if the Backend is down? This would solve at least a big chunk of the issues frontend developers face. Of course, ParrotJS seeks to solve more than this and the next section tries to explain how it works.

ParrotJS acts like a proxy or more technically a smarter middleman. You configure your frontend application to query ParrotJS rather than your API. Then, you configure ParrotJS to request your API. Parrot will then take any request your frontend makes and send it to the API. When Parrot gets the response, it returns it back to the frontend "Parrotting" the response as if it was the API. We would end up with a schema as follows:

```text
  [Frontend App] <== HTTPS/HTTP ==> [ParrotJS] <== HTTPS/HTTP ==> [Backend App]
```

Meanwhile, ParrotJS will save each request and response as JSON in its cache folder. The next time your frontend requests something that **matches** an entry in the cache, ParrotJS won't query the backend and will just send the cached version.

### Pros and cons of ParrotJS

Like any piece of software and solution, there are always pros and cons. Let's start by understanding the cons:
- You still have to run a local server that might eat up some of your valuable hardware resources.
- You need to still query your API or prepare a mocked JSON cache file to get started.
- ParrotJS reads/writes a JSON file for each request which might impact performance.
- ParrotJS replays the responses, if you work with very unique responses for each API request, your app might not work as expected.

Now the pros:
- Easy API mocking: Just edit the `cache/requests.json` to mock whatever endpoint and API response you want.
- No time to mock? Just navigate your app and let ParrotJS query and save all your Backend's responses.
- No need to alter the code in your Frontend app: No special lib or dependency in your frontend app, everything happens outside its perimeter.
- Lightweight NodeJS CLI: It's a simple NodeJS CLI app that aims to make it as painless and transparent as possible.
- Easy CORS support by default: No need to fiddle with a CORS proxy, ParrotJS starts in HTTPS and HTTP with CORS allowed for easy dev.
- Easy SSL: ParrotJS generates SSL certificates using the excellent [selfsigned](https://node/TODO ADD LINK), nothing to do from your side!
- Change your cache on the fly: If you alter any cached JSON, ParrotJS will serve it instantly as saved, no need to restart.
- Easy versionning for your cache: Since everything happens in files, you can set a git repo and commit the cache evolution at will.

## Get started with ParrotJS

To get started with ParrotJS, head to an empty folder and run the following command:

```bash
npx @chyfra/parrot-js --install
```

Follow the prompts to configure your server:
- Target host: Your backend API for example: `https://api.dicebear.com`
  - **⚠ don't add a / at the end of your URI otherwise youl'll end up with eg.: https://api.dicebear.com//example when your frontend requests the /example resource.**
  - If your server is at a different port, you can set your target as eg.: `https://api.example.com:8888`
- HTTPS port: This will be the HTTPS port for your ParrotJS server, by default it's set to 9443. Your frontend app will therefore have to query `https://localhost:9443`
  - **Note:** Make sure the port is unused, otherwise ParrotJS won't start.
  - HTTPS is supported in ParrotJS using an auto-generated SSL certificate to get you started fast. The drawback is that it's a self-signed certificate so your browser will complain about it.
  - If you really want to add your own SSL certificate, copy the `server.crt` and `server.key` files under `cache/ssl/` folder.
- HTTP port: This will be the HTTP port for your ParrotJS server, by default it will be at 1120.
  - **Note:** HTTP is for convinence if for example your frontend app is working on HTTP, you won't be able to request the HTTPS API.
- Cache Path: by default, ParrotJS wil create a folder named `cache` under the install folder you've chosen.
- Log level: logs will be under the install folder in a `log` folder. Each log file is timestaped to the session you've started. Logs are not cleaned automatically so you better keep an eye on that folder if your app makes too many requests. You can choose your log level from the following:
  - ERROR: Will log only errors (eg. error fetching an endpoint).
  - WARN: Will log errors and warnings (eg. depreciation warnings).
  - INFO: Will log the server actions (eg. fetch requests and so on).
  - DEBUG: Will log even the debug actions (for dev purposes mostly).
  - VERBOSE: Will log Every. Single. Action.
  - SILLY: Mostly to comply with winston's log levels.
- Main requests filename: By default set to `requests.json` and should remain this way, you can still change it if needed.
- Cache file enoding: By default set to `utf8`, you can change it if needed.
- Reject self-signed certificates: If set to true, ParrotJS will refuse to request APIs with self-signed certificates, change this to true only if you know what you're doing.
  - **Note:** This does not imply you should trust any API you're querying, please make sure you're querying a safe API and are aware of the risks of querying an API with a self-signed certificate.

After you've followed all the configuration steps, ParrotJS will create a `.env` file in the folder and will write all the values you've set. You can change the `.env` file anytime you want and restart ParrotJS to reload it.

There's also an `.env.sample` file if needed with all the default values.

**Note 1:** I'm planning to add a configuration wizard similar to the install wizard if you need to change the configuration without editing the `.env` file.

**Note 2:** ParrotJS does not support multiple `.env` files for the moment, depending on the needs, I might add this.

## Starting the ParrotJS server

To start ParrotJS, just run the following command under the same install folder you've chosen:

```bash
npm start
```

If ParrotJS started correctley, you'll be greeted with the following window:

// TODO: Insert app start screenshot

All you have to do now is to configure your frontend app to request ParrotJS and check your `cache/requests.json` alongside the folder structure of your `cache` folder.

### Using the CLI app

The CLI app uses (blessed.js)[] to layout a functionnal CLI interface for your needs. Once started and if you focus the CLI window, you can use a few keyboard shortcuts to quickly toggle some functionnalities:

- `Ctrl + C`: Quits the CLI app after gracefully shutting down the server.
- Key `Q`: [Q]uits the CLI app after gracefully shutting down the server.
- Key `I`: Toggles the [I]ntercept functionnality. By default intercept is activated which means that ParrotJS will intercept the request and match it with the cache. If toggled off, the green header of the app will turn yellow and ParrotJS will act as a simple proxy. **It will not save in cache the requests/responses and will not serve the responses from the cache.** This is useful when you need for some reason query the live API without fiddling around with your configuration.
- Key `O`: Toggles the [O]verride cahce mode. By default turned off. If toggled on, the bottom blue footer will turn yellow. Parrot will query the live API and override the cache with the new API responses. Useful if you want to refresh your cache.
- Key `C`: [C]leans your `cache/requests.json` and your `cache` folder from orphan entries or files. If for example you've removed an entry from your `requests.json` or a `*_body.json` file, it will be cleaned up to keep things tidy.

ParrotJS will permanetly display a header showing you on what ports it listens as well at what API it's pointing to. The footer shows the shortcuts and both change colors to show you clearly what's its current status.

The central content part shows the request logs as well as when for example intercept mode is on or off.

**Note 1**: I'm planning to move to (Ink)[] but this will be mostly technical and maybe slightly visual.
**Note 2**: blessed.js and the CLI might not work as expected in your favorite terminal/OS. Please let me know with an issue so I can investigate it. I've tested ParrotJS on Ubuntu, OSX and Windows but I can't cover all possible use cases. Your feedback will be valuable.

## (Extra) Setting up ParrotJS functions `parrot.functions.js`

ParrotJS is ready after the install step. But you can still customize its behaviour for your needs.

### The `matchBy(request, cache)` function

Let's suppose that you want to change how ParrotJS matches a request your frontend app is making to the cache it's already established.

By default, ParrotJS will use the function `matchBy()` located in the file `./parrot.functions.js`. This function will take two arguments:
- `request: Express.Request`: This object is the representation of your frontend app's request.
- `cache: Array<CachedRequest>`: The array of cached requests, parsed from `cache/requests.json`.

Obviously, if the array of cahce is empty, there's no need to match the request. If the requests file is already populated with some entries, parrot will go through the requests and compare the following:
1. The **request** method and **cache** method are equal (eg 'GET' === 'GET').
2. The **request** URI equals the **cache** URI (eg `/api/v1/user/ID_001), this step is a little more implicated than a simple equality comparaison. Below its source code:

```js
// Split the **request** and **cache** URI using `/`
const cachedRequestUrlElements = cachedRequestItem.url.split('/');
// Eg.: `/api/v1/user/ID_001`.split('/') = ['api', 'v1', 'user', 'ID_001']
const requestUrlElements = request.url.split('/');
// Compare if both arrays are the same lenght, otherwise skip
if (cachedRequestUrlElements.length === requestUrlElements.length) {
  // Compare both the **request** and the **cache** URIs for equality or of the cache entry has a '*' as a wildcard
  const r = cachedRequestUrlElements.reduce((acc, el, idx) => {
    return (el === requestUrlElements[idx] || el === '*') && acc;
  }, true);
  // This will return true if for Eg.:
  // Request: `/api/v1/user/ID_002` and Cache: `/api/v1/user/*`
  return r;
}
```
3. If there's a match, the function should always return an entry from the cache array (eg `cache[12]`) so that ParrotJS can handle the return.
4. If there's no match, return `false` or `null` or `undefined` and ParrotJS will just request the remote API as normal.

### The `onBeforeRequest(request)` function

You might also need to change something in your API request before sending it off to the remote API. For example if you need an auth token and don't want to bother adding it in your frontend app.

The function `onBeforeRequest(request)` provides you with the request object as an `Express.request` object instance. You can for example change the headers, modify the body and so on.

## Some technical infos

- Webpack for bundling
- ssl on the fly
- cache parsing
- logging
- corporate proxy issues
- browser proxy
- installer
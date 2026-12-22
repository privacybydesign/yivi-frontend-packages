# Yivi frontend packages

Welcome to this repository! Yivi frontend packages is a collection of related
packages, that together form a TypeScript/JavaScript "client" to the IRMA server. The
primary purpose of these packages is to have a very flexible Yivi client in the
web browser, but you can also use them to build a NodeJS client.

All packages are written in TypeScript and provide full type definitions. They support
both ES Modules (ESM) and CommonJS, making them compatible with modern bundlers
like Vite, Rollup, and esbuild, as well as traditional setups.

The browser version, by default, will look like this:

![Yivi flow in the browser](docs/images/example.png)

The client is designed in such a way that you can combine the plugins you need
and configure them in many useful ways. So the above design can easily be
removed (for your NodeJS application) or swapped out for a popup version.

## Supported Yivi flows

This library is designed to be flexible in usage. In this section we describe
how some imaginable Yivi flows and how these flows map onto this library. We
also mention points of attention for developers when implementing such a flow.

As a general best practice, we don't want to allow the web browser to freely
initialize the Yivi flow. Also, in many cases we don't want the result of the
disclosure or signing request to be revealed to the browser. The code that is
running in the web browser could be compromized by the user or third party
injected code.

### Talking to IRMA server through a proxy

The most highly recommended flow that combats these issues
is one where the Javascript client talks to the IRMA server through your own
application back-end, that functions as a proxy.

![Starting a session through a proxy](docs/images/flows/flows.001.png)
_Starting a session through a proxy_

In this flow the Yivi Javascript client requests the back-end for a new session
to be started, and it is the back-end that actually starts the session. In this
flow the web browser can't manipulate the session that gets started or see the
contents of the resulting disclosure:

![Getting the session result through a proxy](docs/images/flows/flows.005.png)
_Getting the session result through a proxy_

<details>
  <summary>How to implement this flow</summary>

  #### Client side

  You can use either the wrapper package [`yivi-frontend`](yivi-frontend) or
  combine your own packages if you have a build system like webpack.

  ##### `yivi-frontend`

  ```html
<script type="text/javascript" src="[link to yivi-frontend, see its readme]"></script>

<script type="text/javascript">
  const yiviWeb = yivi.newWeb({
    debugging: false,            // Enable to get helpful output in the browser console
    element:   '#yivi-web-form', // Which DOM element to render to

    // Back-end options
    session: {
      // Point this to your controller:
      url: 'https://my-server.domain/irma-endpoint',

      start: {
        url: o => `${o.url}/start`,
        method: 'GET'
      },
      result: {
        url: (o, {sessionPtr, sessionToken}) => `${o.url}/result`,
        method: 'GET'
      }
    }
  });

  yiviWeb.start()
  .then(result => console.log("Successful disclosure! 🎉", result))
  .catch(error => console.error("Couldn't do what you asked 😢", error));
</script>
  ```

  ##### Combining your own packages

  ```bash
$ npm install @privacybydesign/yivi-css @privacybydesign/yivi-core @privacybydesign/yivi-web @privacybydesign/yivi-client
  ```

  ```javascript
import '@privacybydesign/yivi-css';
import YiviCore from '@privacybydesign/yivi-core';
import Web from '@privacybydesign/yivi-web';
import Client from '@privacybydesign/yivi-client';

const yivi = new YiviCore({
  debugging: false,            // Enable to get helpful output in the browser console
  element:   '#yivi-web-form', // Which DOM element to render to

  // Back-end options
  session: {
    // Point this to your controller:
    url: 'https://my-server.domain/yivi-endpoint',

    start: {
      url: o => `${o.url}/start`,
      method: 'GET'
    },
    result: {
      url: (o, {sessionPtr, sessionToken}) => `${o.url}/result`,
      method: 'GET'
    }
  }
});

yivi.use(Web);
yivi.use(Client);

yivi.start()
.then(result => console.log("Successful disclosure!", result))
.catch(error => console.error("Couldn't do what you asked", error));
  ```

  #### Server side

  Then, on the server side, you have to implement the `start` and `result`
  actions on your `irma-endpoint` controller.

  `start` should make a call to the IRMA server and start the Yivi session
  there. Then, strip the result token from the response JSON and send the rest
  back in the response to the client.

  `results` can fetch the result from the IRMA server using the result token
  that we stripped off the response earlier. Whatever you return to the client
  will be what the Promise on the last few lines resolves to.

  As you saw in the snippets above, you can change the request types and URLs of
  both actions. But you can also change the request body, headers and how to get
  the QR code from the server's response. See the
  [`yivi-client`](plugins/yivi-client) documentation for details.
</details>

### Talking to IRMA server directly, with signed request

Another supported flow is one where the Javascript client talks to the IRMA
server directly, and is itself responsible for starting the session there.

![Starting a session directly, with signed request](docs/images/flows/flows.002.png)
_Starting a session directly, with signed request_

The payload that gets sent to the IRMA server to start the session is signed by
your application back-end, so the web browser can't alter the request and the
IRMA server can verify its authenticity.

However, the web browser will be able to see the resulting disclosure or signed
contract, because the web browser will be the one receiving the result token
from the IRMA server. This may be an issue for some scenario's.
In these scenarios you can get [signed JWTs as result](https://irma.app/docs/irma-server/#signed-jwt-session-results)
from the IRMA server. This flow with receiving JWTs as result is not
elaborated in this example.

![Getting the session result directly](docs/images/flows/flows.004.png)
_Getting the session result directly_

<details>
  <summary>How to implement this flow</summary>

  #### Client side

  You can use either the wrapper package [`yivi-frontend`](yivi-frontend) or
  combine your own packages if you have a build system like webpack.

  ##### `yivi-frontend`

  ```html
<script type="text/javascript" src="[link to yivi-frontend, see its readme]"></script>

<script type="text/javascript">
  const yiviRequest = 'signed request here';

  const yiviWeb = yivi.newWeb({
    debugging: false,            // Enable to get helpful output in the browser console
    element:   '#yivi-web-form', // Which DOM element to render to

    // Back-end options
    session: {
      // Point this to your IRMA server:
      url: 'https://irma-server.my-server.domain/',

      start: {
        method: 'POST',
        body: yiviRequest,
        headers: { 'Content-Type': 'text/plain' },
      }
    }
  });

  yiviWeb.start()
  .then(result => console.log("Successful disclosure! 🎉", result))
  .catch(error => console.error("Couldn't do what you asked 😢", error));
</script>
  ```

  ##### Combining your own packages

  ```bash
$ npm install @privacybydesign/yivi-css @privacybydesign/yivi-core @privacybydesign/yivi-web @privacybydesign/yivi-client
  ```

  ```javascript
import '@privacybydesign/yivi-css';
import YiviCore from '@privacybydesign/yivi-core';
import Web from '@privacybydesign/yivi-web';
import Client from '@privacybydesign/yivi-client';

const yiviRequest = document.getElementById('yivi-request').value;

const yivi = new YiviCore({
  debugging: false,            // Enable to get helpful output in the browser console
  element:   '#yivi-web-form', // Which DOM element to render to

  // Back-end options
  session: {
    // Point this to your IRMA server:
    url: 'https://irma-server.my-server.domain/',

    start: {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: yiviRequest
    }
  }
});

yivi.use(Web);
yivi.use(Client);

yivi.start()
.then(result => console.log("Successful disclosure!", result))
.catch(error => console.error("Couldn't do what you asked", error));
  ```

  #### Server side

  On the server side you have to render the signed request in your view, or
  provide some other method of getting the signed request to the client. This is
  left as an exercise for the reader, because there are too many ways in which
  to do it.

  The Promise in the last few lines of the code above will now resolve to the
  result of the disclosure or signing flow. Please note that it is now also up
  to you to transfer this information to your back-end **and also to check that
  the result has been properly signed by your IRMA server** and the browser has
  not altered the results in any way.
</details>

### Talking to IRMA server directly, with plain request

This flow is "tolerated" but not recommended in the browser. It's useful for
making quick demos and for local development, but is probably not a good idea
for production. Unless you're writing a NodeJS client, maybe.

The Javascript client talks directly to the IRMA server and starts an arbitrary
session there. The back-end does not need to be involved at all.

<details>
  <summary>How to implement this flow</summary>

  You can use either the wrapper package [`yivi-frontend`](yivi-frontend) or
  combine your own packages if you have a build system like webpack.

  ##### `yivi-frontend`

  ```html
<script type="text/javascript" src="[link to yivi-frontend, see its readme]"></script>

<script type="text/javascript">
  const yiviWeb = yivi.newWeb({
    debugging: false,            // Enable to get helpful output in the browser console
    element:   '#yivi-web-form', // Which DOM element to render to

    // Back-end options
    session: {
      // Point this to your IRMA server:
      url: 'https://irma-server.my-server.domain/',

      start: {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          '@context': 'https://irma.app/ld/request/disclosure/v2',
          'disclose': [
            [
              [ 'pbdf.pbdf.email.email' ],
              [ 'pbdf.sidn-pbdf.email.email' ],
            ]
          ]
        })
      }
    }
  });

  yiviWeb.start()
  .then(result => console.log("Successful disclosure! 🎉", result))
  .catch(error => console.error("Couldn't do what you asked 😢", error));
</script>
  ```

  ##### Combining your own packages

  ```bash
$ npm install @privacybydesign/yivi-css @privacybydesign/yivi-core @privacybydesign/yivi-web @privacybydesign/yivi-client
  ```

  ```javascript
import '@privacybydesign/yivi-css';
import YiviCore from '@privacybydesign/yivi-core';
import Web from '@privacybydesign/yivi-web';
import Client from '@privacybydesign/yivi-client';

const yivi = new YiviCore({
  debugging: false,            // Enable to get helpful output in the browser console
  element:   '#yivi-web-form', // Which DOM element to render to

  // Back-end options
  session: {
    // Point this to your IRMA server:
    url: 'https://irma-server.my-server.domain/',

    start: {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        '@context': 'https://irma.app/ld/request/disclosure/v2',
        'disclose': [
          [
            [ 'pbdf.pbdf.email.email' ],
            [ 'pbdf.sidn-pbdf.email.email' ],
          ]
        ]
      })
    }
  }
});

yivi.use(Web);
yivi.use(Client);

yivi.start()
.then(result => console.log("Successful disclosure!", result))
.catch(error => console.error("Couldn't do what you asked", error));
  ```
</details>

### Skipping the server altogether for development

For development or testing purposes it is often easier to just skip having an
IRMA server at all. You can use the [`yivi-dummy`](plugins/yivi-dummy) package
to this end.

<details>
  <summary>How to implement this flow</summary>

  ```bash
$ npm install @privacybydesign/yivi-css @privacybydesign/yivi-core @privacybydesign/yivi-web @privacybydesign/yivi-dummy
  ```

  ```javascript
import '@privacybydesign/yivi-css';
import YiviCore from '@privacybydesign/yivi-core';
import Web from '@privacybydesign/yivi-web';
import Dummy from '@privacybydesign/yivi-dummy';

const yivi = new YiviCore({
  debugging: false,            // Enable to get helpful output in the browser console
  element:   '#yivi-web-form', // Which DOM element to render to
  dummy:     'happy path'      // Specify which flow to emulate
});

yivi.use(Web);
yivi.use(Dummy);

yivi.start()
.then(result => console.log("Successful disclosure!", result))
.catch(error => console.error("Couldn't do what you asked", error));
  ```

  See [`yivi-dummy`](plugins/yivi-dummy) for more options.
</details>

## Additional documentation

Want to know more about any of the packages? Each package has its own README
file with features, options and purpose of the package:

* [`yivi-core`](yivi-core)
* [`yivi-css`](yivi-css)
* [`yivi-frontend`](yivi-frontend)
* User interaction plugins
  * [`yivi-console`](plugins/yivi-console)
  * [`yivi-popup`](plugins/yivi-popup)
  * [`yivi-web`](plugins/yivi-web)
* State and session management plugins
  * [`yivi-dummy`](plugins/yivi-dummy)
  * [`yivi-client`](plugins/yivi-client)

## Examples

Also, we have several examples available that show how you can use specific
combinations of plugins to achieve different effects:

* Web browser
  * [`yivi-console`](examples/browser/yivi-console)
  * [`yivi-frontend`](examples/browser/yivi-frontend)
  * [`yivi-popup`](examples/browser/yivi-popup)
  * [`yivi-web`](examples/browser/yivi-web)
  * For an `yivi-client` browser example, you can check the [`yivi-frontend` example](examples/browser/yivi-frontend)
* Nodejs
  * [`yivi-console`](examples/node/yivi-console)
  * [`yivi-client`](examples/node/yivi-client)

## Development
When developing a certain package, you can test the package using one of the examples.

This repository uses npm workspaces to manage the monorepo. All packages are automatically
linked together when you run `npm install` from the root directory.

These scripts require `npm` (Node.js) version 7 or above to be installed.

```bash
npm install      # Install dependencies for all packages (workspaces handle linking)
npm run build    # Build all packages (TypeScript compilation)
npm run typecheck # Run TypeScript type checking
npm run lint     # Run ESLint and Stylelint
npm run fmt      # Apply the Prettier fixes ESLint reports
npm test         # Run the test suite
```

Part of the test suite reads the built bundles in `yivi-frontend/dist`, so run
`npm run build` before `npm test`. CI runs them in that order too.

For development with watch mode:
```bash
npm run dev      # Watch mode for all packages
```

### Linter
To make a valid PR, your code changes should pass the linter and code formatter. We use 
ESLint for JavaScript and Stylelint for SCSS. You can run these in the following way:

```bash
npm install
npm run lint
```

### Verifying a dependency change

`npm run build` produces the artifacts that get published, and a change to a dev
dependency should not alter them. Byte-compare against `master` before opening
the PR:

```bash
git clone -q --branch master "file://$PWD" /tmp/pristine
(cd /tmp/pristine && git rev-parse --abbrev-ref HEAD)   # expect master
(cd /tmp/pristine && npm ci && npm run build)
npm ci && npm run build
sha256sum {.,/tmp/pristine}/yivi-frontend/dist/{yivi.js,index.mjs,index.cjs}
```

Keep `--branch master`. Cloning a local path without it checks out whatever the
source repo has checked out, so from a feature branch the compare runs the branch
against itself and reports identical whatever the change did. Confirm the
baseline still contains the thing you removed, too — a comparison that cannot
fail is not evidence.

## Releasing

Releases are fully automated by [multi-semantic-release][msr] on top of
[semantic-release][sr], using [Conventional Commits][cc] to decide which
packages get a new version and what kind of bump (patch/minor/major) they get.
There is no manual `npm publish` step. npm authenticates from CI via
[Trusted Publishing][tp] (OIDC).

To cut a release, open a PR with a Conventional Commit title (`fix:`, `feat:`,
`feat!:`, …) and merge it into `master` (stable) or `beta` (prerelease). CI
runs lint + build + test, then publishes every affected package, including
cascading patch releases to downstream packages that depend on the
just-released one. Non-release commit types (`docs:`, `chore:`, `ci:`,
`refactor:`, `style:`, `test:`, `build:`) do not trigger a release.

See [`release.md`](release.md) for the full mechanism: commit conventions,
the dependency cascade, beta releases, dry-runs, and troubleshooting.

[msr]: https://github.com/anolilab/semantic-release/tree/main/packages/multi-semantic-release
[sr]: https://semantic-release.gitbook.io/semantic-release/
[cc]: https://www.conventionalcommits.org/
[tp]: https://docs.npmjs.com/trusted-publishers/

## Documentation
More documentation on how to use this package can be found in the
[Yivi documentation](https://irma.app/docs/irma-frontend/).

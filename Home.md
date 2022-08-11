Welcome to the Econ Simulations wiki! 

Here, you will find a list of technologies used with a brief discussion on each, so that you can pick up the development process faster!

## Framework - [Next.js](https://nextjs.org/)
- Next.js is a superset of React, giving you server-side-rendering, convenient routing, and much more. 
- The project was originally written in pure React, and transitioned to Next.js in 2022 summer. As for now, we are not utilizing the full potential of Next.js, as we don't see an immediate need for an integrated backend in Next.js, or hosting on a server like Heroku to utilize SSR.

## Language – [TypeScript](https://www.typescriptlang.org/) (with legacy JavaScript)
- TypeScript is typed JavaScript. Given the nature of this project that a different student developer takes the project each year, a typed language would reduce lots of headaches figuring out what data type is being passed around.
- The project initially started with JavaScript. It was intended to be transferred to TypeScript in summer 2022. Due to the time limit, only newly written code and shared components across the site are in TypeScript, and many modules are left with JavaScript in their form when written.
The `"allowJs"` line in `tsconfig.json` needs to be `true` to include these legacy JavaScript files.

## Deployment & domain - Github Pages & Google Domains
### Deployment
- We are deploying the site on GitHub Pages through GitHub Actions. `/.github/workflows/gh-pages.deploy.yml` dictates the workflow.
- Intended workflow: 
  - develop on a feature branch
  - Create PR and merge the feature branch into `main`.
  - create a PR to merge `main` into `deployment`. The creation of such PR triggers the build and deployment workflow on Github Actions.
  - Upon the success of the Actions workflow, the check passes, and we can merge the PR into `deployment`.
### Domain
- In summer 2022, we started renting the domain `www.econsims.org` through Google Domains. The official documentation about achieving a custom domain in Github Pages hosting can be found [here](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).
- In Google Domains' DNS settings, we have two records: an apex A record for `econsims.org`, and a CNAME record for `www.econsims.org`. These DNS records redirect traffic of `econsims.org` to `www.econsims.org`, then all traffic of `www.econsims.org` to the Github Pages hosting.
- The setting on Github Pages is fairly simple – just provide Github Pages settings with the domain name (with the `www`).

## Local development
To develop the project, one should clone the repo, install dependency packages, and code.
- `npm install --legacy-peer-deps` installs all packages. Unfortunately, the `--legacy-peer-deps` option is always needed as long as we keep using `@nivo/scatterplot`, which currently doesn't fully support React 18 (the version we are using). However, the [issue](https://github.com/plouc/nivo/issues/1964) is discussed in the nivo repo, and the fixing [pull request](https://github.com/plouc/nivo/pull/2056) is merged and close to being published. We should monitor this and update to the latest version of `@nivo/core` when it's released, so that we can get rid of the `--legacy-peer-deps` as soon as possible.
- `npm run dev` starts the local dev server at `http://localhost:3000/`
- `npm run test` runs the test. Note that we cannot use `jest --watch` but only `jest`, since the watch mode would block the Github Actions workflow by waiting for input. Several tests are skipped temporarily, because the service worker mechanism doesn't work well with the way tests are currently set up. When a solution is found to set up tests correctly on modules with service workers, we should 'unskip' these tests.

## Technicalities
### Service Workers
- Background: As mentioned in this [issue](https://github.com/ProfessorAmanda/econsimulations/issues/298), several modules that involve large computations happening in the browser suffer from performance issues due to the computation blocking the single thread that also handles UI responses.
- Solution: The [Service Worker](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API) mechanism is used to imitate a multi-threading behavior. For the modules that are affected by the problem, we have a separate file of a service worker, which is set up and invoked by the [Messaging](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerGlobalScope/message_event) mechanism. The service worker does the computation and reports the progress through messages, and frees the main thread to keep dealing with UI events, keeping the page responsive.
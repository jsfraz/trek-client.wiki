# Client installation

Tutorial showing how to install Trek server.

## Requirements

- GitHub account
- [Vercel](https://vercel.com) account
- DNS domain (optional)

## Create Vercel account and connect it with GitHub

It's pretty simple, more info [here](https://vercel.com/docs/deployments/git/vercel-for-github).

## Fork this project on GitHub

Again, very simple. More info [here](https://vercel.com/docs/getting-started-with-vercel/import).

## Modify production URL

In `src/environments/environment.prod.ts` modify `baseApiUrl` to [URL of your server](https://github.com/jsfraz/trek-server/wiki):

```ts
export const environment = {
  production: true,
  baseApiUrl: 'https://your-trek.example.com',
};
```

## Import your forked repository to Vercel

Again, very simple. More [info](https://vercel.com/docs/getting-started-with-vercel/import).

## Add custom domain to the Vercel project (optional)

Not as simple. More [info](https://vercel.com/docs/projects/domains/add-a-domain).

## Success

You have deployed Trek client! You can access it on URL show in your Vercel project.
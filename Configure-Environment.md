Since we're using [`nx`](https://nx.dev/react) to manage our repo, we have an `environments` folder under each app, like [lucas](https://github.com/Stupidism/hype/blob/master/apps/lucas/environments).


### Development


### Production

We use the [fileReplacement](https://nx.dev/web/api/node/builders/build#filereplacements) feature of `nx` to replace the env file with another in production env. E.g. you can find the configuration for lucas in [workspace.json](https://github.com/Stupidism/hype/blob/master/workspace.json#L18-L22)
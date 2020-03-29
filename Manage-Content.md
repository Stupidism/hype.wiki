We use [contentful](https://www.contentful.com/) to manage as our CMS.

### Developers

1. Get the invitation and register


2. Find the `delivery_access_token` or `preview_access_token` in contentful
![image](https://user-images.githubusercontent.com/5801015/77838879-85b78f80-71aa-11ea-84f2-37d7fa511cd8.png)

![image](https://user-images.githubusercontent.com/5801015/77838895-b4ce0100-71aa-11ea-83c0-ace3572b1c1a.png)


3. Configure it in your local `.zshrc` or `environment.local.ts`:

```bash
# .zshrc

# HYPE env variables start
export NX_CONTENTFUL_PROD_DELIVERY_ACCESS_TOKEN=<delivery_access_token>
export NX_CONTENTFUL_PROD_PREVIEW_ACCESS_TOKEN=<preview_access_token>
# HYPE env variables end
export NX
```

or 
```
// **/environment.local.ts

  contentful: {
    host: 'cdn.contentful.com',
    accessToken: '<delivery_access_token>',
  },
// or
  contentful: {
    host: 'preview.contentful.com',
    accessToken: '<preview_access_token>',
  },
```


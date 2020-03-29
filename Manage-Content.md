We use [contentful](https://www.contentful.com/) to manage as our CMS.

### Operators

1. Get the invitation and register  

Ask your manager/colleague for invitation and you will get this:

![image](https://user-images.githubusercontent.com/5801015/77839118-a1bc3080-71ac-11ea-97db-239bb53c8ba3.png)


2. Find the `content_model` you want to manage in the `Content Type` tab
![image](https://user-images.githubusercontent.com/5801015/77838929-0d9d9980-71ab-11ea-8f18-25959a36d172.png)

3. Go to the `Content` tab and do what you want

![image](https://user-images.githubusercontent.com/5801015/77838945-32920c80-71ab-11ea-8b8b-c9ddb29b33cf.png)


### Developers

#### To manage

Same as [operators](#operators) above.

#### To develop

1. Get the invitation and register
![image](https://user-images.githubusercontent.com/5801015/77839118-a1bc3080-71ac-11ea-97db-239bb53c8ba3.png)



2. Find the `delivery_access_token` or `preview_access_token` in contentful
![image](https://user-images.githubusercontent.com/5801015/77838879-85b78f80-71aa-11ea-84f2-37d7fa511cd8.png)

![image](https://user-images.githubusercontent.com/5801015/77838895-b4ce0100-71aa-11ea-83c0-ace3572b1c1a.png)


3. Configure it in your local `.zshrc` or `environment.local.ts`:

> If you don't know what's `environment.local.ts`, click [here](./Configure-Environment)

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


Welcome to the hype wiki!

# Developers

- [get started](#getstarted)
- [configure environment](./Configure-Environment)
- [manage content](./Manage-Content#developers)

# Operators
- [manage content](./Manage-Content#operators)

## Get Started

```
git clone git@github.com:Stupidism/hype.git
cd hype && yarn
```

### Lucas
```
cp apps/lucas/environments/environment.ts apps/lucas/environments/environment.local.ts
apps/lucas/environments/environment.local.ts
# replace process.env.XXX with real values
npm start lucas
```
If you don't know where to find these `real values` 
- for `contentful`, check [`Manage Content`](./Manage-Content#developers) out

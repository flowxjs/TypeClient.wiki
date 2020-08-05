# Template

[TypeClientReactTemplate](https://github.com/flowxjs/TypeClientReactTemplate)

# @typeclient/core

## IOC

[inversify](https://www.npmjs.com/package/inversify)

## Controller

- `@Controller(prefix?: string)` - class
- `@Route(url?: string)` - method
- `@useMiddleware(...middlewares)` - class or method
- `@useException(...exceptions)` - class or method
- `@State(data: any)` - method
- `@Redirect(url?: string)` - method

## setController

将controller加入到app中

```ts
app.setController(CustomController);
```

## context

- `ctx.query`
- `ctx.params`
- `ctx.redirect`
- `ctx.replace`
- `ctx.reload`
- `ctx.self`
- `ctx.useReject`
- `ctx.useEffect`

## Lifecycle

- `onError`
- `onNotFound`
- `onHashAnchor`

# @typeclient/react

## hooks

- `useReactiveState`
- `useContextState`
- `useApplicationContext`

## annotations

- `@Component`
- `@Template`

# @typeclient/axios

自动绑定请求的cancelable

# @typeclient/responsive

持久化存储

# Nodejs like

[TypeService](https://github.com/flowxjs/TypeService)
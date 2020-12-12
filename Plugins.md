# StartupJS Plugins

A startupjs library might use StartupJS plugin API to simplify its integration into StartupJS projects.

In the library's root folder, create a `startupjs.config.cjs` file which should export an object:

```js
module.exports = {
  type: 'plugin',
  bundler: {
    forceCompile: {
      web: true,
      server: true
    }
  }
}
```

The available options are described below:

## `type` **\*REQUIRED**

`string`

Type of library. Must be `plugin`

```js
type: 'plugin'
```

## `bundler`

Adjust the bundling and compiling process of startupjs project.

### `bundler.forceCompile`

`object`

Specify whether the library should be force compiled on server and/or web:

```js
bundler: {
  forceCompile: {
    web: true,
    server: true
  }
}
```

You can also pass an array of strings with the library names instead of `true`, in this case all of the listed libraries are gonna be force compiled. Note that in this case you also need to specify the library's self name too:

```js
bundler: {
  forceCompile: {
    web: ['my-startupjs-library', 'react-native-collapsible'],
    server: true // this will compile only the library itself (`my-startupjs-library`) on server
  }
}
```

## `dependencies`

`string[]`

If your startupjs plugin depends on other startupjs plugins which have to also be initialized (have theirs `startupjs.config.cjs`), you must define them in the `dependencies` array:

```js
dependencies: ['dep1-startupjs-plugin', 'dep2-startupjs-plugin']
```
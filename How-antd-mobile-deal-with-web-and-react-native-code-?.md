https://github.com/ant-design/ant-design-mobile/issues/1367

## Code structure and Name convention
antd-mobile components both have below folder structure：

```
├── PropsType.tsx      react PropType definition
├── __tests__          snapshot test and unit test
├── demo               demo code, will generate official site
├── index.tsx          React native component source code
├── index.web.tsx      web component source code
└── style              stylesheet
    ├──index.less      common style
    ├──index.tsx       react native stylesheet entry
    └──index.web.tsx   web stylesheet entry
```

As you can see, all web component code ends with `.web.tsx`, all react-native code ends with `.tsx`, very few cross platform components just ends with `.tsx`.

> Notice: the `tsx` file will be compiled to `.js` by typescript.

## Web / React-native usage how and why ?

> the completely usage doc can be found at https://mobile.ant.design/docs/react/introduce#Usage

- If you use antd-mobile for web, then you should configure your `webpack.resolve.extension` as below, this will cause webpack priority read `.web.js` file, which is what you want for web.

```js
resolve: {
  modulesDirectories: ['node_modules', path.join(__dirname, '../node_modules')],
  extensions: ['', '.web.js', '.js', '.json'],
},
```

- If you use antd-mobile for react-native, then you do not need any special resolve configration, the `.js` file is default extension name both in browser and nodejs world.

## what about `babel-plugin-import` ?

see https://github.com/ant-design/babel-plugin-import#example, it's just for on demand require， which is great for reduce your bundle size.
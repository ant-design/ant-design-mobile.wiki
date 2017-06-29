## Background Info

- antd-mobile Responsive appointment
  * antd-mobile souce code use less,  which use `px`，when publish to npm, we compile less to `css`, which will transform `px` to `rem` according `1rem=100px`.
  * antd-mobile use `flex`，so we generally will not set component's width, and we will not do  `media query` things.
  * antd-mobile component's height will not auto zoom，which means no matter whats your screen size is, the comonent's height is still the same. For example,  `Button`  height will always be `0.84rem`。

- what about css retina hairline?
  * On retina screen，`1px` which physical pixel will more than `1px`.
  * antd-mobile use viewport scale to solve this problem.

- viewport scale and html font-size setting
  * antd-mobile css use `rem`, so we need to set html font-size with javascript in different size of screen.
  * in order to solve 1px hairline problem in retina screen, we need to set html viewport  scale with javascript in different size of screen. （**You no longer need to set html meta by default**)
  
## New Project setting

### 1. import antm-viewport.js in your html file begining

* Please import this script before any other css, incase some android device will have compatibility problem.
* [antm-viewport.js](https://gw.alipayobjects.com/os/rmsportal/dVgyohpfmDMFFeDasFns.js)
* [antm-viewport.min.js](https://gw.alipayobjects.com/os/rmsportal/uDTmsEBmTUVrpmCBozbm.js)

```html
<!DOCTYPE html>
<head>
 <meta charset="utf-8" />
 <title>title</title>
 <script src="path/to/antm-viewport.min.js"></script>
</head>
<body></body>
</html>
```

### 2. Users style should use `px`, and use `postcss-pxtorem-plugin`  transform to `rem` when deploy.

* If you use webpack, then add below config in  `webpack.config.js`:

```js
  // npm install postcss-pxtorem@^3.3.1 --save-dev
  const pxtorem = require('postcss-pxtorem');
  webpackConfig.postcss.push(pxtorem({
    rootValue: 100,
    propWhiteList: [],
  }));
```

* Congratulation, all tasks have done!

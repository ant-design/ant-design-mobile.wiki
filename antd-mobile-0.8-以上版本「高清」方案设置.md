* 用脚本设置 html 的 viewport （不要再用 html 标签自己设置）：在 html > head 里
```html
<!DOCTYPE html>
<head>
 <meta charset="utf-8" />
 <title>title</title>
 <script>/** 高清方案脚本 */</script>
</head>
<body></body>
</html>
```
引入一下高清方案脚本：

```js
 // flex模式
<script>!function(e){function t(a){if(i[a])return i[a].exports;var n=i[a]={exports:{},id:a,loaded:!1};return e[a].call(n.exports,n,n.exports,t),n.loaded=!0,n.exports}var i={};return t.m=e,t.c=i,t.p="",t(0)}([function(e,t){"use strict";Object.defineProperty(t,"__esModule",{value:!0});var i=window;t["default"]=i.flex=function(e,t){var a=e||100,n=t||1,r=i.document,o=navigator.userAgent,d=o.match(/Android[\S\s]+AppleWebkit\/(\d{3})/i),l=o.match(/U3\/((\d+|\.){5,})/i),c=l&&parseInt(l[1].split(".").join(""),10)>=80,p=navigator.appVersion.match(/(iphone|ipad|ipod)/gi),s=i.devicePixelRatio||1;p||d&&d[1]>534||c||(s=1);var u=1/s,m=r.querySelector('meta[name="viewport"]');m||(m=r.createElement("meta"),m.setAttribute("name","viewport"),r.head.appendChild(m)),m.setAttribute("content","width=device-width,user-scalable=no,initial-scale="+u+",maximum-scale="+u+",minimum-scale="+u),r.documentElement.style.fontSize=a/2*s*n+"px"},e.exports=t["default"]}]);
flex(100, 1);</script>
```

* （新项目忽略）现有的less文件中的px单位做2倍处理，可以使用gulp脚本，在仓库跟目录新增gulpfile.js。

```
var gulp = require('gulp');

var replace = require('gulp-replace');

var gulpif = require('gulp-if');

var exec = require('child_process').exec;

var srcFiles = [
  './src/**/*.less'
];
gulp.task('doublepx', function(done){
  gulp.src(srcFiles)
    .pipe(gulpif(true, replace(/['"](\d+)px['"]|\b(\d+)px\b/g, function(pixel) {
      console.log(pixel, '=>', ( parseInt(pixel) * 2 ) + 'px');
      if ( /'|"/.test(pixel) || '0px'== pixel || '1px' == pixel) {
        return pixel;
      }
      return ( parseInt(pixel) * 2 ) + 'px';
    })))
    .pipe(gulp.dest('./src'));
  done();
});

gulp.task('default', ['doublepx']);
```
* 后续新的样式值都写成跟视觉稿（sketch）上标注的值一样即可。
* `webpack.config.js`脚本新增`pxtorem`配置：

```
  const pxtorem = require('postcss-pxtorem');
  webpackConfig.postcss.push(pxtorem({
    rootValue: 100,
    propWhiteList: [],
  }));
```

* 相关依赖请自行npm install。
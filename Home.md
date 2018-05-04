Welcome to the ant-design-mobile wiki! Please check our [homepage](https://mobile.ant.design) and [repo README](https://github.com/ant-design/ant-design-mobile).

<p align="center">
  <a href="https://mobile.ant.design">
    <img width="300" src="https://zos.alipayobjects.com/rmsportal/wIjMDnsrDoPPcIV.png">
  </a>
</p>

### Owners

- Site：@zhang740 @paranoidjk @warmhug
- @paranoidjk @zhang740 (表单列表类) 
    - `Icon` `Flex` `Grid` `List` `InputItem` `TextareaItem` `Checkbox` `Radio` `Switch` `ImagePicker` `Carousel` `Menu` `Pagination` `SearchBar` `Slider` `Stepper` `Steps`
- @zhang740 @warmhug (富交互类) 
    - `Calendar` `Tabs` `TabBar` `Picker` `DatePicker` `Tag`
- @silentcloud @zhang740 @warmhug (弹窗类) 
    - `ActivityIndicator` `Modal` `Toast` `NoticeBar` `SegmentedControl` `SwipeAction` `Popover`
- @warmhug @zhang740 (综合/杂项) 
    - `ListView` `ActionSheet` `Accordion` `Button` `Drawer` `Progress` `Badge` `NavBar` `Card` `Result`

注：名字从左到右，第一责任(owner)、第二责任(协助修改/review)、第三责任(review)

### Development

- 注意： antd-mobile 依赖的 rc-xx / rmc-xx 底层库的升级、**一定要“严格”遵守 [Semantic Versioning 2.0.0](http://semver.org/lang/zh-CN/) 语义化版本规范**，特别地、如果有 break change ，就需要升级 “主版本号”，另外 changelog 文档需要写清楚。break change 要慎重、需要多人讨论和 review。

- 注意：antd-mobile 兼容 [react](https://reactjs.org/) 和 [preact](https://preactjs.com/) ，网站中 [移动版本 (url中含 kitchen-sink)](https://mobile.ant.design/kitchen-sink/) 是基于 preact 运行、[桌面版本 (url中不含 kitchen-sink)](https://mobile.ant.design/) 是基于 react 运行。所以在 开发过程中 通过 **暂时** 修改 `package.json` 文件里 `scripts.start` 值 `...cross-env DEMO_ENV=preact bisheng...` 中的 preact 为 react ，即可让 移动版本demo 也在 react 中运行（执行命令`npm start`即可）。开发人员需要执行此流程来验证 **组件代码的改动在 react 和 preact 中都表现正确**。

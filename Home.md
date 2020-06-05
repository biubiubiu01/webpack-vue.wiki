# webpack-vue

## 总览

> 前言： 第一次学习webpack,为了深入了解webpack运行机制和原理,就自己搭建了一个，感觉个人搭建的看看就好,还需要多看看大佬是如何搭建脚手架的

> webpack-vue是为了熟悉学习webpack运行机制和原理搭建的项目，从0开始一步步搭建,并记录搭建中使用的插件和实际的运用

使用webpack 4.43.0

## 包含webpack插件和loader

* html:    
  html-webpack-plugin clean-webpack-plugin

* css:    
  style-loader css-loader sass-loader node-sass postcss-loader autoprefixer

* js:      
  babel-loader @babel/preset-env @babel/core @babel/polyfill

* vue:     
  vue-loader vue-template-compiler vue-style-loader vue vue-router axios vuex

* webpack: 

  file-loader url-loader webpack-dev-server webpack-merge copy-webpack-plugin happypack HardSourceWebpackPlugin 
  webpack-bundle-analyzer

* 其他:
  Echarts,ElementUI,driver.js,vue-count-to等

## webpack功能

-- 生成hmtl模板

-- 删除上一次的dist文件

-- 自动添加浏览器前缀

-- 使用sass预编译器

-- 转换ES6,7,8,9语法为ES5

-- 大于10k文件打包到dist，小于10k转换为base64

-- 热更新

-- 区分当前环境

-- 多线程打包

-- 缓存未改变模块

-- 打包大小分析

## 实现步骤

### 1.初体验

1. 新建一个文件 取名为webpack-vue
2. `cd webpack-vue  npm init -y  npm i -D webpack webpack-cli`
3. 新建 `src/main.js` ,里面随便写点 `console.log('hello,webpack')`
4. 修改 `package.json - >scripts` ,添加 `"build":"webpack src/main.js"`
5. 然后 `npm run build` 如果多了一个**dist**文件,那么初次打包就成功了

### 2.配置

1. 新建一个 `build` 文件夹,新建一个 `webpack.config.js`

2. 写入以下内容

` const path=require('path');`

 `module.exports = {`
    `mode:'development'`
 `}`






## 项目功能

-- 登录/注销

-- 动态路由

-- 页面权限

-- 开发和生产环境

-- menu导航菜单

-- table表

    -- 固定表头
    -- 动态表头

-- echarts图表

    -- 地图(配合高德api获取行政区边界，点击下钻)
    -- 饼图
    -- 柱状图
    -- 折线图
    -- 水球图

-- vue-count-to 数字滚动

-- dirver.js 引导页

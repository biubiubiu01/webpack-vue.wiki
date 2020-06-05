# webpack-vue

## 总览

前言： 第一次学习webpack,为了深入了解webpack运行机制和原理,就自己搭建了一个，感觉个人搭建的看看就好,还需要多看看大佬是如何搭建脚手架的

webpack-vue是为了熟悉学习webpack运行机制和原理搭建的项目，从0开始一步步搭建,并记录搭建中使用的插件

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

## 功能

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

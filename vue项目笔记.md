1: vue-cli脚手架初始化项目
node + webpack +淘宝镜像

node_modues文件夹:项目依赖

public文件夹：一般放置一些静态资源（图片），需要注意，放在publice中的静态资源，webpack进行打包的时候会原封不动的打包到dist文件夹中

src文件夹（程序员源代码文件夹）：
        asset文件夹：一般放置静态资源（一般放置多个组件公用的静态资源），需要注意，打包时webpack会把静态资源当成一个模块，打包到js文件里面
        components文件夹：一般放置非路由组件（全局组件）
        App.vue：唯一的根组件，Vue当中的组件（.vue）
        main.js：程序入口文件，也是整个程序当中最先执行的文件

babel.config.js：配置文件（babel相关）

package.json：认证项目的“身份证”，记录项目叫什么，有哪些依赖，项目怎么运行

package-lock.json：缓存性文件

REDADME.md：说明性文件

2：项目其他配置
2.1 项目运行起来时，浏览器自动打开
---package.json文件
"scripts": {
    "serve": "vue-cli-service serve --open",//--open运行项目时自动打开网页
    "build": "vue-cli-service build",
    "lint": "vue-cli-service lint"
  }

2.2 eslint校验功能关闭（定义某个变量不使用会报错）
---在根目录下创建一个vue.config.js,加入以下代码
module.exports = {
  //关闭eslint
  lintOnSave: false
}

2.3 src文件简写方法，配置别名
---jsconfig.json 配置别名@提示
{
    "compilerOptions":{
        "baseUrl": "./",
        "path": {
            "@/*": ["src/*"]
        }
    },
    "exclude": ["node_modules","dist"]
}

3：项目路由分析
vue-router 前端所谓的路由kv键值对
key: URL（地址栏中的路径）
value：相应的路由组件
注意：项目上中下结构

路由组件：
Home首页路由组件、Search路由组件、login登录路由、register注册路由

4：非路由组件
开发项目的时候：
1、书写静态页面
2、拆分组件
3、获取服务器的数据动态显示
4、完成相应的动态业务逻辑

注意1：创建组件的时候，组件结构 + 组件样式 + 组件资源
注意2：项目采用的是less样式，浏览器不能识别less样式，需要通过less、less-loader进行处理，把less样式变成css样式，浏览器才能识别(安装5版本的)
npm i --save less less-loader@5
注意3： 如果想让组件识别less样式，需要在style标签身上加上lang=less

4.1使用组件步骤（非路由组件）
-创建或者定义
-引入
-注册
-使用


5 组件路由的搭建
vue-router
-compoents:放置非路由组件

--src下面新建文件夹
-pages：用来放置路由组件

5.1配置路由
项目当中配置路由一般存放在router文件夹当中

5.2总结
路由组件与非路由组件的区别
1：路由组件一般放置在pages|views文件夹，非路由组件一般放置在components文件夹中
2：路由组件一般要在router文件夹中注册（使用的即为组件的名字），非路由组件使用时都是以标签的形式使用
3：注册完路由，不管是路由组件还是非路由组件身上都有$route、$router属性

$route:一般获取路由信息【路径、query、params等】
$router:一般进行编程式导航进行路由跳转【push、replace】

5.3路由的跳转？
路由的跳转有两种形式：
声明式导航router-link，可以进行路由的跳转
编程式导航push|replace，可以进行路由的跳转

编程式导航：声明式导航能做的，编程式导航都能做，除此之外，他还能其他业务逻辑

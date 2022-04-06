const http = require('http');
# 一、创建最基本的web服务器
//1 创建实例对象
const server = http.createServer();
//2 为实例绑定事件
server.on('request',function(req,res){
    console.log('有人正在访问我们的服务器');
})
//3 启动服务器
server.listen(80,function(){
    console.log('端口正在运行中......');
})
# 二、了解req请求对象
//1 创建实例对象
const server1 = http.createServer();
//2 为实例绑定事件
server1.on('request',function(req,res){
    //为了防止中文乱码格式，设置相应头
    res.setHeader('Content-Type','text/html;charset=utf-8')
    const str = `你请求的url地址是 ${req.url}，你请求的类型是${req.method}`
    console.log(str);
    res.end(str);//把内容发送到浏览器页面
})
//3 启动服务器
server1.listen(80,function(){
    console.log('端口正在运行中......');
})
# 三、根据不同的 url 响应不同的 html 内容
const server2 = http.createServer();
server2.on('request',function(req,res){
    //为了防止中文乱码格式，设置相应头
    res.setHeader('Content-Type','text/html;charset=utf-8')
    //1 获取url地址
    const url = req.url;
    //2 设置默认的相应内容为  404 Not found
    let Content = '404 Not found!'
    //3 判断用户请求是否为 / 或 /index.html首页
    if(url === '/' || url === '/index.html'){
        Content = '<h1>首页</h1>';
        res.end(Content);}
    //4 判断用户请求是否为 /about.html
    else if(url === '/about.html'){
        Content = ' 关于首页about';
        res.end(Content);
    }
})
server2.listen(80,function(){
    console.log('端口正在运行中......');
})
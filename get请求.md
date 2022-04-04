# html界面 
<style>
    .box{
        width: 100px;
        height: 100px;
        border :1px solid pink;
    }
    </style>
</head>
<body>
    <div class="box"></div>

    <script>
        // 获取元素
        const result = document.querySelector('.box');
        result.addEventListener('mouseover',function(){
            // 1 创建对象
            const xhr = new XMLHttpRequest();
            // 2 初始化 设置类型与 URL
            xhr.open('POST','http://128.0.0.1:8000/sever');
            // 是指请求头
            xhr.setRequestHeader('Content-Type','application/x-www-from-urlancode')
            // 3 发送
            xhr.send('123456');
            // 4 事件绑定
            xhr.onreadystatechange = function(){
            // 判断（服务器返回的所有结果）
            if(xhr.readyState === 4){
                // 判断响应式状态码 200 404 403 401 500
                // 2XX 成功
                if(xhr.status >= 200 && xhr.status < 300){
                    // 处理结果 行 头 空行 体
                    // 1 相应行
                    // console.log(xhr.status);//状态码
                    // console.log(xhr.statusText);//状态字符串
                    // console.log(xhr.response);//响应体
                    // 设置result的文本
                    result.innerHTML = xhr.response;                  
                }
                else{
                }                          
            }
            }
        }
        )
# js页面
// 1 引入express
const express = require('express');

// 2 创建对象
const app = express();

// 3 创建路由规则
app.get('/server',(request,response) => {
    // 设置响应
    response.setHeader('Access-Control-Allow-Origin','*')
    response.send('hello ajax');
});

// 4 监听端口启动服务
app.listen(8000,() => {
    console.log('服务已经启动，8000端口监听中......');
    
})

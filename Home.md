<img src="https://cloud.baidu.com/img/logo2x.png" width="155" height="44"></img>

> `Azeroth`基于`connect`中间件模式开发的`Web Framework`

#### 1. 🚀 控制器 - Controller
- 主要负责处理业务逻辑的部分


#### 2. 🚀 中间件 - Middleware:
- 主要负责一些全局性的工作
- 规范参考`connect`中间件规范
- 额外添加一些便于控制的开关

#### 3. 🚀 拦截器 - Interceptor
- 主要负责在`Action`执行前后做的一些处理工作

#### 4. 🚀 服务 - Service
- 基于Ioc模式可以穿插的通用服务


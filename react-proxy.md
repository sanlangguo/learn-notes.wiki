1. 在src目录下创建setupProxy.js
```
/src/setupProxy.js 内容如下

const { createProxyMiddleware } = require('http-proxy-middleware'); // 引入组件
module.exports = function(app) {
  app.use(
    '/', // 自定义页面path ‘/test’
    createProxyMiddleware({
      target: 'https://dev.com', //目标服务器地址
      changeOrigin: true,
      secure:true
    })
  );
};

```
2. 项目根目录下创建 .env.loc (loc 可以自定相关名称)
```
REACT_APP_API_BASE_URL = "http://172.23.130.193:3000/"  // 本地IP地址
```
3. package.json 配置启动参数
```
  "scripts": {
    "start:loc": "env-cmd -f .env.loc node scripts/start.js", 
  },
```

4. Api 拦截器
```
import axios from "axios";
import { message } from "antd";
const service = axios.create({
  baseURL: process.env.REACT_APP_API_BASE_URL, //代理地址或其他自定义备配置地址
  headers: {
    "content-type": "application/json;charset=UTF-8",
  },
  timeout: 5000,
  withCredentials: true,
});

// http request 拦截器
service.interceptors.request.use((config) => {
  const token = localStorage.getItem("token");
  if (token) {
    config.headers["Authorization"] = token;
  }
  return config;
});

// http response 拦截器
service.interceptors.response.use(
  (response) => {
    return response;
  },
  (error) => {
    if (error.response && (error.response.status === 401 || error.response.status === 403)) {
      message.error(error.response.status);
      window.localStorage.clear();
      window.location.replace("/johnson-system/login");
    }
    if (error === "Request failed with status code 500") {
      return false;
    }
    return Promise.reject(error);
  }
);

export default service;


```
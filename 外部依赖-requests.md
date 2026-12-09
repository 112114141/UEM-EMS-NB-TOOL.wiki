# requests

requests 是本项目唯一的第三方 HTTP 客户端依赖，用于以纯接口调用的方式访问正方教务系统（base_url 默认 `https://jw.cidp.edu.cn`），完成登录态校验、课程检索、选课提交等选课相关请求，替代笨重的浏览器自动化方案。

## 集成方式

项目通过 `requests.Session()` 创建并复用会话对象（`grab_core.py:14`），使 Cookie 与连接在多次请求间自动保持。会话初始化时即写入 `Cookie` 与 `User-Agent` 请求头（`grab_core.py:15`）。所有与教务系统的交互均通过 `session.get` / `session.post` 完成：如校准服务器时间的 `GET /`（`grab_core.py:45`）、携带 `X-Requested-With` 与 `Referer` 的选课初始化 POST（`grab_core.py:70`）、以及搜索课程与提交选课时携带表单数据的 POST（`grab_core.py:228`）。请求统一附带超时参数，常规请求 5 秒、抢课关键请求收紧到 3 秒，避免网络异常时长时间阻塞。

## 配置要点

请求头需显式设置：`Cookie` 去除换行与制表符后写入（`grab_core.py:15`），异步接口需带 `X-Requested-With: XMLHttpRequest`（`grab_core.py:71`），并设置对应页面的 `Referer`，否则教务系统可能拒绝请求。响应需手动指定 `resp.encoding = 'utf-8'`（`grab_core.py:149`）以保证中文内容正确解码；对返回文本需先行清洗 BOM 与空白，并识别 `logintimeout` 等字符串（`grab_core.py:78`）判定登录过期，而非仅依赖 HTTP 状态码，从而触发重新授权提示。

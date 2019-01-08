# step 1 创建 Xin Circle 应用

在 [https://imin.xin](https://imin.xin) 官网创建 Xin Circle 应用

# step 2 管理 Xin 应用

在 [我的机器人](https://imin.xin/mx_apps) 中找到应用，点击`管理`进入管理页面

根据需要进行设置，例如简介、入圈的限制等;

![](https://github.com/an-lee/iminxin/blob/master/public/mx-app-settings.png)

# step 3 绑定 Mixin App

## 3.1 进入 Xin Circle 的绑定设置

点击 `绑定Mixin` 进入绑定设置。注意这里面有两个URL，

- `The home uri`
- `The OAuth redirect uri`

其余是需要填写的 Mixin App 信息。

## 3.2 创建 Mixin App

前往 [Mixin 开发者管理页面](https://developers.mixin.one/dashboard)，点击 `Create New App` 创建一个 Mixin App。

其中的 `The home uri` 和 `The OAuth redirect uri` 按 3.2 步骤填写，其余根据实际情况填写。

相关的说明可参考 [Mixin 官方文档](https://developers.mixin.one/api/alpha-mixin-network/register-app/)

## 3.3 生成 `secret` 和 `session`

点击 `Click to generate a new secret` 和 `Click to generate a new session`，并将相应内容填写到 3.1 步骤中的页面中，点击 `绑定 Mixin` 按钮提交。

![](https://developers.mixin.one/api/images/register-app.png)

![](https://github.com/an-lee/iminxin/blob/master/public/bind-mixin-app.png)

一切顺利的话，会提示绑定成功。

![](https://github.com/an-lee/iminxin/raw/master/public/mx-apps.png)

# step 4 预览

在 imxin.xin 的应用管理页面中点击`预览`，可以抵达应用的 web 端。

在 Mixin Messenger 中搜索你的 Mixin id 可以找到你的 Mixin 机器人。

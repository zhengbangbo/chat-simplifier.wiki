## 一键部署

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fzhengbangbo%2Fchat-simplifier&env=OPENAI_API_KEY,NEXT_PUBLIC_USE_USER_KEY,OPENAI_MODEL&envDescription=%E7%82%B9%E5%87%BB%E5%8F%B3%E4%BE%A7%E3%80%8CLearn%20More%E3%80%8D%E6%9F%A5%E7%9C%8B%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F%E8%AF%B4%E6%98%8E&envLink=https%3A%2F%2Fgithub.com%2Fzhengbangbo%2Fchat-simplifier%2Fwiki%2FDeploy&project-name=chat-simplifier&repository-name=chat-simplifier)

## 环境变量说明

* OPENAI_API_KEY
* NEXT_PUBLIC_USE_USER_KEY：是否使用用户自己输入的 API 密钥（`true`/`false`)
* OPENAI_MODEL：请求 OpenAI 时使用的模型（如`text-davinci-003`）

## 获取 OpenAI API Key 方法

1. 参考[大圣老师的视频教程](https://www.bilibili.com/video/BV1GW4y1g7sV/)可以注册 OpenAI 帐号
2. 在 https://openai.com/api/ 登录，然后进入 https://platform.openai.com/account/api-keys 点击「Create new secret key」即可获得 OpenAI API Key

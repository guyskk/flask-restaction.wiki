# REST-Action风格的Web架构

## 概要

REST-Action是基于REST的Web架构，目的是使REST架构标准化，提高易用性。
REST-Action架构遵循实用原则，在REST之上添加Action概念。本文解释了如何将URL标准化，
通过元数据完成服务发现，处理资源依赖和重用，如何授权。

## Resource和Action

Resource在REST中是资源的概念，描述的是一个具体的事物，用URL表述类似于`/user/jack`，
在REST-Action中具体含义有所不同，描述的是一类事物，用URL表述类似于`/user`。用于描述具体事物的信息，
附加在QueryString中，类似于`/user?name=jack`。在许多情况下，用多个属性描述一个具体的事物会更容易理解，
例如描述一个圆`/cycle?x=0&y=0&r=16`是很直观的，而`/cycle/0/0/16`就很不直观。

Action描述的是对一类资源的操作，在REST中的Action只有GET, POST, PUT, DELETE...这几个，无法描述复杂的操作。
很大的原因是受HTTP协议的限制。因此，开发者在描述对资源的操作时有很大的分歧，例如描述加法计算，有
`POST /sum/num1/num2`，有`GET /sum/num1/num2`，有使用自定义的HTTP Method`ADD /num1/num2`。
REST-Action中有两种方式，适用于不同的用途。(1)同时需要描述其他计算操作，`GET /calculator/sum?num1=1&num2=2`
(2)仅仅描述加法计算，`GET /sum?num1=1&num2=2`。此处使用GET是因为不改变服务状态，若需要处理复杂的数据结构，
则统一改成POST，并使用JSON/XML等格式描述数据。不使用自定义HTTP Method主要是为了和HTTP协议兼容。

## URL标准化

将Action限定为HTTP Method开头可以很好的与HTTP协议兼容，例如 get_sum, post_sum，下划线作为分隔符
，转换过程也很直观，首先将HTTP Method取出，剩下部分作为URL，对一个Action的完整描述就变成
`POST /calculator/sum`，也可以描述为`calculator.post_sum`。

## Meta元数据

动态语言的强大之处很大程度是因为元数据，元编程/反射/自省都是利用了元数据。在实现服务发现和资源依赖过程中，
动态的获取Resource本身的信息可以代替复杂的配置文件，并且能够随代码更新而更新。Resource本身的信息也是一类资源，
完全可以通过Web接口获取。

另一方面，Resource是最小的功能集合，一个完整的服务需要多个Resource组合，多个Resource组合到一起作为一个API，
假设一个博客系统有3个Resource：`/user`, `/article`, `/comment`，这样可以通过`GET /`获取元数据。
这些资源也可以挂载到其他路径下，例如：`/api/user`, `/api/article`, `/api/comment`, 这样则通过`GET /api`获取元数据。

因此，规定Resource路径的共同部分为urlPrefix，若加上主机域名或IP，则构成完整的urlPrefix，通过`GET urlPrefix`
获取元数据。

## 资源发现和资源依赖

参考众多的包管理器，npm, pip, yum, apt-get等等，它们都很好的解决了资源依赖问题。
因此，需要一个统一的资源管理中心，注册资源只需要提供一个唯一名称和一个urlPrefix，由资源管理中心自动获取API的元数据，
解析其中的依赖和版本，注册成功之后便能供他人使用。授权信息亦可以从元数据中获取。

## Auth授权

操作需要授权的Resource，请求方需在请求头Authorization设置Token，服务方依据此Token验证权限。

考虑以下场景，服务方A给用户B提供免费服务，但用户B需要注册并登录后才能使用，同时A依赖服务C提供的需付费使用的Resource。

    A   C(服务器)
    |  /
    | /
    B(浏览器)

首先A要向C申请一个AccessKey-C，这个步骤是手工完成的。A内部设置一个AccessKey-A，用于授权B调用A。
A将自己需要的信息用AssceeKey-A签名后作为Token-A，将C需要的信息用AccessKey-C签名后作为Token-C ，
将Token-A 和 Token-C 一起返回给B。
B访问A时，在请求头中带上Token-A，A依据此Token验证B是否已授权。
B访问C时，在请求头中带上Token-C，C依据此Token验证B是否已授权。A访问C时，也是在请求头中带上Token-C。


## 元数据格式

    {
        "url_prefix":"",
        "versions":{
            "version":"url_prefix"
        },
        "requires":[{
            "name":"",
            "version",
            "access_key":""
        }],
        "resources":[{
            "name":"",
            "desc":"",
            "actions":[{
                "name":"",
                "desc":"",
                "input":{},
                "output":{}
            }]
        }]
    }

## 实现

REST-Action架构不限于特定语言，充分利用元数据能实现许多实用的特性。
[Flask-Restaction](https://github.com/guyskk/flask-restaction) 是用Python语言，基于Flask框架实现的REST-Action风格的Web框架，
目前已具备雏形，但还没有实现所有特性。
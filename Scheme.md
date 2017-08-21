## scheme 新的样式


### native
```
 localLogin                                  // 调用原生的登录页面
 login                                       // 调用 hybrid 登录
 systemSetting                               // 打开系统设置页面
 systemSettingAboutUs                        // 打开关于我们页面
 accountSetting                              // 打开个人账号设置页面
 taobaoSearch                                // 淘宝搜索页面
 taobaoOrderList                             // 淘宝订单页面
 retrieveTaobaoOrder                         // 找回淘宝订单页面
 drawMoneyList                               // 提现记录页面
 billDetailList                              // 金额明细页面
 drawMoney                                   // 提现页面
 mallOrderList                               // 商城订单页面
 contactServicer                             // 联系客服
 aPPGuideView                                // app 教程
 checkUpdate                                 // 检查更新
 ratingAPPInAppStore                         // 去评分

```


### webview
```
 base //参数 url，title，description，logo，
 mallDetail //mid，name，commission_rate;
 taobaoSearchdegradation //参数url, queryString
 taobaoMiddlePage //参数 url，commission_rate， open_iid

```


### baichuan
```
 itemId //参数 isv_code，itemId 商品id                        商品详情页
 url   //参数 isv_code，url                                  商品详情页
 cart                                                       //购物车
 tmallChaoShi                                               //天猫超市
 orderDetail   //参数 orderId 订单 id                         //订单详情页

```

### hybrid
```
 url   //参数 isv_code，url                                  商品详情页

```











## scheme 的基本调用样式（不可用）

```
  scheme: huigou://home/taobao-search //对应的 scheme 标识
  webapp: webapp/home/taobao-search.html //与 scheme 对应的 webapp 路径，完整 url 为 https://m.tbxzs.com/webapp/home/taobao-search.html

  type: "h5"|"native" //选择使用 native 还是 h5 打开页面   ======可选参数， 默认选择使用 native ======
  webapp : "webapp/home/taobaosearch.html" //与 scheme 对应的 新的 webapp 路径  ======可选参数======
  params: {
     a: "a"
     b: "b"
  } //打开页面时需要传递的参数, =====可选参数========

  callback: {
     status : "success" //or "error"
     code   : "1"       // -1 打开页面失败 
     data   : "打开页面成功" // scheme 不能被识别，并且返回 native 获取的 scheme 
  }

```
   **例子：**

```
 huigou://home/taobao-search?type%3dh5%26webapp%3dwebapp%2fhome%2ftaobao-search.html%26params%3d%7b%22a%22%3a+%22a%22%2c%22b%22%3a+%22b%22%7d
 decode样式: huigou://home/taobao-search?type=h5&webapp=webapp/home/taobao-search.html&params={"a": "a","b": "b"}
 处理方式 : 1. native 解析并获取对应的 scheme
           2. 检查 调用的类型 h5 | native
              native：通过 scheme 获取对应的类，然后打开页面并传递对应的 params 参数
              h5:查看 webapp 参数是否是否为空，如果不为空，则获取 webapp 和 params 参数并加工生成新网址，并调用
                   如果没有传递 webapp 值，则通过 scheme 获取对应的默认网址，并与参数 params 组合，并调用
           3. 返回 scheme 调用结果

```

## 调用 scheme 打开页面

### 基本原生目录结构

+ **home** *首页* APP 启动后进入的主页面

    - taobaosearch 打开淘宝搜索页面

          scheme: huigou://home/taobao-search
          webapp: webapp/home/taobao-search.html 

          type: "h5"|"native" 
          parama :  {
              search-key : "连衣裙" // 1.search-key 不为空则进入搜索列表页，并搜索 search-key 提供的商品 2.打开搜索主页  ======可选参数======
          }

          callback: {
              status : "success" //or "error"
              code   : "1"       // -1 打开页面失败 
              data   : "打开页面成功" // scheme 不能被识别，并且返回 native 获取的 scheme 
          }

+ **fanli**  *返利* 商场返利的主页面

    - mallsearch 打开商城搜索页面

          scheme: huigou://fanli/mall-search
          webapp: webapp/fanli/mall-search.html 

          type: "h5"|"native" 
          parama :  {
              search-key : "聚美优品" // 1.打开搜索主页，并搜索search-key 对应商城 2.打开搜索页面  ======可选参数======
          }

          callback: {
              status : 'success' //or 'error'
              code   : '1'       // -1 打开页面失败 
              data   : '打开页面成功' // scheme 不能被识别，并且返回 native 获取的 scheme 
          }

+ **cart**  *购物车* 淘宝购物页面


+ **my**  *我的* 个人中心页面

    - setting 打开系统设置页面

          scheme: huigou://my/setting
          webapp: webapp/my/setting.html

          type: "h5"|"native" 

          callback: {
              status : 'success' //or "error"
              code   : '1'       // -1 打开页面失败 
              data   : '打开页面成功' // scheme 不能被识别，并且返回 native 获取的 scheme 
          }


    - account  打开个人中心页面
          
          scheme: huigou://my/account
          webapp: webapp/my/account.html 

          type: "h5"|"native" 

          callback: {
              status : "success" //or "error"
              code   : "1"       // -1 打开页面失败 
              data   : "打开页面成功" // scheme 不能被识别，并且返回 native 获取的 scheme 
          }

        - avatar 打开修改头像页面

              scheme: huigou://my/account/avatar
              webapp: webapp/my/account/avatar.html

              type: "h5"|"native" 

              callback: {
                  status : "success" //or "error"
                  code   : "1"       // -1 打开页面失败 
                  data   : "打开页面成功" // scheme 不能被识别，并且返回 native 获取的 scheme 
              }

        - nickname 打开修改用户昵称页面

              scheme: huigou://my/account/nickname
              webapp: webapp/my/account/nickname.html 

              type: "h5"|"native" 

              callback: {
                  status : "success" //or "error"
                  code   : "1"       // -1 打开页面失败 
                  data   : "打开页面成功" // scheme 不能被识别，并且返回 native 获取的 scheme 
              }

        - realname 打开修改用户真实姓名页面

              scheme: huigou://my/account/realname
              webapp: webapp/my/account/realname.html 

              type: "h5"|"native" 

              callback: {
                  status : "success" //or "error"
                  code   : "1"       // -1 打开页面失败 
                  data   : "打开页面成功" // scheme 不能被识别，并且返回 native 获取的 scheme 
              }

        - sex  打开修改用户性别页面
              
              scheme: huigou://my/account/sex
              webapp: webapp/my/account/sex.html 

              type: "h5"|"native" 

              callback: {
                  status : "success" //or "error"
                  code   : "1"       // -1 打开页面失败 
                  data   : "打开页面成功" // scheme 不能被识别，并且返回 native 获取的 scheme 
              }

        - alipay  打开修改用户支付宝页面

              scheme: huigou://my/account/alipay
              webapp: webapp/my/account/alipay.html 

              type: "h5"|"native" 

              callback: {
                  status : "success" //or "error"
                  code   : "1"       // -1 打开页面失败 
                  data   : "打开页面成功" // scheme 不能被识别，并且返回 native 获取的 scheme 
              }

        - mobile  打开修改用户手机号页面

              scheme: huigou://home/mobile
              webapp: webapp/my/account/mobile.html 

              type: "h5"|"native" 

              callback: {
                  status : "success" //or "error"
                  code   : "1"       // -1 打开页面失败 
                  data   : "打开页面成功" // scheme 不能被识别，并且返回 native 获取的 scheme 
              }

        - password  打开修改用户密码页面

              scheme: huigou://my/account/password
              webapp: webapp/my/account/password.html 

              type: "h5"|"native" 

              callback: {
                  status : "success" //or "error"
                  code   : "1"       // -1 打开页面失败 
                  data   : "打开页面成功" // scheme 不能被识别，并且返回 native 获取的 scheme 
              }

    - drawjifenbao  打开提取集分宝页面

          scheme: huigou://my/draw-jifenbao
          webapp: webapp/my/draw-jifenbao.html 

          type: "h5"|"native" 

          callback: {
              status : "success" //or "error"
              code   : "1"       // -1 打开页面失败 
              data   : "打开页面成功" // scheme 不能被识别，并且返回 native 获取的 scheme 
          }


    - drawcash  打开提取现金页面

          scheme: huigou://my/draw-cash
          webapp: webapp/my/draw-cash.html 

          type: "h5"|"native" 

          callback: {
              status : "success" //or "error"
              code   : "1"       // -1 打开页面失败 
              data   : "打开页面成功" // scheme 不能被识别，并且返回 native 获取的 scheme 
          }


    - taobaoorder  打开淘宝订单页面

          scheme: huigou://my/taobao-order
          webapp: webapp/my/taobao-order.html 

          type: "h5"|"native" 
          parama :  {
              page-type："tracked" | "confirmed" //打开时默认的页面时，默认的页面 "已跟单"|"已结算"
              page : "3" // 1.设置了，默认获取的 page 对应的数据 2.如果没有，则默认加载第 page = 1 的数据
          }

          callback: {
              status : "success" //or "error"
              code   : "1"       // -1 打开页面失败 
              data   : "打开页面成功" // scheme 不能被识别，并且返回 native 获取的 scheme 
          }



    - mallorder  打开商城订单列表页面

          scheme: huigou://my/mall-order
          webapp: webapp/my/mall-order.html 

          type: "h5"|"native" 
          parama :  {
              page : "3" // 1.设置了，默认获取的 page 对应的数据 2.如果没有，则默认加载第 page = 1 的数据
          }

          callback: {
              status : "success" //or "error"
              code   : "1"       // -1 打开页面失败 
              data   : "打开页面成功" // scheme 不能被识别，并且返回 native 获取的 scheme 
          }


    - drawlist  打开体现记录页面

          scheme: huigou://my/draw-list
          webapp: webapp/my/draw-list.html 

          type: "h5"|"native" 
          parama :  {
              page : "3" // 1.设置了，默认获取的 page 对应的数据 2.如果没有，则默认加载第 page = 1 的数据
          }

          callback: {
              status : "success" //or "error"
              code   : "1"       // -1 打开页面失败 
              data   : "打开页面成功" // scheme 不能被识别，并且返回 native 获取的 scheme 
          }


    - billdetail  打开金额明细页面

          scheme: huigou://my/bill-detail
          webapp: webapp/my/bill-detail.html 

          type: "h5"|"native" 
          parama :  {
              page : "3" // 1.设置了，默认获取的 page 对应的数据 2.如果没有，则默认加载第 page = 1 的数据
          }

          callback: {
              status : "success" //or "error"
              code   : "1"       // -1 打开页面失败 
              data   : "打开页面成功" // scheme 不能被识别，并且返回 native 获取的 scheme 
          }



### 打开登录页面

  调用 APP 登录页面

    scheme: huigou://login
    webapp: webapp/login.html

    type: "h5"|"native"
    parama :  {
        username : "15689922502" // 如果存在则补填写到 username 输入框  ======可选参数======
        password : "123456" // 如果存在则补填写到 password 输入框  ======可选参数======
    }

    callback: {
        status : "success" //or "error"
        code   : "1"       // -1 打开页面失败 
        data   : "打开页面成功" // scheme 不能被识别，并且返回 native 获取的 scheme 
    }


### 打开普通网页
    
    scheme: huigou://hybrid-web

    params: {
        url: "https%3a%2f%2fm.tbxzs.com%2fwebapp%2fmy%2fdrawlist.html%3fa%3da%26b%3db%26c%3dc"// ======必选参数======
    }

    callback: {
        status : "success" //or "error"
        code   : "1"       // -1 打开页面失败
        data    : "打开页面成功" // scheme 不能被识别，并且返回 native 获取的 scheme 返回
    }


### 使用百川打开商品或页面

  **使用 百川打开商品，对应scheme**

    scheme: huigou://baichuan-web

    params: {
        url: 'url' //  ======可选参数====== 但是 url 和 itemid 至少提供一个，否则无法打开对应的商品
        itemid : 'itemid' //  ======可选参数======
        param : {
            rate: 'rate' //  ======可选参数======
            s   : '325'// 超级返时需要提供 ======可选参数======
        }//对应的参数，如 isv_code 参数
     }

     callback: {
         status : "success" //or "error"
         code   : "1"       // -1 打开页面失败 | -2 参数不正确
         data    : "打开页面成功" // scheme 不能被识别，并且返回 native 获取的 scheme 返回|  url、itemid 必须又一个不为空
     }

## 使用 scheme 调用接口

### 快速授权登录

- 调用百川的淘宝授权

      调用阿里百川的淘宝授权接口，只能用在百川内部（如切换百川当前的淘宝账号），不能用来作为账户登录
      scheme: huigou://baichuan/taobao-login
 
      callback: {
           status : "success" //or "error"
           code   : "1"       // -1 调用 scheme 失败 | 百川授权的 code
           data   : 调用成功" // scheme 不能被识别，并且返回 native 获取的 scheme 返回 | 百川返回的数据
       }
      
- 调用 QQ 登录授权

  **对应scheme**

      调用qq的授权登录接口
      scheme: huigou://login/qq-login

      callback: {
         status : "success" //or "error"
         code   : "1"       // -1 调用 scheme 失败 | QQ 授权的 code
         data    : "调用成功" // scheme 不能被识别，并且返回 native 获取的 scheme 返回 | QQ授权返回的数据
      }

- 调用微信登录授权（目前还没有集成）

  **对应scheme**

      调用微信的授权登录接口
      scheme: huigou://login/weixin-login

      callback: {
           status : "success" //or "error"
           code   : "1"       // -1 调用 scheme 失败  | 微信授权的 code
           data    : "调用成功" // scheme 不能被识别，并且返回 native 获取的 scheme 返回 | 微信授权返回的数据
      }

- 调用淘宝登录授权（目前还没有集成）

  **对应scheme**

      调用淘宝的授权登录接口
      scheme: huigou://login/taobao-login

      callback: {
          status : "success" //or "error"
          code   : "1"       // -1 调用 scheme 失败 | 淘宝授权的 code
          data    : "调用成功" // scheme 不能被识别，并且返回 native 获取的 scheme 返回 | 淘宝授权返回的数据
      }

### 检查升级

    检查升级 安卓会调用 bugly 的检查升级接口，苹果的会调用检查更新接口，调用后会弹出相应的更新提示
    scheme: huigou://check-update

    callback: {
        status : "success" //or "error"
        code   : "1"       // -1 调用shceme 失败，不能识别的 | -2  已经是最新版本，需要更新
        data    : "有新版本，已启动更新提示" // scheme 不能被识别，并且返回 native 获取的 scheme 返回 | 此版本已经是最新版本，需要更新
    }
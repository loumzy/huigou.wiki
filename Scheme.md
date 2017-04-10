## 调用 scheme 打开页面

### 基本原生目录结构

+ **home** *首页* APP 启动后进入的主页面

    - taobaosearch
          
          打开淘宝搜索页面
          scheme : home-taobaosearch
          webapp: webapp/home/taobaosearch.html //默认对应的webapp页面
          params: {
              "type": "h5"|"native" //使用 native 还是 h5 打开页面
              "webapp" : "webapp/home/taobaosearch.html" //是否替换默认的webapp地址，如果替换了，并且选用 h5 打开页面，则不会对比 scheme，直接调用对应的webapp 页面
          }
          callback: {
              "status" : "success" //or "error"
              "code"   : "1"       // -1 打开页面失败 | -2 正在使用老的scheme（这里可以提示用户升级）
              "msg"    : "打开页面成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)"
          }

+ **fanli**  *返利* 商场返利的主页面

    - mallsearch
          
          打开商城搜索页面
          scheme: fanli-mallsearch
          webapp: webapp/fanli/mallsearch.html //默认对应的webapp页面
          params: {
              "type": "h5"|"native" //使用 native 还是 h5 打开页面
              "webapp" : "webapp/fanli/mallsearch.html" //是否替换默认的webapp地址，如果替换了，并且选用 h5 打开页面，则不会对比 scheme，直接调用对应的webapp 页面
          }
          callback: {
              "status" : "success" //or "error"
              "code"   : "1"       // -1 打开页面失败 | -2 正在使用老的scheme（这里可以提示用户升级）
              "msg"    : "打开页面成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)"
          }

+ **cart**  *购物车* 淘宝购物页面


+ **my**  *我的* 个人中心页面

    - setting
          
          打开系统设置页面
          scheme: my-setting
          webapp: webapp/my/setting.html //默认对应的webapp页面
          params: {
              "type": "h5"|"native" //使用 native 还是 h5 打开页面
              "webapp" : "webapp/my/setting.html" //是否替换默认的webapp地址，如果替换了，并且选用 h5 打开页面，则不会对比 scheme，直接调用对应的webapp 页面
          }
          callback: {
              "status" : "success" //or "error"
              "code"   : "1"       // -1 打开页面失败 | -2 正在使用老的scheme（这里可以提示用户升级）
              "msg"    : "打开页面成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)"
          }

    - account
          
          打开个人中心页面
          scheme: my-account
          webapp: webapp/my/account.html //默认对应的webapp页面
          params: {
              "type": "h5"|"native" //使用 native 还是 h5 打开页面
              "webapp" : "webapp/my/account.html" //是否替换默认的webapp地址，如果替换了，并且选用 h5 打开页面，则不会对比 scheme，直接调用对应的webapp 页面
          }
          callback: {
              "status" : "success" //or "error"
              "code"   : "1"       // -1 打开页面失败 | -2 正在使用老的scheme（这里可以提示用户升级）
              "msg"    : "打开页面成功" // scheme 不能被识别 | "此 scheme 已经被弃用，  新的scheme 为 (new scheme)"
          }

        - avatar

              打开修改头像页面
              scheme: my-account-avatar
              webapp: webapp/my/account/avatar.html //默认对应的webapp页面
              params: {
                  "type": "h5"|"native" //使用 native 还是 h5 打开页面
                  "webapp" : "webapp/my/account/avatar.html" //是否替换默认的webapp地址，如果替换了，并且选用 h5 打开页面，则不会对比 scheme，直接调用对应的webapp 页面
              }
              callback: {
                  "status" : "success" //or "error"
                  "code"   : "1"       // -1 打开页面失败 | -2 正在使用老的scheme（这里可以提示用户升级）
                  "msg"    : "打开页面成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)"
              }

        - nickname

              打开修改用户昵称页面
              scheme: my-account-avatar
              webapp: webapp/my/account/nickname.html //默认对应的webapp页面
              params: {
                  "type": "h5"|"native" //使用 native 还是 h5 打开页面
                  "webapp" : "webapp/my/account/nickname.html" //是否替换默认的webapp地址，如果替换了，并且选用 h5 打开页面，则不会对比 scheme，直接调用对应的webapp 页面
              }
              callback: {
                  "status" : "success" //or "error"
                  "code"   : "1"       // -1 打开页面失败 | -2 正在使用老的scheme（这里可以提示用户升级）
                  "msg"    : "打开页面成功" // scheme 不能被识别 | "此 scheme 已经被弃用, 新的scheme 为 (new scheme)"
              }

        - realname

              打开修改用户真实姓名页面
              scheme: my-account-realname
              webapp: webapp/my/account/realname.html //默认对应的webapp页面
              params: {
                  "type": "h5"|"native" //使用 native 还是 h5 打开页面
                  "webapp" : "webapp/my/account/realname.html" //是否替换默认的webapp地址，如果替换了，并且选用 h5 打开页面，则不会对比 scheme，直接调用对应的webapp 页面
              }
              callback: {
                  "status" : "success" //or "error"
                  "code"   : "1"       // -1 打开页面失败 | -2 正在使用老的scheme（这里可以提示用户升级）
                  "msg"    : "打开页面成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)"
              }

        - sex

              打开修改用户性别页面
              scheme: my-account-sex
              webapp: webapp/my/account/sex.html //默认对应的webapp页面
              params: {
                  "type": "h5"|"native" //使用 native 还是 h5 打开页面
                  "webapp" : "webapp/my/account/sex.html" //是否替换默认的webapp地址，如果替换了，并且选用 h5 打开页面，则不会对比 scheme，直接调用对应的webapp 页面
              }
              callback: {
                  "status" : "success" //or "error"
                  "code"   : "1"       // -1 打开页面失败 | -2 正在使用老的scheme（这里可以提示用户升级）
                  "msg"    : "打开页面成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)"
              }

        - alipay

              打开修改用户支付宝页面
              scheme: my-account-alipay
              webapp: webapp/my/account/alipay.html //默认对应的webapp页面
              params: {
                  "type": "h5"|"native" //使用 native 还是 h5 打开页面
                  "webapp" : "webapp/my/account/alipay.html" //是否替换默认的webapp地址，如果替换了，并且选用 h5 打开页面，则不会对比 scheme，直接调用对应的webapp 页面
              }
              callback: {
                  "status" : "success" //or "error"
                  "code"   : "1"       // -1 打开页面失败 | -2 正在使用老的scheme（这里可以提示用户升级）
                  "msg"    : "打开页面成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)"
              }

        - mobile

              打开修改用户手机号页面
              scheme: home-mobile
              webapp: webapp/my/account/mobile.html //默认对应的webapp页面
              params: {
                  "type": "h5"|"native" //使用 native 还是 h5 打开页面
                  "webapp" : "webapp/my/account/mobile.html" //是否替换默认的webapp地址，如果替换了，并且选用 h5 打开页面，则不会对比 scheme，直接调用对应的webapp 页面
              }
              callback: {
                  "status" : "success" //or "error"
                  "code"   : "1"       // -1 打开页面失败 | -2 正在使用老的scheme（这里可以提示用户升级）
                  "msg"    : "打开页面成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)"
              }

        - password

              打开修改用户密码页面
              scheme: my-account-password
              webapp: webapp/my/account/password.html //默认对应的webapp页面
              params: {
                  "type": "h5"|"native" //使用 native 还是 h5 打开页面
                  "webapp" : "webapp/my/account/password.html" //是否替换默认的webapp地址，如果替换了，并且选用 h5 打开页面，则不会对比 scheme，直接调用对应的webapp 页面
              }
              callback: {
                  "status" : "success" //or "error"
                  "code"   : "1"       // -1 打开页面失败 | -2 正在使用老的scheme（这里可以提示用户升级）
                  "msg"    : "打开页面成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)"
              }

    - drawjifenbao

          打开提取集分宝页面
          scheme: my-drawjifenbao
          webapp: webapp/my/drawjifenbao.html //默认对应的webapp页面
          params: {
              "type": "h5"|"native" //使用 native 还是 h5 打开页面
              "webapp" : "webapp/my/drawjifenbao.html" //是否替换默认的webapp地址，如果替换了，并且选用 h5 打开页面，则不会对比 scheme，直接调用对应的webapp 页面
          }
          callback: {
              "status" : "success" //or "error"
              "code"   : "1"       // -1 打开页面失败 | -2 正在使用老的scheme（这里可以提示用户升级）
              "msg"    : "打开页面成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)"
          }

    - drawcash

          打开提取现金页面
          scheme: my-drawcash
          webapp: webapp/my/drawjifenbao.html //默认对应的webapp页面
          params: {
              "type": "h5"|"native" //使用 native 还是 h5 打开页面
              "webapp" : "webapp/my/drawjifenbao.html" //是否替换默认的webapp地址，如果替换了，并且选用 h5 打开页面，则不会对比 scheme，直接调用对应的webapp 页面
          }
          callback: {
              "status" : "success" //or "error"
              "code"   : "1"       // -1 打开页面失败 | -2 正在使用老的scheme（这里可以提示用户升级）
              "msg"    : "打开页面成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)"
          }

    - taobaoorder

          打开淘宝订单页面
          scheme: my-taobaoorder
          webapp: webapp/my/taobaoorder.html //默认对应的webapp页面
          params: {
              "type": "h5"|"native" //使用 native 还是 h5 打开页面
              "webapp" : "webapp/home/taobaosearch.html" //是否替换默认的webapp地址，如果替换了，并且选用 h5 打开页面，则不会对比 scheme，直接调用对应的webapp 页面
          }
          callback: {
              "status" : "success" //or "error"
              "code"   : "1"       // -1 打开页面失败 | -2 正在使用老的scheme（这里可以提示用户升级）
              "msg"    : "打开页面成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)"
          }

    - mallorder

          打开商城订单列表页面
          scheme: my-mallorder
          webapp: webapp/my/mallorder.html //默认对应的webapp页面
          params: {
              "type": "h5"|"native" //使用 native 还是 h5 打开页面
              "webapp" : "webapp/my/mallorder.html" //是否替换默认的webapp地址，如果替换了，并且选用 h5 打开页面，则不会对比 scheme，直接调用对应的webapp 页面
          }
          callback: {
              "status" : "success" //or "error"
              "code"   : "1"       // -1 打开页面失败 | -2 正在使用老的scheme（这里可以提示用户升级）
              "msg"    : "打开页面成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)"
          }

    - drawlist

          打开体现记录页面
          scheme: my-drawlist
          webapp: webapp/my/drawlist.html //默认对应的webapp页面
          params: {
              "type": "h5"|"native" //使用 native 还是 h5 打开页面
              "webapp" : "webapp/my/drawlist.html" //是否替换默认的webapp地址，如果替换了，并且选用 h5 打开页面，则不会对比 scheme，直接调用对应的webapp 页面
          }
          callback: {
              "status" : "success" //or "error"
              "code"   : "1"       // -1 打开页面失败 | -2 正在使用老的scheme（这里可以提示用户升级）
              "msg"    : "打开页面成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)"
          }

    - billdetail

          打开金额明细页面
          scheme: my-billdetail
          webapp: webapp/my/billdetail.html //默认对应的webapp页面
          params: {
              "type": "h5"|"native" //使用 native 还是 h5 打开页面
              "webapp" : "webapp/my/billdetail.html" //是否替换默认的webapp地址，如果替换了，并且选用 h5 打开页面，则不会对比 scheme，直接调用对应的webapp 页面
          }
          callback: {
              "status" : "success" //or "error"
              "code"   : "1"       // -1 打开页面失败 | -2 正在使用老的scheme（这里可以提示用户升级）
              "msg"    : "打开页面成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)"
          }

### 打开登录页面

    调用 APP 登录页面
    scheme: login
    webapp: webapp/login.html
    callback: {
        "status" : "success" //or "error"
        "code"   : "1"       // -1 打开页面失败 | -2 正在使用老的scheme（这里可以提示用户升级）
        "msg"    : "打开页面成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)"
    }

### 打开普通网页

    使用杂化 web 打开网址
    scheme: hybridweb
    params: {
        "url": "https://m.tbxzs.com/webapp/my/drawlist.html"
        "param" : {
            "a": "a"
            "b": "b"
         }//对应的参数
    }
    callback: {
        "status" : "success" //or "error"
        "code"   : "1"       // -1 打开页面失败 | -2 正在使用老的scheme（这里可以提示用户升级）
        "msg"    : "打开页面成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)"
    }

### 使用百川打开商品或页面

    调用 百川打开网页， url 和 itemid 至少提供一个，否则提示错误
    scheme: baichuanweb
    params: {
        "url": url //需要使用百川的打开页面的网址, 如果没有网址，留空
        "itemid" : itemid //使用百川打开商品ID对应的商品页面，如果没有id 留空
        "param" : {
            "rate": "rate"
            "s"   : "325"//超级返的特征码
         }//对应的参数，如 isv_code 参数
    }
    callback: {
        "status" : "success" //or "error"
        "code"   : "1"       // -1 打开页面失败 | -2 正在使用老的scheme（这里可以提示用户升级）| -3 参数不正确
        "msg"    : "打开页面成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)" |  url、itemid 必须又一个不为空
    }

## 使用 scheme 调用接口

### 快速授权登录

- 调用百川的淘宝授权

      调用阿里百川的淘宝授权接口，只能用在百川内部（如切换百川当前的淘宝账号），不能用来作为账户登录
      scheme: baichuan-taobao-login
      callback: {
          "status" : "success" //or "error"
          "code"   : "1"       // -1 调用 scheme 失败 | -2 正在使用老的scheme（这里可以提示用户升级））|百川授权的 code
          "msg"    : "调用成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)" | 百川授权的 msg
          "data"   : "百川返回的数据"
      }
      
- 调用 QQ 登录授权

      调用qq的授权登录接口
      scheme: qq-login
      callback: {
          "status" : "success" //or "error"
          "code"   : "1"       // -1 调用 scheme 失败 | -2 正在使用老的scheme（这里可以提示用户升级））| QQ 授权的 code
          "msg"    : "调用成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)" | QQ授权的 msg
          "data"   : "QQ授权返回的数据"
      }

- 调用微信登录授权（目前还没有集成）

      调用微信的授权登录接口
      scheme: weixin-login
      callback: {
          "status" : "success" //or "error"
          "code"   : "1"       // -1 调用 scheme 失败  | -2 正在使用老的scheme（这里可以提示用户升级））| 微信授权的 code
          "msg"    : "调用成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)" | 微信授权的 msg
          "data"   : "微信授权返回的数据"
      }

- 调用淘宝登录授权（目前还没有集成）

      调用淘宝的授权登录接口
      scheme: taobao-login
      callback: {
          "status" : "success" //or "error"
          "code"   : "1"       // -1 调用 scheme 失败 | -2 正在使用老的scheme（这里可以提示用户升级）|淘宝授权的 code
          "msg"    : "调用成功" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)" | 淘宝授权的 msg
          "data"   : "淘宝授权返回的数据"
      }

### 检查升级

      检查升级 安卓会调用 bugly 的检查升级接口，苹果的会调用检查更新接口，调用后会弹出相应的更新提示
      scheme: check-update
      callback: {
          "status" : "success" //or "error"
          "code"   : "1"       // -1 调用shceme 失败，不能识别的 | -2 正在使用老的scheme（这里可以提示用户升级） | -3 已经是最新版本，需要更新
          "msg"    : "有新版本，已启动更新提示" // scheme 不能被识别 | "此 scheme 已经被弃用，新的scheme 为 (new scheme)" | 此版本已经是最新版本，需要更新
      }
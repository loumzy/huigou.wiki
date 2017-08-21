## scheme 新的样式

### 接口控制打开方式

```
 jump_type //native， webview， baichuan， hybrid
 page_uri  //参照 jump_type 子类， 如native中的 login，systemSetting
 extra_param  //打开页面时，需要传递给页面的参数
 *****************************  native   *****************************

 page_uri:类别及说明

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



*****************************  webview   *****************************

 page_uri:类别及说明

 1. base //基本页面
    参数
       url              打开页面的地址，
                        需要 uid 信息时，请使用标识，hguid，客户端会做替换为 app + uid
                        需要 sign 信息时，请使用标识，hgsign，客户端会做替换为 uid + session_key 的md5签名

       title            页面标题，可选 
       description      页面介绍，用于分享，可选
       logo             页面logo，用于分享， 可选

 2. mallDetail //商城页面
    参数
      mid               商城id
      name              商城名字
      commission_rate   商城返利比例


 3. taobaoSearchdegradation //淘宝搜索降级
    参数
       url          降级的网址
                    需要 uid 信息时，请使用标识，hguid，客户端会做替换为 app + uid
                    需要 sign 信息时，请使用标识，hgsign，客户端会做替换为 uid + session_key 的md5签名

       queryString  搜索内容


 4. taobaoMiddlePage //打开淘宝商品详情，中间页面
    参数
      url              中间页网址，
                       需要 uid 信息时，请使用标识，hguid，客户端会做替换为 app + uid
                       需要 sign 信息时，请使用标识，hgsign，客户端会做替换为 uid + session_key 的md5签名

      commission_rate  商品返利比例
      open_iid         商品 id



*****************************  baichuan   *****************************

 page_uri:类别及说明
 
 
 1. itemId //商品详情页
    参数 
       isv_code     需要 uid 信息时，请使用标识，hguid，客户端会做替换为 app + uid
       itemId 商品id

                        
 2. url  //商品详情页
    参数
       isv_code    需要 uid 信息时，请使用标识，hguid，客户端会做替换为 app + uid
       url         需要 uid 信息时，请使用标识，hguid，客户端会做替换为 app + uid

                                
 3. cart //购物车


 4. tmallChaoShi //天猫超市


 5. orderDetail //订单详情页
    参数 
       orderId 订单id                         



*****************************  hybrid   *****************************

 page_uri:类别及说明

 url   
 参数
    url                    对应的网址
    title                  页面的标题，可选
    titleColor             页面标题的颜色，可选
    navigationBarColor     导航栏的颜色， 可选



//以后可以通过拼接的方式，生成 scheme 调用,拼接形式如,param 需要 urlencode
huigou://jump_type/page_uri?extra_param=urlencode_param

事例：huigou://baichuan/itemId?extra_param=urlencode{isv_code=code, itemId=id}

```
## scheme 新的样式

### 接口控制打开方式

```
 jump_type //native， webview， baichuan， hybrid
 page_uri  //参照 jump_type 子类， 如native中的 login，systemSetting
 extra_param  //打开页面时，需要传递给页面的参数
 *****************************  native   *****************************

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

 base //参数 url，title，description，logo，
 mallDetail //mid，name，commission_rate;
 taobaoSearchdegradation //参数url, queryString
 taobaoMiddlePage //参数 url，commission_rate， open_iid



*****************************  baichuan   *****************************
 itemId //参数 isv_code，itemId 商品id                        商品详情页
 url   //参数 isv_code，url                                  商品详情页
 cart                                                       //购物车
 tmallChaoShi                                               //天猫超市
 orderDetail   //参数 orderId 订单 id                         //订单详情页



*****************************  hybrid   *****************************
 url   //参数 url                                  商品详情页



//以后可以通过拼接的方式，生成 scheme 调用,拼接形式如,param 需要 urlencode
huigou://jump_type/page_uri?extra_param=urlencode_param

事例：huigou://baichuan/itemId?extra_param=urlencode{isv_code=code, itemId=id}

```


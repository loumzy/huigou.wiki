## 杂化时返回的结果，基本结果，待补充(还未上线)

```
HybridRequestSuccess = 200
HybridRequestNetworkConnectedError = -1000
HybridRequestParameterError = -1001
HybridRequestUserNotLoginError = -1002
HybridRequestUserShareError = -1003
HybridRequestUploadImageFail = -1004
```


## forword 
控制页面之间的跳转，已经相应的页面跳转动画

```javascript
/*
forward跳转基本使用
type取值为h5||native
topage为将要跳转的页面
如果是H5,要求topage为一个完整的url;如果是native
topage要求是native同事告诉h5的字符串,点击就能跳转到对应native页面
themeColor 新页面的主题颜色，导航栏和状态栏的颜色
pageTitle 新页面的标题
hasnavigation为跳转后是否需要导航条,true为显示,false不显示,不传就为true
closecurrentpage跳转到新页面后，是否需要关闭当前的页面,true为关闭,false不关闭,不传就为false
animate为动画参数,可以没有该字段,可以取值为:
none: 没有动画
push: 新页面左进,旧页面左出
pop: 旧页面右出,新页面右进,
present: 新页面从下面进来(这种时候页面默认从下面出去)
*/

//打开 h5 页面
//min support version 1.0
_.requestHybrid({
    tagname: 'forward',
    param: {
        topage: 'http://www.tbxzs.com',
        themeColor : 'FFFFFF',
        pageTitle : 'title',
        type: 'h5',
        animate: 'push'
    }
})


/*
native 调用样式
*/

//百川打开，商品id打开
//min support version 1.0
_.requestHybrid({
    tagname: 'forward',
    param: {
        topage: 'baichuan/item_detail', // scheme 去掉 'huigou://'
        type: 'native',
        param: {
            id: '538645751273',
            rate: '1200'
        },// 对应于 scheme 中的参数部分
        animate: 'push'
    },

    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }//当前版本没有回调
})

//百川打开，打开网页
//min support version 1.0
_.requestHybrid({
    tagname: 'forward',
    param: {
        topage: 'baichuan/web', // scheme 去掉 'huigou://'
        type: 'native',
        param: {
            url: 'https://h5.m.taobao.com/awp/core/detail.htm?id=538645751273'
        },// 对应于 scheme 中的参数部分
        animate: 'push'
    },

    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }//当前版本没有回调
})

//百川打开，打开超高返
_.requestHybrid({
    tagname: 'forward',
    param: {
        topage: 'baichuan/rebate_super', // scheme 去掉 'huigou://'
        type: 'native',
        param: {
            id: '65786',
            commission_rate: '3050',
            jump_url: 'https://s.click.taobao.com/55rRHnw?unid=app244027&notify=yes'
        },// 对应于 scheme 中的参数部分
        animate: 'push'
    },

    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }//当前版本没有回调
})

//百川打开，通过商品的订单号打开
//min support version 1.0
_.requestHybrid({
    tagname: 'forward',
    param: {
        topage: 'baichuan/order_detail', // scheme 去掉 'huigou://'
        type: 'native',
        param: {
            orderid: '150'
        },// 对应于 scheme 中的参数部分
        animate: 'push'
    },

    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }//当前版本没有回调
})

//系统相关，检查更新
//min support version 1.0
_.requestHybrid({
    tagname: 'forward',
    param: {
        topage: 'system/check_update', // scheme 去掉 'huigou://'
        type: 'native',
        animate: 'push'
    },

    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }//当前版本没有回调
})

//系统相关，检查切换淘宝打开方式
//min support version 1.0
_.requestHybrid({
    tagname: 'forward',
    param: {
        topage: 'system/aliopentype', // scheme 去掉 'huigou://'
        type: 'native',
        param: {
            type: 'native' //h5
        },// 对应于 scheme 中的参数部分
        animate: 'push'
    },

    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }//当前版本没有回调
})

//打开淘宝搜索页面
//min support version 1.0
_.requestHybrid({
    tagname: 'forward',
    param: {
        topage: 'taobao_Search', // scheme 去掉 'huigou://'
        type: 'native',
        animate: 'push'
    },

    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }//当前版本没有回调
})

//打开淘宝订单列表页面
// support version 1.0
_.requestHybrid({
    tagname: 'forward',
    param: {
        topage: 'my/order_lists', // scheme 去掉 'huigou://'
        type: 'native',
        param: {
            type: 'taobao' //mall
        },// 对应于 scheme 中的参数部分
        animate: 'push'
    },

    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }//当前版本没有回调
})

//打开订单列表页面
//min support version 1.0
_.requestHybrid({
    tagname: 'forward',
    param: {
        topage: 'my/shop_cart', // scheme 去掉 'huigou://'
        type: 'native',
        animate: 'push'
    },

    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }//当前版本没有回调
})

/**
调用非 hybrid webview
*/
// min support version 1.0
_.requestHybrid({
    tagname: 'forward',
    param: {
        topage: 'web', // scheme 去掉 'huigou://'
        type: 'native',
        param: {
            url: 'http://www.baidu.com'
            title: '百度'
            desc: '描述' //可选，主要用在有分享的页面
            thumbmp: '图片' //可选，主要用在有分享的页面

        },// 对应于 scheme 中的参数部分
        animate: 'push'
    },

    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }//当前版本没有回调
})

```

## 调用本地分享功能
调用微信、qq 分享功能

```javascript
/*
1. type: wechat 微信| wechattimeline 朋友圈 | qq QQ好友 | qzone QQ空间| urllink 复制链接
2. title： 分享标题
3. content ： 分享内容
4. logo ：分享图标
5. jumpurl ： 点击后跳转的网址
*/
_.requestHybrid({
    tagname: 'share',
    param: {
        type:'qq',
        title:'我已经拿到557.24元网购返利，不知道这个你亏大了！',
        content:'不要等到钱花光了才想着去省吃俭用。我使用惠购3年9个月，累计返利557.24元。',
        logo:'https://static.tbxzs.com/v3/images/task_invite_summar_share_logo.png',
        jumpurl:'http://m.v3.tbxzs.com/task/huigou_experience?code=NE6fQv'   
    },
    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }
});

```

## 调用本地上传图片
native 上传图片后，会给网页返回一个网址

```javascript
/*
 上传成功后会讲上传后返回的网址传递给网页
*/
_.requestHybrid({
    tagname: 'uploadimage',
    
    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }
});

```

## 调用拨打电话
```javascript
// min support version 3.0
/*
 调用拨打电话功能
*/
_.requestHybrid({
    tagname: 'dialPhone',
    param: {
        phoneNum:'13256838127' 
    },
    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }
});

/*
调用成功
{"data":"{"status":"success"}","code":200}

调用失败
{"data":"{"status":"error", "msg":errormsg}","code":200}

```

## header 组件
控制导航栏的标题、左右按钮（图片，事件）、已经显示和隐藏

```javascript
/*
header是否展示
display: true||false,true展示||false隐藏
animate: true||false,true为有动画 ||false为没有动画
*/
_.requestHybrid({
    tagname: 'showheader',
    param: {
        display: true,
        animate: true
    }
});

// min support version 1.0
/*
更新header
left与right参数说明:
left与right为一个数组,每个项目为一个对象
tagname是每个按钮的标志,一定要存在,且不能重复,Native需要对特定tagname设置图标
icon为图标,为一个url地址,可以没有
value如果设置了value便显示为文字,不设置便显示tagbname对应图标
callback为点击时候执行的回调
*/
/*
title为一个对象,包含参数:
tagname暂时为title,如果以后title有其它表现形式
title为字符串,主标题,必须设置
subtitle为字符串,可以为空,设置了就具有子标题
callback点击标题的时候执行的回调,可以为空
lefticon,righticon为标题左右图标,为一个url地址
 */

/* // min support version iOS1.0， android2.0
statusBarStyle: default 默认，状态栏字体为黑色 只对 iOS有效 | black 状态栏字体为白色，只对 iOS有效 | hide 隐藏状态栏
statusBarColor: 状态栏颜色 16进制字符串，如 '000000' 只对 android 有效，不要设置为白色，
naviBarColor: 导航栏颜色 16进制字符串，如 'FFFFFF' 
showNaviBar: 'true' 是否显示导航栏 true 显示 | false 隐藏
*/
_.requestHybrid({
    tagname: 'updateheader',
    param: {
       statusBarStyle:'default',
       statusBarColor:'000000',
       showNaviBar: 'true',
       naviBarColor: 'FFFFFF',
       left: [
            {
                tagname: 'back',
                icon: '...',
                callback: function () {
                   this.showToast('图标读取线上资源');
                }
             }
        ],
        title: {
            tagname: 'title',
            title: 'title',
            color:'FF0000'
            subtitle: '',
            lefticon : '',
            righticon : '',
            callback: function(){}
        },
        right: [
            {
                tagname: 'search',
                icon: '...',
                callback: function () {
                    this.showToast('图标读取线上资源');
                }
            }
        ]

     },

     callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
     }
    
});

```

## 数据请求
用来通过 api 和服务器交互，获取数据

```javascript
/*
一 、native 会根据提供的接口，（目前只支持 host 为 api.tbxzs.com）
   1. 支持：native 会替换并处理用户信息及签名 sign 然后做进入下一步
   2. 不支持：返回错误信息 ‘该 host 不符合 native 处理要求，请走 ajax 请求’

二、如果接口支持，会检查用户信息
   如果用户没有登录，返回错误信息，”用户没有登录“，如果登录，继续下一步

三、检查参数信息
   如果参数格式化错误，返回错误信息 “参数不正确”

四、请求数据
   如果网络错误，返回错误信息
   如果请求成功，返回服务端返回的信息（获取数据成功、或者服务端返回的错误信息）
*/
_.requestHybrid({
    tagname: 'put',
    param: {
        url: 'https://api.tbxzs.com/v3/member/info',
        param: {
              'uid': 'uid', //uid 是字符串既可，native 会做替换
              'member_info': member_info,
              'sign': 'uid,member_info,token' //sign ，提供参加 sign 对应的参数，先后顺序要与接口 md5 的顺序相同，native根据顺序组合，然后做签名           
        }
    },

    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }
});

```

## 登录
用来通过 验证码， qq， 人人登录

```javascript
/*

    String type;  //"qq","renren","password","verify_code" 四种不同类型登录
    HashMap<String, String> param;// 当使用 "password","verify_code" 需要根据接口要求传入相应参数， "qq","renren"不需要传入参数


*/
_.requestHybrid({
    tagname: 'login',
    param: {
        type: 'verify_code',
        param: {
              'username': mobile, //用户名，这里是手机号
              'verify_code': verify_code,
              'type': 'verify_code'
        }
    },

    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }
});

```


## 信息本地存储及用户信息读写
用来通过存储分为杂化信息存储和读写， 部分用户信息的读写

```javascript
/*
 *  可以读取的用户信息
 *  "uid", "username", "avatar", "gender", "money", "jifenbao",
 *  "amoney","amoney2", "tbusername", "dengji","alipay", "mobile", "regtime", "backstatus",
 *  "wid", "wx_name", "rr_id", "openid", "loginnum", "lastlogintime",
 *  "lasttixian", "qq", "email", "recommend_num", "total_reward",
 *
 *  type // "store", "read", "delete" 分为读和存储
 *
*/

//读取
_.requestHybrid({
    tagname: 'storage',
    param: {
        type: 'read',
        keys: ['uid','username']
    },

    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }
});


//写入
_.requestHybrid({
    tagname: 'storage',
    param: {
        type: 'store',
        saveParam: {
              'uid': 244027, //用户名，这里是手机号
              'usename': lou
        }
    },

    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }
});


//删除 可以删除除用户信息外杂化存储的数据
_.requestHybrid({
    tagname: 'storage',
    param: {
        type: 'delete',
        keys: ['key1','key2']
    },

    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }
});


```



## 剪贴板的使用
读取剪贴板，写入剪贴板

```javascript
/*
 *  clipText 需要写入的内容
 *  type // "write", "read"
 *
*/

//读取
_.requestHybrid({
    tagname: 'clipboard',
    param: {
        type: 'read'
    },

    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }
});


//写入
_.requestHybrid({
    tagname: 'clipboard',
    param: {
        type: 'write',
        clipText: 'clipText test'
    },

    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }
});


```



## 检查申请权限


```javascript
/*
 * 检查的权限
 *
 * "Notifications"
 * "Contacts"
 * "Events"
 * "LocationAlways"
 * "LocationInUse"
 * "Microphone"
 * "Camera"
 * "Photos"
 * "Reminders"
 * "Bluetooth"
 * "Motion"
 *
 * 返回值
 * "Authorized"
 * "Unauthorized"
 * return "Unknown"
 * return "Disabled"
 *
*/

//读取
_.requestHybrid({
    tagname: 'clipboard',
    param: {
        type: 'read'
    },

    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }
});


//写入
_.requestHybrid({
    tagname: 'clipboard',
    param: {
        type: 'write',
        clipText: 'clipText test'
    },

    callback: function (data) {
        scope.hideLoading();
        scope.$('.js-content').html(JSON.stringify(data));
    }
});


```


## 拉取增量包
提前下载 webapp 的网页、js、css 等文件

```javascript

/*
 用户点击系统会回到首页,并且准备拉取更新
 API端需要读取，获取版本状态:http://m.tbxzs.com/webapp/hybrid_ver.json
 {
    "errcode": 0,
    "data": [
        {
            "channel": "blade",
            "version": "1.0.0",
            "src": "http://m.tbxzs.com/webapp/blade.zip"
        },
        {
            "channel": "static",
            "version": "1.0.0",
            "src": "http://m.tbxzs.com/webapp/static.zip"
        },
        {
            "channel": "demo",
            "version": "1.0.0",
            "src": "http://m.tbxzs.com/webapp/demo.zip"
        }
    ]
}
返回信息给接口，https://api.tbxzs.com/v3/webapp/latest_version

 只要远端版本号比Native存的版本大,便会拉取对应频道压缩包做更新:
 http://m.tbxzs.com/webapp/blade.zip
 http://m.tbxzs.com/webapp/static.zip
 http://m.tbxzs.com/webapp/demo.zip

 随着业务的增加，可以添加新的模块，比如增加登录注册模块
    {
        "channel": "login",
        "version": "1.0.0",
        "src": "http://m.tbxzs.com/webapp/login.zip"
     }
 */

//拉取更新包
_.requestHybrid({
    tagname: 'checkver'
});

```
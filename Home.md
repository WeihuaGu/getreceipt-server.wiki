#### 如何生成支付宝任意金额的二维码？
支付宝有个叫转账码的东东，当然这个必须用H5,也就是人家手机装了支付宝，并且用手机访问以下链接：
`alipays://platformapi/startapp?appId=09999988&actionType=toAccount&goBack=NO&amount=1.00&userId=XXX&memo=pay`

- 我解释一下，这个很好看懂，appId现在是09999988
- amount后面跟金额,memo就是转账的备注
- userId就是你支付宝的id，这个pc登录 `https://my.alipay.com/portal/i.htm`就可以看到

人家不用手机访问怎么办？

那就只有用手机生成收款码，传上去了



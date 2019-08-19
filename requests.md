### 网页向服务器发起的请求统计

#### http://wenshu.court.gov.cn/WZWSREL0xpc3QvTGlzdD9jb25kaXRpb25zPXNlYXJjaFdvcmQrMStBSkxYKyslRTYlQTElODglRTQlQkIlQjYlRTclQjElQkIlRTUlOUUlOEI6JUU1JTg4JTkxJUU0JUJBJThCJUU2JUExJTg4JUU0JUJCJUI2JnNvcnR0eXBlPTE=?
```wzwschallenge=V1pXU19DT05GSVJNX1BSRUZJWF9MQUJFTDM0ODc3MzE=
Host: wenshu.court.gov.cn
wzwschallenge=
含有这个的是奇安信的反爬虫功能, 会修改cookie内容
不使用代理可不可以? 会不会导致cookie失效?
另外这个请求url有可能是根据cookie算出来的, 再次刷新后会返回302 Moved Temporarily
```

#### http://wenshu.court.gov.cn/List/List?conditions=searchWord+1+AJLX++%E6%A1%88%E4%BB%B6%E7%B1%BB%E5%9E%8B:%E5%88%91%E4%BA%8B%E6%A1%88%E4%BB%B6&sorttype=1
```
Host: wenshu.court.gov.cn
/List/List?conditions=
列表页面, 在翻页时url也不会变
但是这个接口返回的是列表页的网页架子，不包含内容
所以可以尝试缓存结果, 并且不需要使用代理
```

#### http://wenshu.court.gov.cn/List/TreeList
```
请求方式：POST
Host: wenshu.court.gov.cn
X-Requested-With: XMLHttpRequest
AJAX请求，返回内容看起来像是固定的，可以不走代理，并且缓存住结果
```

#### http://wenshu.court.gov.cn/Index/UserInfo
```
请求方式：POST
Host: wenshu.court.gov.cn
X-Requested-With: XMLHttpRequest
AJAX请求，返回内容应该是用户信息，不登录的话不需要，可以不走代理，并且缓存住结果
```

#### http://wenshu.court.gov.cn/List/TreeContent
```
请求方式：POST
Host: wenshu.court.gov.cn
X-Requested-With: XMLHttpRequest
AJAX请求，返回内容为关键字列表，不走代理，并且缓存住结果
```

#### http://wenshu.court.gov.cn/List/GetAllRelateFiles
```
请求方式：POST
Host: wenshu.court.gov.cn
X-Requested-With: XMLHttpRequest
AJAX请求，返回内容为空列表，不走代理，并且缓存住结果
```

#### http://wenshu.court.gov.cn/List/ListContent
```
请求方式：POST
Host: wenshu.court.gov.cn
X-Requested-With: XMLHttpRequest
AJAX请求，主要的请求接口，返回的是列表内容，走代理并且不能缓存结果

返回内容的解密方法：
eval(unzip(RunEval))
com.str.Decrypt(unzip(DocID))


一段返回结果示例：
"[{\"RunEval\":\"\",\"Count\":\"99858\"},
{\"裁判要旨段原文\":\"\",\"案件类型\":\"1\",\"裁判日期\":\"2015-09-24\",\"案件名称\":\"\",\"文书ID\":\"\",\"审判程序\":\"\",\"案号\":\"（2015）高刑终字第410号\",\"法院名称\":\"北京市高级人民法院\"},
{\"裁判要旨段原文\":\"\",\"案件类型\":\"1\",\"裁判日期\":\"2014-08-20\",\"案件名称\":\"\",\"文书ID\":\"\",\"审判程序\":\"\",\"案号\":\"（2014）高刑执字第334号\",\"法院名称\":\"北京市高级人民法院\"},
{\"裁判要旨段原文\":\"\",\"案件类型\":\"1\",\"裁判日期\":\"2015-02-09\",\"案件名称\":\"\",\"文书ID\":\"\",\"审判程序\":\"\",\"案号\":\"（2015）高刑终字第10号\",\"法院名称\":\"北京市高级人民法院\"},
{\"裁判要旨段原文\":\"\",\"案件类型\":\"1\",\"裁判日期\":\"2015-08-10\",\"案件名称\":\"\",\"文书ID\":\"\",\"审判程序\":\"\",\"案号\":\"（2015）高刑终字第217号\",\"法院名称\":\"北京市高级人民法院\"},
{\"裁判要旨段原文\":\"\",\"案件类型\":\"1\",\"裁判日期\":\"2015-06-09\",\"案件名称\":\"\",\"文书ID\":\"\",\"审判程序\":\"\",\"案号\":\"（2015）高刑终字第248号\",\"法院名称\":\"北京市高级人民法院\"},
{\"裁判要旨段原文\":\"\",\"案件类型\":\"1\",\"裁判日期\":\"2014-09-05\",\"案件名称\":\"\",\"文书ID\":\"\",\"审判程序\":\"\",\"案号\":\"（2014）高刑终字第372号\",\"法院名称\":\"北京市高级人民法院\"},
{\"裁判要旨段原文\":\"\",\"案件类型\":\"1\",\"裁判日期\":\"2014-11-13\",\"案件名称\":\"\",\"文书ID\":\"\",\"审判程序\":\"\",\"案号\":\"（2014）高刑执字第479号\",\"法院名称\":\"北京市高级人民法院\"},
{\"裁判要旨段原文\":\"\",\"案件类型\":\"1\",\"裁判日期\":\"2015-04-09\",\"案件名称\":\"\",\"文书ID\":\"\",\"审判程序\":\"\",\"案号\":\"（2015）高刑终字第101号\",\"法院名称\":\"北京市高级人民法院\"},
{\"裁判要旨段原文\":\"\",\"案件类型\":\"1\",\"裁判日期\":\"2015-05-12\",\"案件名称\":\"\",\"文书ID\":\"\",\"审判程序\":\"\",\"案号\":\"（2015）高刑执字第219号\",\"法院名称\":\"北京市高级人民法院\"},
{\"裁判要旨段原文\":\"\",\"案件类型\":\"1\",\"裁判日期\":\"2014-09-15\",\"案件名称\":\"\",\"文书ID\":\"\",\"审判程序\":\"\",\"案号\":\"（2014）高刑终字第271号\",\"法院名称\":\"北京市高级人民法院\"}]"
```

#### http://wenshu.court.gov.cn/List/GetAllRelateFiles
```
获取关联文书的接口
请求时也需要带上cookie参数

FormData
caseInfoAll: 2B1A9E2A6F06733A17CC184CD3667A7D8BEF83439AAD94D53AE18034EA14DD4844BF80BB64E8C0C59DE1D499672C1352AFECA51809FC2F516F53A54B0CA770D550B55141B6E17C767EAF29C44F4C57401572612A3DA43B99A25F8287287F7F22F2DCFFD934C74BAC6B9F11412E3A3B57|北京市高级人民法院|（2015）高刑终字第410号|1~1F6EA6C3FC35D9A0E2D288103CE70F08B41586BFDBEDC5E6A6CA82CDE0142A657E60444A8F28C6F95B294080529242642C8C3DEFBBC6A617F809A43995004C25EC78953F08E45D6CDF7D50E79CEC1E28C9008B9D537A7055E077B318F4D444AB1F7360A7D8F514EC621850972A1F54E4|北京市高级人民法院|（2014）高刑执字第334号|1~32543F16666E74E526B94D08B87BA6A34503E085E5F500A1454A0724F0E16FE868597711768CE58402B67F9C759F6FAD186199C68C63469ED677AB4EECCDA5E75F07EFEC94F73011E77E8A7179CB7B44FE423582539BE6B8F249578B1AB3B1CD7BB646FA5C01C23FA8689AD35F49A07F|北京市高级人民法院|（2015）高刑终字第10号|1~E4E00A662C5A5A9FF680C10BEBE99F4B2BBE54C1AFF863F8108C4CBFA8341D8EA98D4EC8DB1271F21428846732C243805D92765A3CB4E140DE6D8DA5E8E2D71BF66C77FD4EAC28A1D69868D30471B4D33FDD88667DE8DFD35AA9459E33B532C43FF082B62B5922B854A5EBA7510B98FC|北京市高级人民法院|（2015）高刑终字第217号|1~21D742B45FF3505E4D352011EC2DC01A63A3131AEED54D84921E26F6E8DDD5963F3E8A67D57C497179D358A6063D51B99DA793A988A159A60A6CEF05FC786DE80990BA0A23F5DABA341B2F6CAC505D5A3DB2EEEC513C06B2919DF1B853E0384784A2A8DF359C7DF82610401684A9F736|北京市高级人民法院|（2015）高刑终字第248号|1~5FB8CD70594B40E4C3F32CE54321C4F9E05D4C815F5C424F6BBD3EE1D6F2FD29C6CA16446FBA90E9AD0268DEB2566DF00134EDAB6F4EFFDE19E59E2CAF4715A9D7F2A4D533ACC44C4DBCD28722BE0A7EA5376DD4AF780FC32024B5E0FFF2FB60DE69ABD218B71E6E99EE1482CB48D756|北京市高级人民法院|（2014）高刑终字第372号|1~5DE2EB61058AFCBF4C776376C588F7C24F22BEAB39AE5BCF5562316DF62B38833044E8DF849A135F4A5B31A3A47669ABECBD6D8D2B7E427259C8248F3848905C84949D3D46284A93B6B46A283717E1C0CC7A67EF80DA099563214F6E31442744E63A2696B82D5EDA37E2284C8ACB2917|北京市高级人民法院|（2014）高刑执字第479号|1~E69BC8C217BE552D5D6211025AF0847ECF2724168E55E0A8AEFD2F1645654BCC8CC61FAA43EE7A3384FA890DFD4F32C9E85A7278ADF2F71D434C6AE5C9B49400D26D543C6DCD66C9C968EC6C06D33A6F0981B8CB7FA167423249A4F7647C0D2EB95BC5DFFF93C76333D42816B2C9C99C|北京市高级人民法院|（2015）高刑终字第101号|1~8F8D67DE7F4D0DB22C68443F031DFC2B9878612684B50F30EED282D7F0083D7829DAD05FD5DEC5D1E973DA94EA20B6080950DCAFD5EA0EBC6EB10E6FB709C3C002A4641B0698CB95D6BA464C7F751F9A3715C07517AEA98220AA18DFC983D360B28FA8FB4E685430263056E97E36EB95|北京市高级人民法院|（2015）高刑执字第219号|1~34FDCDC527D27A04177B4722F50B2E45E316A4244A1B1C7B228C54B8ABD75B23D380EEBAADD49584927744F65F5158ED188D3779D166F17CD0441BE2A76EBBC4DBD94C9E5A4487238548252880F1B339C820F47326B408280C0826A90B539150BB44A6FEBB7FE6DA836CD8E31E541ABC|北京市高级人民法院|（2014）高刑终字第271号|1


返回内容
"{\"RelateFiles\":[
    {\"RelateFile\":[]},
    {\"RelateFile\":[]},
    {\"RelateFile\":[]},
    {\"RelateFile\":[
        {\"文书ID\":\"\",\"Type\":\"1\",\"Mark\":\"\",\"审判程序\":\"\",\"审理法院\":\"\",\"案号\":\"（2015）三中刑初字第00018号\",\"裁判日期\":\"2015-03-18\",\"结案方式\":\"\"}]
    },
    {\"RelateFile\":[]},
    {\"RelateFile\":[
        {\"文书ID\":\"\",\"Type\":\"1\",\"Mark\":\"\",\"审判程序\":\"\",\"审理法院\":\"\",\"案号\":\"（2019）吉01刑更1885号\",\"裁判日期\":\"2019-05-28\",\"结案方式\":\"\"},
        {\"文书ID\":\"\",\"Type\":\"1\",\"Mark\":\"\",\"审判程序\":\"\",\"审理法院\":\"\",\"案号\":\"（2017）吉02刑再15号\",\"裁判日期\":\"2017-12-04\",\"结案方式\":\"\"},
        {\"文书ID\":\"\",\"Type\":\"1\",\"Mark\":\"\",\"审判程序\":\"\",\"审理法院\":\"\",\"案号\":\"（2017）吉02刑抗6号\",\"裁判日期\":\"2017-04-26\",\"结案方式\":\"\"},
        {\"文书ID\":\"\",\"Type\":\"1\",\"Mark\":\"\",\"审判程序\":\"\",\"审理法院\":\"\",\"案号\":\"（2014）一中刑初字第1471号\",\"裁判日期\":\"2014-07-10\",\"结案方式\":\"\"}]
    },
    {\"RelateFile\":[]},{\"RelateFile\":[]},{\"RelateFile\":[]},
    {\"RelateFile\":[]}]}"
```

```
blob:http://wenshu.court.gov.cn/284fa8f0-1139-410b-8270-1cdb34871fb1
blob:http://wenshu.court.gov.cn/92cbabf9-203a-4649-94fe-89af894f602f
blob:http://wenshu.court.gov.cn/ab2232e9-51ec-4bf1-918d-e5b98b3a987d
blob:http://wenshu.court.gov.cn/f04cd7b0-1002-4e79-9706-ff0f4314cb54
blob:http://wenshu.court.gov.cn/86971b30-1ca4-4fac-9611-564c63848976
blob:http://wenshu.court.gov.cn/112aaa57-6864-4f97-b34c-a166d3bc41e6
blob:http://wenshu.court.gov.cn/99bf2578-c214-4b2a-afd8-51053c3c8ae8
返回的是js内容固定
```

```
http://wenshu.court.gov.cn/Assets/js/dist/libs/jquery-1.9.0.min.js
http://wenshu.court.gov.cn/Assets/js/dist/libs/md5.js
http://wenshu.court.gov.cn/Assets/js/dist/libs/base64.js
http://wenshu.court.gov.cn/Assets/js/libs/js/framework.js
http://wenshu.court.gov.cn/Assets/js/libs/js/form/datePicker/WdatePicker.js
http://wenshu.court.gov.cn/Scripts/respond.min.js
http://wenshu.court.gov.cn/Assets/js/Lawyee.CPWSW.WebsiteLog.js
http://wenshu.court.gov.cn/Assets/js/Lawyee.CPWSW.JsTree.js
http://wenshu.court.gov.cn/Assets/js/Lawyee.CPWSW.ListLoad.js
http://wenshu.court.gov.cn/Assets/js/Lawyee.CPWSW.Common.js
http://wenshu.court.gov.cn/Assets/js/Lawyee.CPWSW.GridSum.js
http://wenshu.court.gov.cn/Assets/js/Lawyee.CPWSW.BaiduStatic.js
http://wenshu.court.gov.cn/Assets/js/lawyee.namespace.root.js
http://wenshu.court.gov.cn/Assets/js/libs/js/popup/drag.js
http://wenshu.court.gov.cn/Assets/js/Lawyee.CPWSW.MobileApp.js
http://wenshu.court.gov.cn/Assets/Js/components/core-min.js
http://wenshu.court.gov.cn/Assets/Js/rollups/aes.js
http://wenshu.court.gov.cn/Assets/Js/pako.min.js
http://wenshu.court.gov.cn/Assets/js/Lawyee.CPWSW.PageFooter.js
本地会有缓存, 代理上也设置缓存
```

```
http://wenshu.court.gov.cn/Assets/js/dist/libs/sha1.js
http://wenshu.court.gov.cn/Assets/js/dist/jstree.js
http://wenshu.court.gov.cn/Assets/js/libs/js/language/cn.js
http://wenshu.court.gov.cn/Assets/js/libs/js/table/quiGrid.js
http://wenshu.court.gov.cn/Assets/js/libs/js/nav20180919/pageNumber.js
http://wenshu.court.gov.cn/Assets/js/libs/js/tree/ztree/ztree.js
http://wenshu.court.gov.cn/Assets/js/Lawyee.CPWSW.SearchList.js
http://wenshu.court.gov.cn/Assets/js/20180919/Lawyee.CPWSW.List.js
http://wenshu.court.gov.cn/Assets/js/lawyee.selectTree.js
http://wenshu.court.gov.cn/Assets/js/Lawyee.CPWSW.DictData.js
http://wenshu.court.gov.cn/Assets/js/libs/js/popup/dialog.js
http://wenshu.court.gov.cn/Assets/js/Base64.js
http://wenshu.court.gov.cn/Assets/Js/rawinflate.js
http://wenshu.court.gov.cn/Assets/Js/rawdeflate.js
http://wenshu.court.gov.cn/Assets/Lawyee.CPWSW.PageHead.js
http://wenshu.court.gov.cn/Assets/js/20180914/Lawyee.CPWSW.ListExtend.js
要求不要缓存
但是内容实际上不会变化，在代理上进行缓存，并且忽略header属性
```

```
http://wenshu.court.gov.cn/Assets/css/User.css
http://wenshu.court.gov.cn/Assets/css/List.css
http://wenshu.court.gov.cn/Assets/css/Menu.css
http://wenshu.court.gov.cn/Assets/css/MainIndex.css
http://wenshu.court.gov.cn/Assets/js/dist/themes/default/style.css
http://wenshu.court.gov.cn/Assets/js/libs/skins/red/style.css
http://wenshu.court.gov.cn/Assets/js/libs/css/framework/position.css
要求不要缓存
但内容实际上不会变化, 在代理上进行缓存，并且忽略header属性
```

```
http://wenshu.court.gov.cn/Assets/js/libs/css/import_basic.css
http://wenshu.court.gov.cn/Assets/js/libs/js/tree/ztree/ztree.css
http://wenshu.court.gov.cn/Assets/js/libs/css/framework/reset.css
http://wenshu.court.gov.cn/Assets/js/libs/css/framework/basic.css
http://wenshu.court.gov.cn/Assets/js/libs/css/framework/form.css
http://wenshu.court.gov.cn/Assets/js/libs/css/framework/icon.css
http://wenshu.court.gov.cn/Assets/js/libs/css/framework/code.css
http://wenshu.court.gov.cn/Assets/js/libs/js/form/datePicker/skin/WdatePicker.css
本地会有缓存，代理上也设置缓存
```

```
http://wenshu.court.gov.cn/Assets/img/content/content_comment_close.png
http://wenshu.court.gov.cn/Assets/img/Index/banner.jpg
http://wenshu.court.gov.cn/Assets/img/Index/zhuye.png
http://wenshu.court.gov.cn/Assets/img/Index/yuyan.png
http://wenshu.court.gov.cn/Assets/img/list/list-searchbox-condition-bg.png
http://wenshu.court.gov.cn/Assets/img/list/01.png
http://wenshu.court.gov.cn/Assets/img/Index/help.png
http://wenshu.court.gov.cn/Assets/img/list/list_maxsearch.png
http://wenshu.court.gov.cn/Assets/js/libs/skins/red/form/selInputBg.jpg
http://wenshu.court.gov.cn/Assets/js/libs/icons/loading.gif
http://wenshu.court.gov.cn/Assets/js/dist/themes/default/throbber.gif
http://wenshu.court.gov.cn/Assets/img/list-sort-hover.png
http://wenshu.court.gov.cn/Assets/img/list/list_batch_btn.png
http://wenshu.court.gov.cn/Assets/img/list-sort-bg.png
http://wenshu.court.gov.cn/Assets/img/list-sort-desc.png
http://wenshu.court.gov.cn/MobilePage/images/cpwswApp.png
http://wenshu.court.gov.cn/Assets/img/list-download.png
http://wenshu.court.gov.cn/Assets/img/btn-expand.png
http://wenshu.court.gov.cn/Assets/js/dist/themes/default/32px.png
http://wenshu.court.gov.cn/favicon.ico
本地会有缓存，代理上也设置缓存
```

```
http://static.gridsumdissector.com/js/Clients/GWD-002808-030F33/gs.js
本地会有缓存，代理上也设置缓存
```

```
https://hm.baidu.com/hm.js?d2caefee2de09b8a6ea438d74fd98db2
本地会有缓存，代理上也设置缓存
```

```
http://www.webdissector.com/recv/gs.gif?gsver=3.7.0.14&gscmd=spv&gssrvid=GWD-002808&gsuid=59057243hx5dqe16
http://www.webdissector.com/recv/gs.gif?gsver=3.7.0.14&gscmd=hb&gssrvid=GWD-002808&gsuid=59057243hx5dqe16&gssid=t61128293vwebt212
http://recv-wd.gridsumdissector.com/gs.gif?gsver=3.7.0.14&gscmd=hb&gssrvid=GWD-002808&gsuid=59057243hx5dqe16&gssid=t61128293
http://recv-wd.gridsumdissector.com/gs.gif?gsver=3.7.0.14&gscmd=spv&gssrvid=GWD-002808&gsuid=59057243hx5dqe16&gssid=t61128293vweb
http://yhxwsjjs.court.gov.cn/gs.gif?gsver=3.7.0.14&gscmd=spv&gssrvid=GWD-002808&gsuid=59057243hx5dqe16&gssid=t61128293vwebt212&pvid=61128293ern0vz
http://yhxwsjjs.court.gov.cn/gs.gif?gsver=3.7.0.14&gscmd=hb&gssrvid=GWD-002808&gsuid=59057243hx5dqe16&gssid=t61128293vwebt
https://hm.baidu.com/hm.gif?cc=1&ck=1&cl=24-bit&ds=2560x1440&vl=1225&ep=47991117%2C1302926&et=3&ja=0&ln=zh-cn&lo=0&lt=15
https://hm.baidu.com/hm.gif?cc=1&ck=1&cl=24-bit&ds=2560x1440&vl=1225&et=0&ja=0&ln=zh-cn&lo=0&lt=1559057256&rnd=2026293003&si=
统计上报，不要走代理
```
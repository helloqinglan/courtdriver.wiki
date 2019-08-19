网上现在能找到的隧道代理都需要用户验证

但是在selenium中尝试了多种设置代理认证信息的方法都未成功，StackOverflow上也没有可用信息

所以采用折中的方法：squid代理，在代理上设置上级代理，这里可以指定认证信息

然后在Selenium就可以使用不带认证的代理

#### 注：
代理配置中限制了对API接口的访问走代理，且不做缓存；对js/css文件的访问不走代理，直接访问，且有缓存；对baidu和webdissector这两个网站访问统计则拒绝

缓存不落地，只保留在内存 (原因见下面的已知问题)

#### 已知问题
某些js缓存会出问题，导致网页加载失败，此时重启squid，将缓存清掉后即可

#### squid配置：
```
acl all src 0.0.0.0/0.0.0.0
acl wenshuajax url_regex ^http:\/\/proxy.abuyun.com\/switch-ip$|^http:\/\/wenshu.court.gov.cn\/List\/ListContent$|^http:\/\/wenshu.court.gov.cn\/List\/TreeContent$|^http:\/\/wenshu.court.gov.cn\/CreateContentJS\/CreateContentJS.aspx\?DocID=.+
acl baidu dstdomain .baidu.com
acl webdissector dstdomain .webdissector.com
acl gridsumdissector dstdomain .gridsumdissector.com

http_access deny baidu
http_access deny webdissector
http_access deny gridsumdissector
http_access allow all

always_direct deny wenshuajax
always_direct allow all

# Squid normally listens to port 3128
http_port 3128

cache_mem 450 MB
maximum_object_size_in_memory 20 MB
memory_replacement_policy lru
cache_replacement_policy lru
maximum_object_size 40 MB

cache_peer http-cla.abuyun.com parent 9030 0 no-query login=这里是认证信息

cache_dir ufs /var/spool/squid 81920 16 256
coredump_dir /var/spool/squid

minimum_expiry_time 3600 seconds
chunked_request_body_max_size 4096 KB

refresh_pattern -i \.(gif|png|jpg|jpeg|ico)$     120     90%    86400 ignore-reload override-expire override-expire ignore-no-cache ignore-no-store ignore-private
refresh_pattern -i \.(js|css)$                   10      50%    60    ignore-reload override-expire override-expire ignore-no-cache ignore-no-store ignore-private
refresh_pattern .		                         0	     20%    60
```
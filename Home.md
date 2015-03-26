
1、在任意位置建立一个dbconfig文件夹（名字实际上是可以自定义的），在dbconfig下建立一个xml文件: crawler_db.xml，内容如下：


<connectors>
<connector name="default-ds">
<property name="driver">com.mysql.jdbc.Driver</property>
<property name="url">jdbc:mysql://192.168.12.98:3306/mclaren</property>
<property name="username">root</property>
<property name="password">123456</property>
<property name="ddlAutoRun">false</property>
<property name="maxThreads">100</property>
<property name="entities">turbo.crawler.sample.AutoBrand,turbo.crawler.sample.AutoCar</property>
</connector>
</connectors>


注意：修改自己实际的数据库参数

2、在eclipse中，把dbconfig加入到classpath，如图

![](http://mmbiz.qpic.cn/mmbiz/rAqHpI7AIiayibE6EpuiaeKNA5AibVWCNJNfLfIzUGibJ8ibicG4fbV236T8ZRfAYRdQ4icqry77wSKzaSpHz95vuYYicLQ/640?wxfrom=5)
3![](http://mmbiz.qpic.cn/mmbiz/rAqHpI7AIiayibE6EpuiaeKNA5AibVWCNJNfLfIzUGibJ8ibicG4fbV236T8ZRfAYRdQ4icqry77wSKzaSpHz95vuYYicLQ/640?wxfrom=5)

运行结果如图：
![](http://mmbiz.qpic.cn/mmbiz/rAqHpI7AIiayibE6EpuiaeKNA5AibVWCNJNfpN6C5VTu5uHftkyQnyWic1TnU4TrMVIlXrfVlibvAD1hOoO6XgZSKmsw/640?wxfrom=5)

汽车品牌已经抓取就绪

![](http://mmbiz.qpic.cn/mmbiz/rAqHpI7AIiayibE6EpuiaeKNA5AibVWCNJNf2Rf1gdicAZiaAibOglGNhHF875gE0QuaYgx1iblKciaucym5ZApxqV8YBhQ/640?wxfrom=5)

查询宝马品牌下的所有汽车

![](http://mmbiz.qpic.cn/mmbiz/rAqHpI7AIiayibE6EpuiaeKNA5AibVWCNJNfbdaO2hjxMiaoNeWP4gQXZiahhZWmDpMBGla86jY2IBF4Wco51J4Q3lRw/640?wxfrom=5)

最贵的车就是这10个
![](http://mmbiz.qpic.cn/mmbiz/rAqHpI7AIiayibE6EpuiaeKNA5AibVWCNJNfDT6nNcQqU0vEDUqfvcTricNv6E0PSKC0GYPaMs6k6XorkGNdgEAcnlQ/640?wxfrom=5)
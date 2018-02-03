<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8"/><meta name="exporter-version" content="Evernote Mac 6.0.8 (451398)"/><meta name="author" content="liuhuajie086@163.com"/><meta name="created" content="2017-12-30 12:24:54 +0000"/><meta name="source" content="desktop.mac"/><meta name="updated" content="2018-02-01 08:56:50 +0000"/><title>UML类图</title></head><body>
<ul style="border: 0px; padding: 0px; font-size: 14px; list-style: disc inside; color: rgb(0, 0, 0); font-family: &quot;Microsoft YaHei&quot;, 宋体, &quot;Myriad Pro&quot;, Lato, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-style: initial; text-decoration-color: initial;">
<li style="border: 0px; padding: 0px; font-size: 14px;">依赖(Dependency)关系是类与类之间的联接。依赖关系表示一个类依赖于另一个类的定义。例如，一个人(Person)可以买车(car)和房子(House)，Person类依赖于Car类和House类的定义，因为Person类引用了Car和House。与关联不同的是，Person类里并没有Car和House类型的属性，Car和House的实例是以参量的方式传入到buy()方法中去的。<span style="border: 0px; padding: 0px; font-size: 14px;">一般而言，依赖关系在Java语言中体现为<b>局域变量、方法的形参，</b>或者对<b>静态方法</b>的调用。</span></li>
</ul>
<div style="border: 0px; padding: 0px; font-size: 14px;"><br/></div>
<ul style="border: 0px; padding: 0px; font-size: 14px; list-style: disc inside; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255);">
<li style="border: 0px; padding: 0px; font-size: 14px;"><span style="font-family: &quot;Microsoft YaHei&quot;, 宋体, &quot;Myriad Pro&quot;, Lato, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif;">关联(Association）关系是类与类之间的联接，它使一个类知道另一个类的属性和方法。<span style="border: 0px; padding: 0px; font-size: 14px;">关联可以是双向的，也可以是单向的。</span>在Java语言中，关联关系一般使用<b>成员变量</b>来实现。</span></li>
<li style="border: 0px; padding: 0px; font-size: 14px;"><span style="font-family: &quot;Microsoft YaHei&quot;, 宋体, &quot;Myriad Pro&quot;, Lato, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif;"> 聚合(Aggregation) 关系是关联关系的一种，是<span style="border: 0px; padding: 0px; font-size: 14px;">强的关联关系。聚合是整体和个体之间的关系。</span>例如，汽车类与引擎类、轮胎类，以及其它的零件类之间的关系便整体和个体的关系。与关联关系一样，聚合关系也是通过<b>实例变量（即成员变量）</b>实现的。但是<span style="color: rgb(182, 43, 50);"><b>关联关系所涉及的两个类是处在同一层次上的，而在聚合关系中，两个类是处在不平等层次上的，一个代表整体，另一个代表部分。</b></span></span></li>
</ul>
<div style="border: 0px; padding: 0px; font-size: 14px;"><br/></div>
<ul style="border: 0px; padding: 0px; font-size: 14px; list-style: disc inside; color: rgb(0, 0, 0); font-family: &quot;Microsoft YaHei&quot;, 宋体, &quot;Myriad Pro&quot;, Lato, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-style: initial; text-decoration-color: initial;">
<li style="border: 0px; padding: 0px; font-size: 14px;"> 组合(Composition) 关系是关联关系的一种，是<span style="border: 0px; padding: 0px; font-size: 14px;"><b>比聚合关系强</b>的关系。它要求普通的聚合关系中代表整体的对象负责代表部分对象的生命周期，组合关系是不能共享的。</span>代表整体的对象需要负责保持部分对象和存活，在一些情况下将负责代表部分的对象湮灭掉。代表整体的对象可以将代表部分的对象传递给另一个对象，由后者负责此对象的生命周期。换言之，<b>代表部分的对象在每一个时刻只能与一个对象发生组合关系</b>，由后者排他地负责生命周期。<b>部分和整体的生命周期一样</b>。</li>
</ul>
<div style="border: 0px; padding: 0px; font-size: 14px;"><br/></div>
<div>
<hr/></div>
<div style="border: 0px; padding: 0px; font-size: 14px;"><br/></div>
<ul>
<li style="color: rgb(0, 0, 0); font-family: &quot;PingFang SC&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px;">总纲
<div style="color: rgb(0, 0, 0); font-family: &quot;PingFang SC&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><a href="http://www.cnblogs.com/bluestorm/archive/2012/05/03/2480556.html">最常用的UML图包括：用例图、类图、序列图、状态图、活动图、组件图和部署图(转) - petercao - 博客园</a></div>
<div style="color: rgb(0, 0, 0); font-family: &quot;PingFang SC&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;"><a href="http://www.cnblogs.com/Alenliu/p/5147285.html">UML实践详细经典教程----用例图、顺序图、状态图、类图、包图、协作图 - Alen Liu - 博客园</a></div>
</li>
<li style="border: 0px; padding: 0px; font-size: 14px;">类图</li>
</ul>
<div style="border: 0px; padding: 0px; font-size: 14px;"><a href="http://blog.csdn.net/zhou1519/article/details/22434383">http://blog.csdn.net/zhou1519/article/details/22434383</a>      依赖、关联、聚合和组合及其之间区别的简单理解</div>
<div style="border: 0px; padding: 0px; font-size: 14px;"><a href="http://blog.csdn.net/duran1986/article/details/5573415">http://blog.csdn.net/duran1986/article/details/5573415</a>      UML中关系图解</div>
<div style="color: rgb(0, 0, 0); font-family: &quot;PingFang SC&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;">
<ul>
<li>组件图</li>
</ul>
</div>
<div style="color: rgb(0, 0, 0); font-family: &quot;PingFang SC&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;">
<div><a href="https://www.ibm.com/developerworks/cn/rational/rationaledge/content/feb05/bell/bell.html">UML 基础: 组件图</a></div>
<div><a href="http://www.cnblogs.com/finehappy/archive/2009/11/24/1609352.html">UML 构件图（组件图） - 冯为皓 - 博客园</a></div>
<div><a href="http://blog.csdn.net/fanxiaobin577328725/article/details/51647248">UML图详解（五）——组件图 - fanxiaobin577328725的博客 - 博客频道 - CSDN.NET</a></div>
<ul>
<li>流程图</li>
</ul>
</div>
<div style="color: rgb(0, 0, 0); font-family: &quot;PingFang SC&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial;">
<div><a href="http://www.360doc.com/content/07/0830/10/13829_704495.shtml">流程图符号及流程图的例子</a></div>
<div><a href="http://www.shenyongxiang.com/content-134260-1/">流程图</a></div>
</div>
<div style="border: 0px; padding: 0px; font-size: 14px;"><br/></div>
</body></html>
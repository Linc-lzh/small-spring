# :seedling: Spring 手撸专栏 - 易学、好写、能懂！

![](https://github.com/fuzhengwei/small-spring/blob/main/docs/assets/img/HeadDiagram.png?raw=true)

本项目思路和代码来自于开源项目 [DerekYRC/mini-spring](https://github.com/DerekYRC/mini-spring)、[code4craft/tiny-spring](https://github.com/code4craft/tiny-spring) 经过本人学习、扩展、补充，并编写文章总结经验，分享给广大读者，一起学习 Spring 源码。非常感谢开源项目贡献者，读者也可以一起学习，不同视角下的学习经验。

**开源项目及优秀书籍**；

- [DerekYRC/mini-spring](https://github.com/DerekYRC/mini-spring)
- [code4craft/tiny-spring](https://github.com/code4craft/tiny-spring)
- [《Spring源码深度解析》](https://item.jd.com/12506664.html)
- [《精通Spring 4.x —— 企业应用开发实战》](https://item.jd.com/10062905219396.html)

>

<br/>
<div align="center">
    <a href="https://bugstack.cn" style="text-decoration:none"></a>
</div>
<br/>

<div align="center">
	<a href="https://bugstack.cn/md/other/guide-to-reading.html"><img src="https://bugstack.cn/images/system/CodeGuide-Read.svg"></a>
	<a href="https://bugstack.cn/images/personal/qrcode.png"><img src="https://bugstack.cn/images/system/CodeGuide-WeiXinCode.svg"></a>
	<a href="https://bugstack.cn/md/knowledge/pdf/2021-01-26-Java%E9%9D%A2%E7%BB%8F%E6%89%8B%E5%86%8CPDF%E4%B8%8B%E8%BD%BD.html"><img src="https://bugstack.cn/images/system/CodeGuide-JavaPDF.svg"></a>
	<a href="https://mp.weixin.qq.com/s/VthCUlT8oAJqKOoq5_NzSQ"><img src="https://bugstack.cn/images/system/CodeGuide-Lottery.svg"></a>
	<a href="https://github.com/fuzhengwei/CodeGuide"><img src="https://badgen.net/github/stars/fuzhengwei/CodeGuide?icon=github&color=4ab8a1"></a>
</div>

<br/>
<div align="center">
    <table>
        <tr>
            <td align=“center">添加微信：fustack</td>
            <td align=“center">关注 </td>
        </tr>
        <tr>
     
​        </tr>
    </table>
</div>
<br/>  
     
<div align="center">
    <p align="center"><b>知识星球</b>：<a href="https://t.zsxq.com/jAi2nUf">码农会锁 👇</a></p>
   <table>
  		<tbody>
            <tr>
               <td align="center" valign="middle">
      
​              </td>       
            </tr>
  		</tbody>
	</table>
</div>

## ⛳ **目录**

- [学习说明 🍁`(学习套路&源码使用)`](https://github.com/fuzhengwei/small-spring#bookmark-%E5%AD%A6%E4%B9%A0%E8%AF%B4%E6%98%8E)
- [章节目录](https://github.com/fuzhengwei/small-spring#pencil-%E7%AB%A0%E8%8A%82%E7%9B%AE%E5%BD%95)
- [我的书籍](https://github.com/fuzhengwei/small-spring#books-%E6%88%91%E7%9A%84%E4%B9%A6%E7%B1%8D)
- [问题交流](https://github.com/fuzhengwei/small-spring#paw_prints-%E9%97%AE%E9%A2%98%E4%BA%A4%E6%B5%81)
- [参考资料](https://github.com/fuzhengwei/small-spring#tulip-%E5%8F%82%E8%80%83%E8%B5%84%E6%96%99)
- [学习打卡](https://github.com/fuzhengwei/small-spring/issues) - 👣留下你学习的足迹，进度、问题、想法、意见等等，提交[`issue`](https://github.com/fuzhengwei/small-spring/issues/new)同好交流、共同进步

## :bookmark: 学习说明

本仓库以 Spring 源码学习为目的，通过手写简化版 Spring 框架，了解 Spring 核心原理。[Go -> 详细介绍](https://mp.weixin.qq.com/s/kYio8zIG5UL-To3SV-uRmA)

在手写的过程中会简化 Spring 源码，摘取整体框架中的核心逻辑，简化代码实现过程，保留核心功能，例如：IOC、AOP、Bean生命周期、上下文、作用域、资源处理等内容实现。

[`小傅哥`](https://bugstack.cn/)，之所以开始撸Spring源码，主要就是因为在编写[《面经手册》](https://bugstack.cn/itstack/interview.html)时，涉及到的Spring源码都会写很多的文字描述、绘制冗长的流程图稿、做不少的内容铺垫，但对于新人来说想直接学习这部分内容仍是非常困难的，那么现在为了让我以及更多的伙伴能有一个学习的`抓手`，我们来一起研究研究什么是快乐星球！

---

1. 此专栏为实战编码类资料，在学习的过程中需要结合文中每个章节里，要解决的**目标**，进行的思路**设计**，带入到编码实操过程。在学习编码的同时也最好理解关于这部分内容为什么这样的实现，它用到了哪样的设计模式，采用了什么手段做了什么样的职责分离。只有通过这样的学习才能更好的理解和掌握 Spring 源码的实现过程，也能帮助你在以后的深入学习和实践应用的过程中打下一个扎实的基础。

2. 另外此专栏内容的学习上结合了[设计模式](https://item.jd.com/13218336.html)，下对应了[SpringBoot 中间件设计和开发](https://juejin.cn/book/6940996508632219689)，所以读者在学习的过程中如果遇到不理解的设计模式可以翻阅相应的资料，在学习完 Spring 后还可以结合中间件的内容进行练习。

3. **源码**：此专栏涉及到的源码已经全部整合到当前工程下，可以与章节中对应的案例源码一一匹配上。大家拿到整套工程可以直接运行，也可以把每个章节对应的源码工程单独打开运行。

4. 如果你在学习的过程中遇到什么问题，包括：不能运行、优化意见、文字错误等任何问题都可以提交issue，也可以联系作者：`小傅哥` 的微信，`fustack`

5. 在专栏的内容编写中，每一个章节都提供了清晰的设计图稿和对应的类图，所以学习过程中一定不要只是在乎代码是怎么编写的，更重要的是理解这些设计的内容是如何来的，在这个过程中不断的实现Bean生命周期的全部核心内容，如下图：


    |   Spring Bean 的生命周期   |
    | ---- |
    |   ![](https://github.com/fuzhengwei/small-spring/blob/main/docs/assets/img/Bean%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F.png?raw=true)  |

## :pencil: 章节目录

- [x] [`难度【★☆☆☆☆】第 01 章：开篇介绍，我要带你撸 Spring 啦！`](https://mp.weixin.qq.com/s/g7YdIe_FSrk-WE8nQRO3TA) 
- [x] [`难度【★☆☆☆☆】第 02 章：小试牛刀，实现一个简单的Bean容器`](https://mp.weixin.qq.com/s/fiWX6abSCiUKHAUa-HKg4A)
- [x] [`难度【★☆☆☆☆】第 03 章：初显身手，运用设计模式，实现 Bean 的定义、注册、获取`](https://mp.weixin.qq.com/s/CgvQzm8B-CvQvXdxONC-lA)
- [x] [`难度【★★☆☆☆】第 04 章：崭露头角，基于Cglib实现含构造函数的类实例化策略`](https://mp.weixin.qq.com/s/olrwapkSTQMyIGpR10ZDzA)
- [x] [`难度【★★☆☆☆】第 05 章：一鸣惊人，为Bean对象注入属性和依赖Bean的功能实现`](https://mp.weixin.qq.com/s/EKoMDpa4q8TMikRM2wBIzw)
- [x] [`难度【★★☆☆☆】第 06 章：气吞山河，设计与实现资源加载器，从Spring.xml解析和注册Bean对象`](https://mp.weixin.qq.com/s/GMcHUL7-oB7T0GWKjNC5Ng)
- [x] [`难度【★★★★☆】第 07 章：所向披靡，实现应用上下文，自动识别、资源加载、扩展机制`](https://mp.weixin.qq.com/s/sv0H1NAuO3s90HC6QpjP5g)
- [x] [`难度【★★★☆☆】第 08 章：龙行有风，向虚拟机注册钩子，实现Bean对象的初始化和销毁方法`](https://mp.weixin.qq.com/s/eQIg3Fd2oUeRLdSrRSGVPw)
- [x] [`难度【★★★☆☆】第 09 章：虎行有雨，定义标记类型Aware接口，实现感知容器对象`](https://mp.weixin.qq.com/s/KP_4IQ2MZ-Pzq80WrJpCOA)
- [x] [`难度【★★★☆☆】第 10 章：横刀跃马，关于Bean对象作用域以及FactoryBean的实现和使用`](https://mp.weixin.qq.com/s/npVKYqHVTDgYWa2Jq8PB-A)
- [x] [`难度【★★★★☆】第 11 章：更上层楼，基于观察者实现，容器事件和事件监听器`](https://mp.weixin.qq.com/s/wf5XiY4AjFETLQZxEwcCEQ)
- [x] [`难度【★★★★☆】第 12 章：炉火纯青，基于JDK和Cglib动态代理，实现AOP核心功能`](https://mp.weixin.qq.com/s/lDL14DMzaY_WzvmizDG-zw)
- [x] [`难度【★★★★★】第 13 章：行云流水，把AOP动态代理，融入到Bean的生命周期`](https://mp.weixin.qq.com/s/BFYJLNzVO8NxjmeCUzmLyg)
- [x] [`难度【★★★☆☆】第 14 章：笑傲江湖，通过注解配置和包自动扫描的方式完成Bean对象的注册`](https://mp.weixin.qq.com/s/1BWMc9sYUB9-uz2w7TZWmw)
- [x] [`难度【★★★☆☆】第 15 章：万人之敌，通过注解给属性注入配置和Bean对象`](https://mp.weixin.qq.com/s/GNLA10AimmxUSZ0VoDI_xA)



## :tulip: 参考资料

在资料整理的过程中，发现了两个非常优秀的手写 Spring 框架源码，tiny-spring、mini-spring，这两个简化版的Spring框架都实现了一个非常易懂、易学、易上手的源码教程，如果你已经有了一定的基础，那么可以直接阅读源码学习。地址：

- https://github.com/code4craft/tiny-spring
- https://github.com/DerekYRC/mini-spring

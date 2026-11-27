# 1月15日--A12、因果推断中介效应



为了帮助大家更好的进行学术研究，数量经济学精心筹备了系列公开课！本期系列公开课包括但不限于AI+Stata+Python+R 前沿，聚焦AI-Stata-Python-R工具，涵盖AI大模型、交叠DID前沿、面板数据图形实现、机器学习因果推断检验、机器学习学术应用、Python与R因果推断应用等前沿主题！

数量经济学微信公众号曾预告了此次系列公开课，详见[数量经济学--AI-Stata-Python-R前沿系列公开课--本周免费直播](https://mp.weixin.qq.com/s?__biz=MjM5NTM4NjU2OA==&mid=2650766207&idx=1&sn=55b89808fc8b8caeca5f3e29f9b08597&scene=21#wechat_redirect)

![[庆祝]](https://res.wx.qq.com/mmbizappmsg/zh_CN/images/pic/pic_blank.gif)目前课程已于2025 年 11 月 27 日19:30开启，并按照前期预告，举办了前面10场公开课，本周将继续最后两场公开课。![[加油]](https://res.wx.qq.com/mmbizappmsg/zh_CN/images/pic/pic_blank.gif)

👉A11、因果推断中介效应

本次直播主要围绕中介效应基本理论及Stata操作展开，课程内容如下：

引言

简单中介效应模型

中介效应检验流程

中介效应操作建议

参考资料

[7月11日直播回顾--2025中介效应前沿应用专题](https://mp.weixin.qq.com/s?__biz=MjM5NTM4NjU2OA==&mid=2650764639&idx=2&sn=a1d70cca758a19ba3491d3aa734f3d3b&scene=21#wechat_redirect)

[Stata：面板数据中介效应分析](https://mp.weixin.qq.com/s?__biz=MjM5NTM4NjU2OA==&mid=2650764451&idx=1&sn=76113ddbffac4a89b37cc9620f855cd7&scene=21#wechat_redirect)

[中介效应论文+应用+8大命令资源推荐](https://mp.weixin.qq.com/s?__biz=MjM5NTM4NjU2OA==&mid=2650764208&idx=1&sn=9bb1e69d52efed65b54344073bc5a427&scene=21#wechat_redirect)

[13大中介效应检验方法命令大全（sobel检验+sgmediation2+面板中介+med4way+khb等）](https://mp.weixin.qq.com/s?__biz=MjM5NTM4NjU2OA==&mid=2650764746&idx=1&sn=9e2be837e27a6030f45a05c920b46949&scene=21#wechat_redirect)



[1月24日开课--原理+操作+论文+前沿+AI，2026年Stata寒假班](https://mp.weixin.qq.com/s?__biz=MjM5NTM4NjU2OA==&mid=2650767116&idx=2&sn=ec2eb88ef244292a9ba8a9c017fe260c&scene=21#wechat_redirect)

&emsp;

---


&emsp;

## 🌈❤️最新Stata课程--2017-2026年，数量经济学Stata课程已开设10年，10年Stata经典课程报名中！

![](https://stata101.oss-cn-chengdu.aliyuncs.com/fig-metrics/Stata%E8%AF%BE%E7%A8%8B%E5%AE%A3%E4%BC%A0%E5%9B%BE%E7%89%87.png)



> 来源：数量经济学微信公众号（计量经济学服务中心）
>
> 数量经济学 &emsp; [计量经济网](https://www.aistata.cn/)  || [AI 工具导航](https://www.aistata.cn/AITools/) || [2017-2026年，10年Stata经典课程](https://www.aistata.cn/)  || [DID专题知识库](https://www.aistata.cn/blogs/DID2023.html)  || [AI 知识库](https://www.aistata.cn/2025AI.html)

> ### [计量经济网](https://www.aistata.cn/)
>
> 10年间，计量经济网依托于微信公众平台等累积了计量经济学及Eviews、Stata、SPSS、Matlab、Geoda、Python、ArcGIS、R等相关方法及软件操作的优质资源，旨在为大家分享经管人文社科等领域的相关知识，希望能帮助读者更好的学习计量。



# 引言

数量经济学微信公众号从2023年3月开始公开课至今，已进行过多期免费公开分享（直播分享截图等详见视频号动态等）。

最近一次，于2025年11月–2026年1月推出的系列公开课，从理论知识与实践操作两方面展示当前AI大模型+机器学习与因果推断前沿方法与应用动态，内容丰富且可操作性强，包括但不限于AI+Stata+Python+R 前沿。



2025年11月–2026年1月系列公开课聚焦AI-Stata-Python-R等工具，涵盖AI大模型、交叠DID前沿、面板数据图形实现、机器学习因果推断检验、机器学习学术应用、Python与R因果推断应用等前沿主题！目前已经成功举办，具体安排如下：

- AI大模型在机器学习全流程中应用
- 现代DID专题/高级DID
- Lasso机器学习因果推断检验
- 空间DID专题
- 异质性DID专题
- 交叠DID国内新趋势、新进展
- AI大模型赋能DID学术应用
- Stata-Python-R--因果推断方法的图形实现
- Python机器学习因果推断
- 交叠DID国内新操作、新应用
- 因果推断R应用
- 因果推断中介效应

上述12期公开课，全部集中在周二/周四（每一期相关回顾等，可以查看[数量经济学--公开课](https://mp.weixin.qq.com/mp/appmsgalbum?__biz=MjM5NTM4NjU2OA==&action=getalbum&album_id=4325410499996155913&scene=21#wechat_redirect)回顾）。

![](https://stata101.oss-cn-chengdu.aliyuncs.com/fig-metrics/20260614190215631.png)

![](https://stata101.oss-cn-chengdu.aliyuncs.com/fig-metrics/20260614190245247.png)

2025年11月–2026年1月系列公开课，介绍并引入了很多前沿软件工具。



---


## 🎓 计量经济网

- 10年间，计量经济网依托于微信公众平台等累积了计量经济学及Eviews、Stata、SPSS、Matlab、Geoda、Python、ArcGIS、R等相关方法及软件操作的优质资源，旨在为大家分享经管人文社科等领域的相关知识，希望能帮助读者更好的学习计量。
- 📚 [计量经济网主页](https://www.aistata.cn) — 计量学术科研服务平台
- 🔧 [AI 工具导航](https://www.aistata.cn/AITools/) — AI 工具集合，助你效率翻倍
- 📈 [高级计量及Stata应用课程](https://www.aistata.cn/AITools/) — 2017-2026年，10年Stata经典课程

---



## 💡 温馨提示

> 更多资源，欢迎关注数量经济学微信公众号、计量经济网

---



## 📧 联系我们

如有疑问或建议，欢迎通过 [计量经济网](https://www.aistata.cn) 与我们取得联系。

---

⭐ 如果对你有帮助，请给本仓库一个 Star！



![](https://stata101.oss-cn-chengdu.aliyuncs.com/fig-metrics/souyisou.png)

![](https://stata101.oss-cn-chengdu.aliyuncs.com/fig-metrics/qrcode.jpg)


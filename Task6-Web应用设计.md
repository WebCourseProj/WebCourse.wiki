## 功能设计
对于功能模块，我们将其分为学生系统和管理员系统：

 ![](http://m.qpic.cn/psc?/V52lgh6r29H1jF3UCqOm3v3MtZ2rAGLT/TmEUgtj9EK6.7V8ajmQrEE8zFa*qgtakZ4JTEJLSaBkKZWM*gM4DoGL.tI6Lwy5ka8PXtxRnrOZqGkn2drnyUnzeAg9qS5EFAjzwyKGT2ag!/b&bo=tAICAgAAAAADF4Q!&rf=viewer_4)
### 学生系统：
 
1.1 用户功能模块：学生系统其他功能的前提，包含基本的用户注册、用户登录、账户信息修改功能。用户第一次使用前需要先进行注册（西电统一身份认证）；输入账号密码进行登录后才可以使用考试功能和个人中心功能。登录后可以在个人账号信息页面修改个人信息。

![](http://m.qpic.cn/psc?/V52lgh6r29H1jF3UCqOm3v3MtZ2rAGLT/TmEUgtj9EK6.7V8ajmQrELLp7kdBh9MEJCfKKqC4H2oTppl7zCkfkkYmlZKp6nIsb4CfJvdLwkmqefb6wJ*qDK60CwlmniTTzIRdhu4CQDM!/b&bo=DQP7AAAAAAADF8c!&rf=viewer_4)

1.2 考试模块：学生系统的核心功能，学生可以在试卷中心查看所有可以作答的试卷；选择答题后再答题页面进行答题；学生也可以随时在个人页面查看自己的考试记录。

 ![](http://m.qpic.cn/psc?/V52lgh6r29H1jF3UCqOm3v3MtZ2rAGLT/TmEUgtj9EK6.7V8ajmQrEBNffUMAqNSyLla1C.XCNkKmbG1mJ4Z*SxSULyx0TbKf*U1R8Wim2nmgC54rAJn*qxazn0AywZhefIAPVTCg2w4!/b&bo=BQTTAAAAAAADF.A!&rf=viewer_4)

1.3 个人中心：学生可以在此查看自己曾经的错题，也可以在此查看教师发布的任务和消息。

 ![](http://m.qpic.cn/psc?/V52lgh6r29H1jF3UCqOm3v3MtZ2rAGLT/TmEUgtj9EK6.7V8ajmQrEBzIYW2TtVUhvlnzm3ph74fld.7QRrZFkjTfU8bzxgKE1pOh*77HyTtNPlzuo9TKzZKSEYYwcaYiJii8u9FFnU0!/b&bo=zAK1AAAAAAADF0k!&rf=viewer_4)


### 管理员（教师）系统：
  ![](http://m.qpic.cn/psc?/V52lgh6r29H1jF3UCqOm3v3MtZ2rAGLT/TmEUgtj9EK6.7V8ajmQrEMymQ4MAdIX6s8NJ8I89hyozG4IC5V5beX3igP*kNDuYflh1TmHO2vflgBFHYE3gDYY6jZil3WcpjZ7M6nJ3WQs!/b&bo=jQIAAgAAAAADF78!&rf=viewer_4)

2.1 管理员功能模块：除了基本的注册和登录以外，管理员模块还具有用户管理功能，能够让管理员对学生账户进行管理

![](http://m.qpic.cn/psc?/V52lgh6r29H1jF3UCqOm3v3MtZ2rAGLT/TmEUgtj9EK6.7V8ajmQrELvlOSZlfU9FMElfqPLAzf.LOGE7PhwPdqqsvtaj.HessQFJsUG*cm9ar87VQ8Bd*rhXWBAR.4Br1vqlzGyNHYg!/b&bo=8wL.AAAAAAADFz0!&rf=viewer_4)

2.2 教育管理模块：教师可以进行试卷发布、任务发布和成绩管理

 ![](http://m.qpic.cn/psc?/V52lgh6r29H1jF3UCqOm3v3MtZ2rAGLT/TmEUgtj9EK6.7V8ajmQrEBXGObxzPxUsAOT28.uWUTkLRhU6PU7pkPqamVBbjfJZLaXDH6KTjVAQmK87lR*zmLlRmtKcEqFjjSUaW.52EA8!/b&bo=qALVAAAAAAADF00!&rf=viewer_4)

2.3 个人中心：教师可以收到系统发送的学生交卷等消息，以及在日志中心查看操作记录

 ![](http://m.qpic.cn/psc?/V52lgh6r29H1jF3UCqOm3v3MtZ2rAGLT/TmEUgtj9EK6.7V8ajmQrELFP4LbtGt66Zh9AcFu9QJppqFFAKr4DPFII0F2SgE*RopbAtVWTQpLos0jFSZBcGC1L5p0CV6hBd.hYqWZugfs!/b&bo=swKYAAAAAAADFxs!&rf=viewer_4)

## 内容设计

总体构架蓝图：

![](http://m.qpic.cn/psc?/V52lgh6r29H1jF3UCqOm3v3MtZ2rAGLT/TmEUgtj9EK6.7V8ajmQrEBWb.3dKl2PpwGc4DsSFXNxNaihC0j7fs9unsUKGbo*98rsJ86k*uhPFGReGHk9Wj8dqBbL7hHjYhcYIKt5kQ28!/b&bo=LwUIAwAAAAADFxM!&rf=viewer_4)
![](http://m.qpic.cn/psc?/V52lgh6r29H1jF3UCqOm3v3MtZ2rAGLT/TmEUgtj9EK6.7V8ajmQrEESbimQLxEG0doPH2yJ6.LMCKjOpN91k7O5Q1XqVJqIARIHgvRucawzkqZ025CDJ*O3UsGo6D9VYsz.0ZqjG3Us!/b&bo=gAU1AwAAAAADF4E!&rf=viewer_4)

1、组织系统 　

在组织方式上采用了层次结构和网络结构，具体如下：

　（1）层次结构： 在网站的首页，对各种试卷进行了详细的分类，包括固定试卷、时段试卷、班级试卷等。在每类试卷下会包括多个相关类似的单独试卷。在智能训练内，对各种试卷做了更加详细的划分，用户可通过学科、单选、多选、判断的分值比例进行调整来生成试卷。管理者界面内可通过侧边栏的选项进行不同功能的实现。这几种内容采用的是模糊性组织体系，主要是按主题。

　（2）总体采用的是层次结构：首页下展示logo、登录/注册按钮、任务中心、试卷分类等。在每一种栏目下点击，会产生与该栏目相关的内容。 

## 展示设计
![](http://m.qpic.cn/psc?/V52lgh6r29H1jF3UCqOm3v3MtZ2rAGLT/TmEUgtj9EK6.7V8ajmQrENLGXks*OfvuQJi9MdrtrHjrFahYvmcWf0k6n8jqnEhvBD1KFt8KS6LAQN3juOL2RbCtveG9frXxNrRcZNhBju4!/b&bo=yAPoAgAAAAADFxM!&rf=viewer_4)
![](http://m.qpic.cn/psc?/V52lgh6r29H1jF3UCqOm3v3MtZ2rAGLT/TmEUgtj9EK6.7V8ajmQrELQ7v2un7xXhRn.M6YJADrRcwyRWic3oRO3gPXjpLvZgg8A0uOELfTfiHKoaB7Uzvay00x15vgowM4b4WJBIzWQ!/b&bo=nwR8AgAAAAADJ.c!&rf=viewer_4)
![](http://m.qpic.cn/psc?/V52lgh6r29H1jF3UCqOm3v3MtZ2rAGLT/TmEUgtj9EK6.7V8ajmQrED.R*tkFlNSMkQ2o3cznv0eJRMBMzz7MblERz1T.NIsHqirQPuGBTM2D7SnQtrqq4QCmF1esQ398OTJ4Ws*eh54!/b&bo=2QPuAgAAAAADFwQ!&rf=viewer_4)

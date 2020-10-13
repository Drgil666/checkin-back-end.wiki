此项目为基于人脸识别的微信小程序的后端项目文件
## 功能列表（加粗部分为已完成）
* **实现用户的创建、更新相关信息、获取用户信息**
* **实现班级创建、更新相关信息、获取班级详细信息**
* **实现将学生添加进班级、通过学生查找其课程、通过课程查找学生、统计某一门课的签到次数**
* 生成签到用二维码（技术问题已解决，计划在未来的迭代中实现）
* 实现用户照片的存储（MongoDB已搭建完成，计划在未来的迭代中实现）
* 实现签到排行榜多字段排序（分页插件PageHelper已配置完成，计划在未来的迭代中实现）
## 本地使用方法
打开application.properties文件，将以下参数进行修改：
```
# spring基本配置
spring.application.name=ZJGSU_CHECKIN
# MySQL数据库配置
spring.datasource.url=mysql数据库的名称
spring.datasource.username=账户名
spring.datasource.password=密码
# Mongodb数据库配置
spring.data.mongodb.uri=MongoDB数据库名称
# mybatis 驼峰转换
mybatis.configuration.map-underscore-to-camel-case=true
# mybatis xml
mybatis.mapper-locations=classpath*:META-INF/mybatis/*.xml
# mybatis分页+排序
pagehelper.helperDialect=mysql
pagehelper.reasonable=true
pagehelper.supportMethodsArguments=true
pagehelper.params=count=countSql
```



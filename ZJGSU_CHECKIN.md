此项目为基于人脸识别的微信小程序的后端项目文件
## 功能列表（加粗部分为已完成）
* **实现用户的创建、更新相关信息、获取用户信息**
* **实现学生查看已参加的签到、参与签到**
* **实现教师查看已发起的签到、发起签到、**实时跟踪签到
* **教师生成签到用二维码**
* **实现用户照片的存储(采用Base64)**
* 实现签到排行榜多字段排序（由于需求发生变动，暂缓）
* 实现签到情况的导出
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



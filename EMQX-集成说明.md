## 配置认证(必要的)
### 内置数据库认证
为了其他后端服务使用 EMQX。
在 EMQX 的 web 后台中“访问控制--客户端认证” 增加内置数据库认证，添加 tio 等服务的认证用户名和密码。
![image.png](https://cdn.nlark.com/yuque/0/2023/png/27573633/1688973040624-dffb33fb-081c-42f6-89b1-61d4a935fab9.png#averageHue=%231b2027&clientId=ue332236c-3d7a-4&from=paste&height=592&id=u4f3ca7f4&originHeight=1184&originWidth=2790&originalType=binary&ratio=2&rotation=0&showTitle=false&size=198117&status=done&style=none&taskId=u9c81f60f-5856-4f30-83bc-07fa0db2e37&title=&width=1395)
（如上图所示：创建内置数据库方式的认证）
![image.png](https://cdn.nlark.com/yuque/0/2023/png/27573633/1688973089482-ebdb8293-2488-4efe-bfe9-9a04a558936e.png#averageHue=%231b1f25&clientId=ue332236c-3d7a-4&from=paste&height=610&id=ud0c4000e&originHeight=1220&originWidth=2760&originalType=binary&ratio=2&rotation=0&showTitle=false&size=178060&status=done&style=none&taskId=u443ad72c-ef71-4796-9212-023af2520eb&title=&width=1380)
（可在用户管理，为你所需要连接Emqx的服务创建用户名和密码）
### 设备认证
为了设备通过认证安全的连接 EMQX ，需要在 EMQX 的web 后台 “访问控制--客户端认证” 增加 MySQL 认证，如下图配置。

其中的 SQL 为
```sql
SELECT auth_value as password_hash FROM thing where id = ${username} LIMIT 1
```

![image.png](https://cdn.nlark.com/yuque/0/2023/png/27573633/1688973397244-ea5b3696-0620-4e35-b8e1-e3055896c9e4.png#averageHue=%231c2028&clientId=uc481ad60-3505-4&from=paste&height=723&id=u93da7019&originHeight=1446&originWidth=2778&originalType=binary&ratio=2&rotation=0&showTitle=false&size=190346&status=done&style=none&taskId=u108fd0e3-8da0-4145-a38d-af02178c35c&title=&width=1389)

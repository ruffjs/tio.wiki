## tio 定位

定位上，tio 介于物联网平台和消息中间件（如 MQTT Broker）之间。   
核心是使用物模型和一些抽象（shadow、direct-method、job等）让业务系统和设备对接变得简便，提高效率。    

如果你使用 MQTT Broker 这样的消息中间件时，常常遇到还需要自己抽象设备和业务系统的交互模型，那 tio 合适你。      
如果你要做一个物联网平台（比如有数据托管、告警规则、组态、大屏等），那 tio 可以作为平台的下一层。    


## 文档目录

- [系统设计说明](https://github.com/ruffjs/tio/wiki/%E8%AE%BE%E8%AE%A1%E8%AF%B4%E6%98%8E)
- [Job 设计说明](https://github.com/ruffjs/tio/wiki/tio-job-%E8%AE%BE%E8%AE%A1%E8%AF%B4%E6%98%8E)
- [接口文档](https://ruffjs.github.io/tio/) —— 该文档不支持直接点击调用接口。若要直接调用接口调试，可在运行 tio 后，访问 [http://127.0.0.1:9000/docs](http://127.0.0.1:9000/docs) 看到同样的文档。 
- [调试管理工具](https://github.com/ruffjs/tio/wiki/%E8%B0%83%E8%AF%95%E5%B7%A5%E5%85%B7-(play-ground)) —— 提供设备查询、MQTT client、Shadow 和 设备方法的快捷调试等
- [Demo](https://github.com/ruffjs/tio/tree/main/demos/light) —— 比较完整的设备侧和服务端的代码示例
- [EMQX 集成说明](https://github.com/ruffjs/tio/wiki/EMQX-%E9%9B%86%E6%88%90%E8%AF%B4%E6%98%8E)

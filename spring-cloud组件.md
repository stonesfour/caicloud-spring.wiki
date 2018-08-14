1.基于compass(10.60.11.1)平台应用分区划分为：
spring cloud 组件部署
基础服务：
    注册中心Eureka（集群部署），访问： http://10.60.11.1:32557/ 或http://10.60.11.1:31875/
    全链路监控zipkin，访问： http://10.60.11.1:32500
    断路器监控hystrix dashboard，访问：http://10.60.11.1:30746/hystrix
    聚合应用hystrix，服务turbine，访问：http://10.60.11.1:31008/turbine.stream
    网关路由zuul，访问：http://10.60.11.1:32076/user.zuul/getUser/1.  注：对provider-user 路由
业务服务：
1.服务提供者 caicloud-provider-user，访问：http://10.60.11.1:31871
     服务：
         /actuator/hystrix.stream
         /getUser/{id} 单个ID，用户信息；
         /get-all      获取用户列表；
         /           提交用户信息；
    
2.服务消费者 caicloud-consumer-movie，访问：http://10.60.11.1:31871
	服务：
           /user/{id}      单个用户信息；
           /user/info/{id} 单个用户信息；
           /sleep/{times}  访问延迟 ；

    

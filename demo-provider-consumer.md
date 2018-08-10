基于compass(10.60.11.1)平台在test分区：
业务服务：
     服务提供者(demo-provider),访问：http://10.60.11.1:32329
	接口：
	@GetMapping("/random/{num}") 	public String health(@PathVariable("num") Integer num)
	@GetMapping("/health/{name}")
	public String health(@PathVariable("name") String name)
     服务消费者(demo-consumer),访问：http://10.60.11.1:32657
	接口： 	
           @GetMapping("/health/{name}") 	
           public String health(@PathVariable("name") String name){     		
             return "health: "+name; 	
           } 
	
           @GetMapping("/demo-hello/{name}") 	
           public String findById(@PathVariable String name) {    		
            return this.restTemplate.getForObject("http://demo-provider:8088/health/调用demo-hello，本			             地传递参数：+" + 				name, String.class); 	
} 
	
           @GetMapping("/demo-hello/{num}}") 	
           public String findById(@PathVariable Integer num, @PathVariable String desc) {  
   		return desc + this.restTemplate.getForObject("http://demo-provider:8088/random/" + num, 				String.class); 	
}

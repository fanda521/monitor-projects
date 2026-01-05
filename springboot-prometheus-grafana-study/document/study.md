### 一，默认的基础版

#### 1.pom引入对应的jar

```
		<dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
        <dependency>
            <groupId>io.micrometer</groupId>
            <artifactId>micrometer-registry-prometheus</artifactId>
            <version>1.9.16</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>


    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
```

#### 2.启动类添加Bean

```
@Bean
MeterRegistryCustomizer<MeterRegistry> configurer(@Value("${spring.application.name}") String applicationName){
    return registry -> registry.config().commonTags("application", applicationName);
}
```

#### 3.启动程序测试

```
http://127.0.0.1:8088/actuator/prometheus
```

![1767606315313](R:\repository\Git-Project\my-project\my-project\monitor-projects\springboot-prometheus-grafana-study\document\assets\1767606315313.png)



### 二.promethus

#### 1.下载安装

```
https://www.hxstrive.com/subject/prometheus/2748.htm
上面是别人的教程，教程里有可以直接用的下载链,普通的不太行，需要翻墙
```

#### 2.解压后修改配置文件yml

```
S:\Professions\prometheus\soft\prometheus-2.45.4.windows-amd64
prometheus.yml
```

![1767608579983](R:\repository\Git-Project\my-project\my-project\monitor-projects\springboot-prometheus-grafana-study\document\assets\1767608579983.png)



#### 3.启动服务观察效果

```
点击
prometheus.exe
```

![1767608709073](R:\repository\Git-Project\my-project\my-project\monitor-projects\springboot-prometheus-grafana-study\document\assets\1767608709073.png)



#### 4.访问地址

```
http://localhost:9090/
```

![1767608972748](R:\repository\Git-Project\my-project\my-project\monitor-projects\springboot-prometheus-grafana-study\document\assets\1767608972748.png)



### 三.grafana

#### 1.下载安装

```
https://grafana.com/grafana/download?pg=graf&plcmt=deploy-box-1&platform=windows
```

#### 2.启动

![1767609299415](R:\repository\Git-Project\my-project\my-project\monitor-projects\springboot-prometheus-grafana-study\document\assets\1767609299415.png)



#### 3.访问

```
http://localhost:3000/

默认账号密码
admin/admin
然后立马提示修改新密码
jeffrey/jeffrey
```

![1767609400811](R:\repository\Git-Project\my-project\my-project\monitor-projects\springboot-prometheus-grafana-study\document\assets\1767609400811.png)



![1767609549658](R:\repository\Git-Project\my-project\my-project\monitor-projects\springboot-prometheus-grafana-study\document\assets\1767609549658.png)
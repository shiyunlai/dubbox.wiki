Welcome to the dubbox wiki!（ forked from yjmyzz/dubbox, the version 2.8.4a ）

dubbox 2.8.4a是 yimyzz 对当当dubbox－2.8.3做了一些升级，详解： [dubbox升级spring到4.x及添加log4j2支持](http://www.cnblogs.com/yjmyzz/p/update-dubbo-to-spring-4-and-add-log4j2-support.html)

其中升级内容包括：
1、把dubbox依赖的spring从3.x升级成最新版的4.x；
2、升级dubbo支持的第三方日志组件log4j2；
3、升级dubbo依赖的zkclient，优化日志组件（yjmyzz：蛋疼的是依赖的zkclient，这个项目太不讲究了，里面N多代码硬编码写死依赖log4j，于是把这个项目也改了下，全部改成依赖slf4j了，方便以后更换其它兼容slf4j-api的日志组件）详解： [zkclient 0.8.1](https://github.com/shiyunlai/zkclient)；

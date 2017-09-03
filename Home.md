
## 代码基于https://github.com/jcoleman/tomcat-redis-session-manager 这位大神
扩展了序列化的模块,支持自定义序列化,并支持,session业务前缀



配置和https://github.com/jcoleman/tomcat-redis-session-manager基本完全一样,放入session对象的对象需要实现序列化接口
支持jedis 2.9 redis3.2


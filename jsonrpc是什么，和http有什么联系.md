## 既然有http 请求，为什么还要用rpc调用？


这个问题其实是有理解误区的，首先 http 和 rpc 并不是一个并行概念。

因此我理解的你想问的问题应该是：为什么要使用自定义 tcp 协议的 rpc 做后端进程通信？

https://www.zhihu.com/question/41609070?sort=created


HTTP 就是一种 RPC，你通过一定的方法去调用 HTTP 服务器上的某个 procedure，执行完以后把结果返回给你。


有的时候我们嫌标准 HTTP 太慢/太复杂/不适合特定场景，那么就自己发明一个新的。

可以用jsonrpc调用的都可以用http请求调用。
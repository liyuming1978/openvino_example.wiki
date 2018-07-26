目前里面就是一个facedemo
这个演示了怎么直接添加openvino在windows工程里面 (当然你也可以用cmake , 你可以参考benchmark)

里面的检测api也比较好用. 比Ubuntu那个api又优化了一下. 
注意: openvino需要把编码方式改成单字节的, (一般情况下windows创建的工程, 编码方式是 unicode的)
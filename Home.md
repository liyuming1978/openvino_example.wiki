Welcome to the openvino_example wiki!
这页写一些正在进行的工作:
1. 超分辨率 fsrcnn-s在openvino的应用, 目前的想法是每个电影对应一个模型, 超分辨率的计算量大的惊人(主要是图像尺寸太大), 模型都是很小的, 目前这个模型只有17k...  如此小的模型, 泛化性我觉得强不到哪去. 所以一个电影对应一个模型比较好, 目前正在训练, 后期还有custom-kernel来实现从解码的buffer中zero-copy获取数据, 以及直接把计算出来的数据 render到屏幕

2. 类似JRE的东东: 目前openvino加载dll 路径很随意, 我觉得应该把各个版本的openvino给固定路径 , 形成类似jre一样的环境, 这样每个应用就不用包含openvino的dll(so)了. 苦恼的问题是现在openvino是需要注册下载的, 我这样拔出运行库, 会不会被告啊...
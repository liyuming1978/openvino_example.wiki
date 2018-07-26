目前模型里面包含了一些我自己训练的模型
1. face --  caffe训练的mobilenet-ssd 300*300的人脸模型. 但是实际上在一些精度和检测尺寸要求不高的场景下, 传统cv做出来的速度更快
2. landmark -- caffe训练的mobilenetv1 模型, 在openvino上mobilenet模型有个问题, 因为openvino内对每个group都要创建内存, 所以mobilenet这种在openvino启动很慢! (而clcaffe反而不错). 精度要求不高的情况下, 推荐用sequeezenet来替换mobilenet
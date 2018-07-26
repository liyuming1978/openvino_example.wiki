1. 首先使用create_msvc_solution.bat 创建windows的编译工程 (编译cmake系统是仿照openvino的samples写的, linux编译类似)

2. 编译好之后, 所有的文件在bin内. 修改configure.txt 测试你需要的网络, 这里已经包含了大部分网络.  注意只需要xml文件就可以了. bin文件会自动生成 (反正只是测速度, 全0的bin文件就可以了)

3. 开始测试, 会输出到屏幕 , 并保存在result文件夹内

--- 有关xml文件的生成, 需要完整的caffe, tensorflow..模型来转换, 这点不太方便. 比如caffe, 目前暂时只能自己写一个save来用prototxt产生一个全0的caffemodel, 然后用openvino的模型优化器转换成xml和bin文件 (bin文件在benchmark里面可以丢弃, 会自动产生)
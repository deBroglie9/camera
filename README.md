# camera
### 奥比中光相机的使用：

**环境搭建：**

相机需要在系统中通过串口通信，可通过命令行 ```lsusb``` 查看，若用虚拟机等调试，需要先将设备连接到虚拟机，

参考 https://www.cnblogs.com/likkoliu/p/18157046

需要配置opencv：```sudo apt install libopencv-dev```

并在cmake文件下链接

**cmake项目：**

https://www.cnblogs.com/fang-d/articles/OrbbecSDK_Image_Reading.html

下载OrbbecSDK,目前使用，将
include和lib由OrbbecSDK_v2.6.3_202512231427_4e448f9_linux_arm64.zip（主板为arm架构，虚拟机使用OrbbecSDK_v2.7.6_202602021228_d712cda_linux_x86_64）得到，内容放入项目的lib下，
utils由OrbbecSDK_v2得到同样放在lib，结构示意：.
``` 
├── CMakeLists.txt
├── build
├── lib
│   └── orbbecsdk
│       ├── include
│       └── lib
└       └── utils
└── src
    └── main.cpp
```
    
cmakelists相应修改

**显示：**
使用Mobaxterm的x11进行图像回传显示

参考 https://zhuanlan.zhihu.com/p/647850471 可以显示xclock即可运行程序


**存储：**
参考 https://github.com/orbbec/OrbbecSDK/blob/e48852213abec5591c616aeed66c54d253f601bc/examples/cpp/Sample-SaveToDisk/SaveToDisk.cpp 可以以cV::mat格式存储并imwrite保存图片
# camera
### 奥比中光相机的使用：

**环境搭建：**

相机需要在系统中通过串口通信，可通过命令行 ```lsusb``` 查看，若用虚拟机等调试，需要先将设备连接到虚拟机，

参考 https://www.cnblogs.com/likkoliu/p/18157046

需要配置opencv：```sudo apt install libopencv-dev```

并在cmake文件下链接

**cmake项目：**

https://www.cnblogs.com/fang-d/articles/OrbbecSDK_Image_Reading.html

下载OrbbecSDK,目前使用OrbbecSDK_v2.7.6_202602021228_d712cda_linux_x86_64，将include和lib的内容放入项目的lib下，utils由OrbbecSDK_v2得到，结构示意：.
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

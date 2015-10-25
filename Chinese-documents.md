# 摘要

    本文主要介绍协议数据包的构成，通讯过程中数据成员的定义。

# 正文

## 〇、名词解释
命令：控制指令，用于操作硬件层设备，比如控制开关打开或关闭
事件：
数据：
子设备：sub device，通常指(但不仅限)硬件层的控制器，也可以指软件虚拟的硬件层设备。
网关： gateway，通常指接入设备，用于接入internet。
服务器： 特指云端服务器。
载荷： Payload，指数据包中待传输的那部分真正有用的信息

## 一、协议介绍
协议包含"MQTT协议"和"二进制协议"，其中MQTT协议是现阶段最合适物联网的协议方案，它并不是不可替代的。
二进制协议是为了统一具体信息传输的格式，包含了最基本的信息内容，不牵涉通信可靠性的内容，即使未来MQTT协议被更好的协议替代，二进制协议所规定的内容仍然会继续沿用。  
* MQTT协议可以在低带宽和不稳定的网络条件下保证通信的稳定。
MQTT协议的细节请参照[MQTT官方协议](xxxx)，我们仅需要关注MQTT的两个概念：clientID和Topic。  
* 二进制协议包含在MQTT数据包的载荷(payload)中

## 二、协议分层
如下图所示，协议可分为3层
![](http://www.pandocloud.com/img/index_21.jpg)
### 1. 应用层


### 2. 接入层

接入层分为云服务器和接入设备，其中接入设备的形态不一，可以是wifi、3G等，主要负责连接internet将数据包转发至云端服务器。
### 3. 硬件层
硬件层负责将传感器的信息传递至接入层的接入设备，数据传递的方式有串口、SPI、USB、蓝牙等。

## 三、datapath
* 上行: 硬件层将传感器产生的信息，以协议规定的格式封装之后，传递给接入设备；
        接入设备根据协议规定，将硬件层的数据包进行二次封装之后，发送给云端服务器。
* 下行: 云端服务器将命令等信息，封装之后，发送至接入设备；
        接入设备将该数据包进行二次封装，发送给硬件层，硬件从收到的数据包中解析出参数及命令，然后执行相应的操作。

  简单的表示如下  
硬件层  <-->  接入设备  <-->  云端服务器  
从datapath可以看出来，硬件层与云端服务器是无法直接进行通信的，必须通过接入设备中转。  
这很好理解，因为一般的控制器没有接口连接互联网，只能通过ESP8266、RT5350、3G模块等具备接入互联网能力的设备进行中转。


  这里要指出一点，接入设备与硬件层的设备，可以分别是两个实体设备，也可以只有一个实体设备，接入设备和硬件层的软件都在该设备上运行。例如：  
  * ESP8266作为接入设备，STM32作为硬件层设备，两者之间通过串口进行通信；
  * ESP8266作为接入设备，同时自己又充当一个硬件层设备，通过GPIO控制外围接口(GPIO等)； 
  * 选择3G模块作为接入internet的通道时，由于3G模块上无法运行自己的软件，只能通过AT指令进行通信。此时选择STM32作为硬件层设备，同时需要在上面运行接入设备的软件。  

## 四、 协议数据包结构
不论数据包在哪一层，承载信息的数据包均分为"包头(header)"和"载荷(Payload)"两部分。  
*  接入设备-服务器之间的数据包，结构入下图所示  
-------------------    待插图       ---------------------

 
* 终端-子设备之间的数据包，结构入下图所示  
-------------------    待插图       --------------------- 

—————————————————————— 以下还需整理  ———————————————————————
2. 数据结构
    
    这部分主要描述mqtt的payload组成，及子设备数据包的结构。mqtt的包头部分，详见MQTT协议文档，此处只介绍我们在包头中添加的内容  
    * mqtt头部中pando协议的定义字段

        ```
1、 使用device id的16进制转换成字符串作为mqtt connect的client id，用于告知服务器哪个设备上线了，
如id为0xA01，则client id为“A01”，前面不补0 
2、 数据包中不再携带device_id，因为connect确定了tcp连接与device_id之间的唯一对应关系。payload_type表示数据包类型，
在mqtt的可变字段topic中表述，采用"payload_type"表示，可取值“c”， “d”， “e”，不包含引号。  
    用事件举例"e", e表示event。
        ```
    * mqtt payload组成  
c库为了在代码逻辑上与二进制协议保持基本一致，将mqtt的payload分为两部分, mqtt_bin_header及剩余的payload.  
其他语言可以不用理会这种分解方式，将图中的payload看成一个整体即可 
        ```
        struct mqtt_bin_header
        {
            uint8 flags;         /* 标志位 */
            uint64_t timestamp;     /* 时间戳 */
            uint8_t  token[16];     /* token */
        }; 
        ```
flag用于一些特殊的业务，如文件传输，p2p，以及一些未来可能需要扩展的业务。  
现在用到的场景是文件传输，当flag为1时，表示这个command携带了文件所在的uri，终端要下载此文件，并传输给子设备。  
其余flag暂时保留

        | **业务**   | **FLAG** |
        | ---- | ---- |
        | 文件传输 | 1 |
命令、事件、数据的剩余payload结构如下
        ```c
            struct pando_command
            {
                uint16_t sub_device_id   /* 子设备ID */
                uint16_t command_num     /* 命令编号 */
                uint16_t priority        /* 优先级 */
                TLVs     params[1]       /* 参数,必须有一个参数区，其count可以为0 */
            };

            struct pando_event
            {
                uint16_t sub_device_id   /* 子设备ID */
                uint16_t event_num       /* 事件编号 */
                uint16_t priority        /* 优先级 */
                TLVs     params[1]       /* 参数,必须有一个参数区，其count可以为0 */
            };

            struct pando_data
            {
                struct pando_property properties[1]; /* 属性数组,至少有一个属性 */
            };
        ```

        其中属性pando_property 的定义为:
```c
            struct pando_property
            {
                uint16_t sub_device_id   /* 子设备ID */
                uint16_t property_num     /* 属性编号 */
                TLVs     params[1]       /* 参数,必须有一个参数区，其count可以为0 */
            };
```
    * TLVs与tlv的定义  
    TLVs
```
    struct TLVs
    {
        uint16_t count;          /*表示紧接着有多少个tlv元素*/
        tlv      tlv_params[0]   /*tlv 信息区*/
    };
```
    tlv, 只有当信息类型为bytes，uri等类型时，需要length字段，结构如下
```
    struct tlv
    {
        uint16_t type
        uint16_t length
        uint8_t  value[length]
    };
```
    如果类型为int，double等固定长度的类型时，tlv结构就简化为  
```
struct tlv
{
    uint16_t type
    uint8_t  value[length]
}
```
    类型及其枚举如下,终端与服务器要保持一致  
```
#define	TLV_TYPE_FLOAT64 1 
#define TLV_TYPE_FLOAT32 2 
#define	TLV_TYPE_INT8    3
#define	TLV_TYPE_INT16   4
#define	TLV_TYPE_INT32   5
#define TLV_TYPE_INT64   6 
#define	TLV_TYPE_UINT8   7
#define TLV_TYPE_UINT16  8
#define TLV_TYPE_UINT32  9
#define TLV_TYPE_UINT64 10
#define	TLV_TYPE_BYTES  11
#define	TLV_TYPE_URI    12
#define	TLV_TYPE_BOOL   13
```
    * 子设备编号(subdevice_id)的控制  
一个终端会有多个子设备，且具有动态扩展更多子设备的能力。对于那些动态加入的子设备，是无法知道自身的id的。子设备也没有必要知道自身的id  
终端知道子设备的变化，包括动态添加的子设备。因此，子设备id由终端来管控，当终端收到子设备上报的数据包后，终端会打上子设备id，再转换成mqtt数据包，发往服务器    
3. 子设备数据结构

    现在的子设备与终端之间没有一套类似MQTT这种保证通信可靠性的协议。  
    因此在子设备通用框架设计完成前，仍然使用二进制的数据结构，但是tlv字段有所变化，主要是length字段变了。  
    * 原二进制数据结构头部  

    ```
        struct device_header
        {
            uint8_t  magic;         /* 开始标志 (0x34) */
            uint8_t  crc;           /* 校验和 */
            uint16_t payload_type;  /* 载荷类型 */
            uint16_t payload_len;   /* 载荷长度 */
            uint16_t flags;         /* 标志位,作用与mqtt header中的flag一致，长度会在下一版协议中更新 */
            uint32_t frame_seq;     /* 帧序列 */
        };
    ```
    * 二进制payload同mqtt payload的剩余payload部分  

4. MQTT协议中包结构的变化

    1. 不再需要pando_header来标志协议类型
    2. sequence及payload_len在MQTT协议的包头中已有对应的内容
    3. payload_type, device_id在可变字段的topic中表述，采用"device_id/payload_type"表示，用事件举例"54/e"
    4. flags,timestamp，token这三者在MQTT协议包头中没有对应的字段，因此需要将其纳入payload中
    5. 缩减flags字段的长度，变为1字节，用于日后协议扩展用(一个字节扩展8个还是255个未知的字段，需要讨论)  
~~6.subdevice id改为可变长度，采用mqtt编码，最少1字节表示128个，最多两字节32768个~~  
    6. sub device id的长度仍为2字节固定长度，不需要mqtt的可变编码。因为数据包包含多个property，每个property都包含一个id。当子设备的数据包到达终端，终端确定该数据包的sub device id时，需要解码全部property才可完成id的修改，还会牵涉到不少内存拷贝。而这么多开销仅节约了1字节，存在过度设计的嫌疑
    7. tlv中除了string, bytes, uri这种不定长的类型保留length字段，其余可自描述长度的类型去除length字段  
    8. MQTT connect增加clientid(使用device id)，hex编码,功能与原二进制协议中上线事件相同，让服务器知道是哪个设备上线了。
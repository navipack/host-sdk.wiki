#NaviPack开发问题排查指南
 
##可能遇到的问题

###仅使用雷达进行建图时，地图不更新或更新错误：

 1. 确认配置文件ChassisParam中的bhasIMUSensor参数和WheelDistance参数是否配置正确
 2. 确定编码器数据是否正常，推动底盘直线行驶一定距离或是推动底盘转动一定角度，观测上位机底盘位姿移动的距离是否一致
 3. 然后降低底盘控制速度，让底盘低速直线行驶，观察地图是否更新
 4. 确认上述步骤后还未解决问题，可以向乐行提出相关技术支持
 
###关于与底盘的通讯需要约定的事
     
 1. 雷达算法板可以分地址读取底盘寄存器的值
 2. 底盘寄存器的值的上传则有一定的限制，可以进行按地址上传，但每一包必须要有一定的限制。其中，底盘状态必须同时上传angularPos，leftEncoderPos，rightEncoderPos，lineVelocity，angularVelocity。如果使用单编码器，赋值leftEncoderPos = rightEncoderPos，如果没有使用陀螺仪，则赋值angularPos = angularVelocity = 0；
 3. 强烈建议上传底盘状态寄存器的时候上传所有信息，有些没有用到的信息可以赋0处理。
 
底盘状态寄存器的结构体如下：

  `  #pragma pack(push, 1) `
    `typedef struct`
    `{`
    	`u8 deviceAddr;	//  cmd`
    	`u8 functionCode;	// sub cmd`
    	`u16 startAddr;		//sub sub cmd`
    	`u32 len;`
    `}SdkProtocolHeader;`
    
    `typedef struct`
    `{`
    	`u16 ultrasound[8];`
    	`u8 dropSensor;`
    	`u16 irSensor;`
    	`u8 collisionSensor;`
    	`s16 angularPos;`
    	`s32 leftEncoderPos;                  //当前左边里程计的积分位置`
    	`s32 rightEncoderPos;                  //当前右边里程计的积分位置`
    	`s32 lineVelocity;`
    	`s32 angularVelocity;`
    	`u8 chargeStatus;`
    	`u8 batteryStatus;`
    	`u8 pickupStatus;`
    	`u16 errorState;`
    `}ChassisStatusRegister;`
    
    `typedef struct`
    `{`
    	`SdkProtocolHeader header;`
    	`ChassisStatusRegister status;`
    	`u8 error;`
    `}ChassisDataInfo;`
    `#pragma pack(pop)`
    


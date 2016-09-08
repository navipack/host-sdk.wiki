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

    #pragma pack(push, 1) 
    typedef struct
    {
    	u8 deviceAddr;	//  cmd
    	u8 functionCode;	// sub cmd
    	u16 startAddr;		//sub sub cmd
    	u32 len;
    }SdkProtocolHeader;
    
    typedef struct
    {
    	u16 ultrasound[8];
    	u8 dropSensor;
    	u16 irSensor;
    	u8 collisionSensor;
    	s16 angularPos;
    	s32 leftEncoderPos;                  //当前左边里程计的积分位置
    	s32 rightEncoderPos;                  //当前右边里程计的积分位置
    	s32 lineVelocity;
    	s32 angularVelocity;
    	u8 chargeStatus;
    	u8 batteryStatus;
    	u8 pickupStatus;
    	u16 errorState;
    }ChassisStatusRegister;
    
    typedef struct
    {
    	SdkProtocolHeader header;
    	ChassisStatusRegister status;
    	u8 error;
    }ChassisDataInfo;
    #pragma pack(pop)
    
#关于配置文件的说明
##NaviPavkParam.ini
该文件为整个底盘的配置文件，对于不同的底盘，使用的各种参数以及雷达的摆放方式都不尽相同。所以，要让雷达能够正常的使用，必须要设定正确的参数配置。

;本配置文件包含了激光雷达套件所需要配置的信息
;背景知识：载体的质点默认在两个驱动轮中心，载体位姿即是质点位姿；
;载体坐标系零点在质点，正前方为X方向，Y方向符合右手法则；
;各个传感器参数都是相对载体坐标系。
[ChassisParam]
;车的形状参数，用外接几何形状的顶点表示
;可以是三边形、四边形，及多边形。不建议采用多边形表示
;chassisShapeParamNum：外接几何形状的顶点个数
chassisShapeParamNum=4
;车子的形状参数X(相对轮轴中心)
chassisShapeParamX=-200,200,200,-200
;车子的形状参数Y(相对轮轴中心)
chassisShapeParamY=-200,-200,200,200
;是否有IMU传感器：1表示有，0表示无
**bhasIMUSensor=1**
;没有IMU情况下，需要该轮间距参数，否则该参数没有意义
**WheelDistance=232**
[UltraSensorParam]
;超声波传感器个数
ultrasoundSensorNum=8
;相对轮轴中心安装位置
ultrasoundSensorX=222,178,62,0,0,0,62,178
ultrasoundSensorY=0,116,164,0,0,0,-164,-116
**;超声波水平朝向，如果不是水平朝向，需要将测量数据投影到水平方向**
ultrasoundSensorOrientationAngle=0,45,90,0,0,0,270,315
;超声波用于NaviPack的最小视距（不建议修改）
ultrasoundSensorMinMeasureDistance=30
;超声波用于NaviPack的最大视距（不建议修改）
ultrasoundSensorMaxMeasureDistance=600
;超声波视场角
ultrasoundSensorFOV=15
[DropSensorParam]
;跌落传感器个数
dropSensorNum=4
;跌落传感器相对轮轴中心安装位置
dropSensorX=216,127,127,216
dropSensorY=56,152,-152,-56
[CollisionSensorParam]
;碰撞传感器开关量个数
collisionSensorNum=0
;碰撞传感器相对轮轴中心安装位置
collisionSensorX=
collisionSensorY=
[LidarSensorParam]
**;激光雷达传感器相对轮轴中心安装位置**
**;定义小车的正前方为X正方向，坐标系为右手系**
**lidarSensorX=50**
**lidarSensorY=0**
**;激光雷达尖角朝向，与X轴的夹角，单位为角度制的值-->度**
**lidarSensorOrientationAngle=90**
;盲区距离，设置为雷达到载体边缘的最远距离
;该值不能小于雷达的机械盲区距离
lidarBlindRadius=200
;设置使用的有效距离，超过有效距离的数据认为是无效数据
;该值不能大于雷达的机械可测量距离
lidarValidDistance=8000
[NaviPackParam]
;载体允许的最大线速度
maxLineVelocity=500
;载体运动时允许的最小线速度
minLineVelocity=100
;载体允许的最大角速度
maxAngularVelocity=45
;载体允许的最小角速度
minAngularVelocity=0
;使能超声波传感器数据用于Navipack
**enableUltrasound=0**
;使能开关量传感器（跌落、碰撞）数据用于Navipack
**enableSwitchSensor=0**
;使能多传感器融合数据用于导航
enableUsingTotalMapForNavigation=0

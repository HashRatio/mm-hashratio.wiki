# Protocol

### HRTO_P_SET
* 简介：下发配置信息

#### 方向：cgminer >>>> fpga
* pkg.data

 字节区间 | 大小 | 类型 | 说明 
--------|-----|------|------
0-3 | 4 | int32_t | 风扇转速，转速百分比，值范围[1, 100]
4-7 | 4 | int32_t | 芯片工作频率，单位 Mhz
8-11 | 4 | uint32_t | nonce2 range start 
12-15 | 4 | uint32_t | nonce2 range range(intval)

### HRTO_P_FREQ
* 简介：获取芯片工作频率

#### 方向：cgminer >>>> fpga
* pkg.data：不使用数据区，可以置空

#### 方向：cgminer <<<< fpga
* 每次上传三个pkg，使用 `uint8_t` 存放芯片的倍频
* 包数量：3个。80颗芯片，需要三个包
* pkg.data

 字节区间 | 大小 | 类型 | 说明 
--------|-----|------|------
0-31 | 32 | uint8_t[32] | 每个 `uint8_t` 存放芯片的倍频

### HRTO_P_NONCE
* 简介：提交NONCE

#### 方向：cgminer <<<< fpga
* pkg.data

 字节区间 | 大小 | 类型 | 说明 
--------|-----|------|------
0-3 | 4 | 4 | int32_t | Miner or Chip Index，挖矿模块或芯片索引
4-7 | 4 | int32_t | pool_no，矿池编号
8-11 | 4 | uint32_t | nonce2
12-15 | 4 | uint32_t | nonce
16-19 | 4 | uint8_t[4] | job_id

### HRTO_P_STATUS
* 简介：获取状态

#### 方向：cgminer <<<< fpga
* pkg.data

 字节区间 | 大小 | 类型 | 说明 
--------|-----|------|------
0-3  | 4 | int32_t | 温度
4-7  | 4 | uint16_t[2] | 风扇
8-11 | 4 | uint32_t | local_work，统计数据
12-15 | 4 | uint32_t | hw_work，统计数据




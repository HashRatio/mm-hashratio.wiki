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
* 包数量：3个。80颗芯片，需要三个包
* pkg.data

 字节区间 | 大小 | 类型 | 说明 
--------|-----|------|------
0 | 1 | uint8_t | 索引起始位置（索引从零开始）
1 | 1 | uint8_t | 数量
N | N | uint8_t[N] | 每个字节存储一个频率倍频


#### 方向：cgminer <<<< fpga
* 每次上传三个pkg，使用 `uint8_t` 存放芯片的倍频
* 包数量：3个。80颗芯片，需要三个包
* pkg.data

 字节区间 | 大小 | 类型 | 说明 
--------|-----|------|------
0 | 1 | uint8_t | 索引起始位置（索引从零开始）
1 | 1 | uint8_t | 数量
N | N | uint8_t[N] | 每个字节存储一个频率倍频


### HRTO_P_NONCE
* 简介：提交NONCE

#### 方向：cgminer <<<< fpga
* pkg.data

 字节区间 | 大小 | 类型 | 说明 
--------|-----|------|------
0-3 | 4 | int32_t | Miner or Chip Index，挖矿模块或芯片索引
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


### HRTO_P_STATIC
* 简介：下发Pool stratum message

#### 方向：cgminer >>>> fpga
* pkg.data

 字节区间 | 大小 | 类型 | 说明 
--------|-----|------|------
0-4 | 4 | int32_t | coinbase_len
5-7 | 4 | int32_t | nonce2 offset
8-11 | 4 | int32_t | nonce2 size
12-15 | 4 | int32_t | merkle_offset，目前是固定值36
16-19 | 4 | int32_t | merkles, merkles tree tx count 
20-23 | 4 | int32_t | pool diff
24-27 | 4 | int32_t | pool_no


### HRTO_P_JOB_ID
* 简介：下发job_id

#### 方向：cgminer >>>> fpga
* pkg.data

 字节区间 | 大小 | 类型 | 说明 
--------|-----|------|------
0-4 | 变长 | uint8_t[N] (N<=4) | job_id


### HRTO_P_COINBASE
* 简介：下发coinbase tx data

#### 方向：cgminer >>>> fpga
* 包数量：不定
* pkg.data

 字节区间 | 大小 | 类型 | 说明 
--------|-----|------|------
不定 | N | unsigned char[N] | coinbase字符串形式下发


### HRTO_P_MERKLES
* 简介：下发merkles tree transactions。每次下发一个tx hash（32字节）

#### 方向：cgminer >>>> fpga
* 包数量：不定。
* pkg.data

 字节区间 | 大小 | 类型 | 说明 
--------|-----|------|------
0-31 | 32 | uint8_t[32] | merkles tree TX hash id


### HRTO_P_HEADER
* 简介：下发merkles tree transactions。每次下发一个tx hash（32字节）

#### 方向：cgminer >>>> fpga
* 包数量：4个。总计下发32*4=128字节
* pkg.data

 字节区间 | 大小 | 类型 | 说明 
--------|-----|------|------
0-31 | 32 | uint8_t[32] | block head bin


### HRTO_P_DETECT
* 简介：下发探测包，并根据读取的数据进行判断是否为当前驱动所适配的机器，根据前两个magic number来判断

#### 方向：cgminer >>>> fpga
* pkg.data：无数据
* fpga收到detect包后立即返回带有magic number的数据包

### HRTO_P_ACKDETECT
* 简介：返回探测包

#### 方向：cgminer <<<< fpga
* pkg.data

 字节区间 | 大小 | 类型 | 说明 
--------|-----|------|------
不定 | N(N<=15) | unsigned char[N] | mm_version, 不得超过15个字节


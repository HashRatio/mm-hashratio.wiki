### LED

````
//
// LED点亮
// @params int index LED索引，从零开始
//
void led_on(int index);

//
// LED关闭
// @params int index LED索引，从零开始
//
void led_off(int index);

//
// LED闪动，函数内置延时
// @params int index LED索引，从零开始
//
void led_blink(int index);
````

### 温度
````
uint16_t temp_read();        // 读取
````

### 风扇
````
//
// 读取风扇转速，内部pwm直接转换为转速
//
// @params int index 风扇索引，从零开始
// @return int 实际转速
//
int fan_speed_read(int index);

//
// 设置风扇转速，设置转速百分比，内部转pwm
//
// @params int speed_percent 范围: [0, 100]
//
void fan_speed_write(int speed_percent);
````

### 频率
````
//
// 读取频率
//
uint8_t freq_read();

//
// 设置频率
// @params int freq 频率，单位MHz
//
void freq_write(int freq);
````

### 计算任务
````
struct work {
	uint32_t nonce2;
	uint8_t	task_id[8];	/* Nonce2 + job_id etc */
	uint8_t	step[4];
	uint8_t	timeout[4];

	uint8_t data[44];     /* midstate[32] + data[12] */
	uint8_t header[128];  /* Block header */
};

struct result {
	uint8_t miner_id[4];  /* The miner ID, chip Index */
	uint8_t	task_id[8];   /* Same with work task_id */
	uint8_t	timeout[4];
	uint8_t nonce[4];
};


//
// 下发计算任务
// @params int index 芯片索引
// @params uint8_t *buf 工作数据
// @params int buf_size 工作数据长度
//
//
int work_write(int index, struct work *w);


//
// 读取完成的计算任务
//
int work_read(int index, struct result *r);
````
test1 为闪灯（有delay） 外接led为pa9引脚

test2 为闪灯（无delay 用的是定时器中断） 外接led为pa9引脚

test3 为exti中断＋20ms消抖 按键为pa0引脚 外接led为pa1引脚

test4为第二次任务一 定时器中断消抖按键+led模式切换

test5为第二次任务二 pwm呼吸灯与舵机驱动
（1）呼吸灯采用的是tim1 psc为15 arr为999 采用正弦式变化 时间的获取用了gettick（ms）
ccr=duty*(999+1)
占空比公式 duty=0.5*sin(3.14*t)+0.5; t为（s）

（2）舵机驱动采用的是tim2 psc为15 arr为9999 采用余弦式变化 时间的获取用了gettick
角度duty2=1.57*t
ccr2=（1500-1000*cos(duty2)）
占空比公式 =（1500-1000*cos(duty2)）/10000;（duty2为角度）

test6为第二次任务三 num为adc volt为电压值

test7为第三次作业任务一 输入三字节控制舵机旋转（串口）

test7.5为第三次作业任务一 输入三字节控制舵机旋转（usb）

test8为第三次作业任务二 求公共字符串

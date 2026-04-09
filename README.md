# domain_break

子域名爆破工具

爆破流程:

dns初步解析是否存在该域名->常见web端口连接->对初步能连接的web进行页面的title、server、statue_code提取



使用方法：直接运行脚本 子域名爆破工具.py

python 子域名爆破.py

![image-20260409120446533](C:\Users\lordinglord\AppData\Roaming\Typora\typora-user-images\image-20260409120446533.png)





或者直接双击 gui.exe ,快速运行

![image-20260409120140221](C:\Users\lordinglord\AppData\Roaming\Typora\typora-user-images\image-20260409120140221.png)



结果会保存在 result/result.xlsx  文件中

![image-20260409121129132](C:\Users\lordinglord\AppData\Roaming\Typora\typora-user-images\image-20260409121129132.png)



配置教程:

semaphore = threading.Semaphore(100)       dns解析的线程，100

request_semaph=threading.Semaphore(15)           批量爬取页面线程，15

dic_path='sub_dict/submin.txt'           子域名字典，可自行配置

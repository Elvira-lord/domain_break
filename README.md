# domain_break

子域名爆破工具

爆破流程:

dns初步解析是否存在该域名->常见web端口连接->对初步能连接的web进行页面的title、server、statue_code提取



使用方法：直接运行脚本 子域名爆破工具.py

python 子域名爆破.py
<img width="994" height="387" alt="image" src="https://github.com/user-attachments/assets/10320abf-161b-4a79-b58f-b4c0e3552389" />





或者直接双击 gui.exe ,快速运行

<img width="995" height="783" alt="image" src="https://github.com/user-attachments/assets/11f5a6a5-0cfa-4958-9b40-5fa27322f31a" />




结果会保存在 result/result.xlsx  文件中
<img width="1919" height="767" alt="image-20260409121129132" src="https://github.com/user-attachments/assets/1f1ff370-e5d2-4540-b375-6ea2fa035660" />





配置教程:

semaphore = threading.Semaphore(100)       dns解析的线程，100

request_semaph=threading.Semaphore(15)           批量爬取页面线程，15

dic_path='sub_dict/submin.txt'           子域名字典，可自行配置

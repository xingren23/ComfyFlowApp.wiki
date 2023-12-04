Welcome to the ComfyFlowApp wiki!

1) 问题：创建应用时，上传json文件失败
![image](https://github.com/xingren23/ComfyFlowApp/assets/3837202/8c7537ba-7906-4e59-bbf8-43e068ce8759)

不支持上传json工作流，需要上传ComfyUI生成的图片，需要从ComfyUI的output文件夹选择；

2）问题：创建应用时，上传工作流图片失败
![image](https://github.com/xingren23/ComfyFlowApp/assets/3837202/a6274854-b812-43ed-a7b3-0fa0c88314c6)

不支持ComfyUI的workflow image -> export -> png 导出的图片（该图片在ComfyUI中显示可以展示工作流），需要从ComfyUI的output文件夹选择；

3）问题：工作流加载失败，仅支持SaveImage作为输出节点
![image](https://github.com/xingren23/ComfyFlowApp/assets/3837202/70027daf-8477-41bf-9d22-0c702549221f)

工作流包含不支持的Preview节点，可以将Preview节点删除，重新运行工作流生成图片来构建应用；

4）问题：如何将我的应用启动后显示localhost地址，如何分享给别人使用？

默认应用启动地址是localhost，可以通过修改环境变量将地址修改为本机的局域网IP地址，让局域网的其他用户可以访问，如：
set STREAMLIT_SERVER_ADDRESS=192.168.1.100

5) 问题：创建应用，submit时报错
![image](https://github.com/xingren23/ComfyFlowApp/assets/3837202/3c59ed42-ebf2-4acf-93ac-aaea828770d1)
![image](https://github.com/xingren23/ComfyFlowApp/assets/3837202/7c403f5a-d182-4440-a0e7-5ed636951fbd)

应用支持三个输入和一个输出，并至少需要配置一个输入选项；
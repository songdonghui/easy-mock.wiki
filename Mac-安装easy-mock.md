brew环境问题：https://www.jianshu.com/p/e0471aa6672d?utm_campaign=hugo
安装mongodb https://www.jianshu.com/p/c5d35c645d3b

1、安装redis & mongodb
参考具体wiki
http://testerhome.com/articles/17045

2、安装easy-mock
git clone https://github.com/easy-mock/easy-mock.git
cd easy-mock && npm install
npm run dev

如果redis设置了密码“NOAUTH Authentication required”，需要修改config文件：https://www.dazhuanlan.com/eugenewilber/topics/995539

检查自己服务器的node版本,如果node大于v8.x,那么强烈建议卸载高版本node,卸载高版本node,卸载高版本node安装node 8.x版本,"/usr/local/bin/node[10928]: ../src/node_file.cc:1043:void node::fs::Stat(const FunctionCallbackInfo<v8::Value> &): Assertion `(argc) == (4)' failed."

访问：http://127.0.0.1:7300/login

3、charls+easyMock 实战
https://www.jianshu.com/p/74dfec71638a




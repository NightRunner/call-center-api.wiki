# 写在前面:
## 测试URL http://192.168.50.248:8092/ccapi/
## 接口阶段描述:
```
	接口的阶段是以名称前面的问号个数来界定的:
           ??:接口还未开发  
           ?:假数据,前端可调用
           没有问号表示接口已经开发完成
```
## 参数规则:
```
	参数默认为必填,使用"[]"包含的为选填   
```
## 接口返回包装格式:
```
	{    
		Integer code 错误码,0为成功,其他都为错误
		String msg 信息
		data : {...}  数据
	}
```
## Page接口返回包装格式:
```
	简化写法: Page {
	}
	实际意义:
	{    
		Integer code 错误码,0为成功,其他都为错误
		String msg 信息
		data : {
			Integer pageIndex 当前页码
			Integer pageSize  每页条数
			Integer totalRecord 总条数
			Integer totalPage 总页数
			datas: [...] 数据列表
		}              
	}
```
## IdAndName 类型说明:
```
	简化写法: IdAndName prop
	实际意义:
		prop : {    
			Integer id id
			String name name      
		}

	简化写法: IdAndName[] prop
	实际意义:
		prop [ {    
			Integer id id
			String name name      
		}...]

```
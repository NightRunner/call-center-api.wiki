# 写在前面:
## 测试URL http://192.168.51.14:8092/ccapi/
## 参数规则:
```
	参数默认为必填,使用"[]"包含的为选填   
```
## 接口返回包装格式:
```
	{    
		code : 0,                 //错误码,0为成功,其他都为错误
		message : "信息",         //信息
		data : {...}              //数据
	}
```
## Page接口返回包装格式:
```
	简化写法: Page {
	}
	实际意义:
	{    
		code : 0,                 //错误码,0为成功,其他都为错误
		message : "信息",         //信息
		data : {
			Integer pagedBegin 第一条在所有数据中的位置
			Integer curPage 当前页码
			Integer pageSize  每页条数
			Integer total 总条数
			Integer totalPage 总页数
			result : [...] 数据列表
		}              
	}
```
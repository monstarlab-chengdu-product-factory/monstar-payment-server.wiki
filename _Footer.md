接口名称			协议类型	HTTPS请求地址	
支付申请			POST		
 接口描述					
 外部平台生成订单以后，调用接口进行支付。					
					
请求参数					
名称	字段	必填	类型	说明	示例
订单号	orderNo	是	String(32)	订单号	
支付金额	orderMoney	是	String(15)	支付金额	0.01
支付类型	payType	是	Integer	支付类型	见附件“支付类型”
商品的标题	goodsDetails	是	String(16)	商品的标题或简要说明，部分支付平台必填	
操作员	userNo	否	String(20)	操作员	
附加数据	description	否	String(127)	附加数据，在查询API和支付通知中原样返回，字段用于携带订单自定义数据	
订单创建时间	timeCreate	否	String(14)	订单创建时间，如果为空默认为当前时间	如2016年10月1日10点10分10秒表示为20161001101010
订单失效时间	timeExpire	否	Integer	订单失效时间，如果为空默认为30分钟	
商品描述	goodsInfo	否	String(128)	商品描述	
					
响应参数					
名称	字段	必填	类型	说明	示例
返回状态码	returnCode	是	String(1)	通信标识符	0：成功、1：失败
返回信息	returnMsg	否	String(128)	返回信息，如非空，为错误原因	
以下字段在returnCode为0时才有返回					
页面	htmlStr	否	String	将字符串返回给浏览器解析	<html></html>
支付平台id	payId	否	Long	支付平台支付id	
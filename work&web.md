## 格式定义

### 命令的书写格式

  全部小写

  单词连接以下划线分隔

### 通讯发送方与接收方

  <- 代表后台到后端

  -> 代表后端到后台

### 座席状态

	-> notify user_id ready       //可以接听电话
	-> notify user_id not-ready   //暂停接听电话

### 通话

	<- call user_id case_id phone_number line_conn... //用户.案号.电话号码
	<- call user_id on_hook... // 坐席挂断电话

### 承诺还款

	-> notify case_id done // case_id已承诺还款，接下来无须再拨号

### 例子

	-> notify 0 ready       //启动外呼服务
	-> notify 0 not-ready   //停止外呼服务
	-> notify 1 ready       //用户(1)可接接电话
	-> notify 1 not-ready   //用户(1)停止接电话

	<- call 2 567 81234567 line_conn...  //用户(2)当前所接电话为(81234567)案号(567)
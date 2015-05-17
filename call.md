拨号数据库

	use work

	db.call.insert(
		{
			case_id: "", // 案例号
			phone_number_count: number; // 电话号码的可用总数
			phone_number_cursor: number; // 0为开始
			phone_number_0: "", // 电话号码，""为空
			phone_number_1: "", // 电话号码
			phone_number_2: "", // 电话号码
			phone_number_3: "", // 电话号码
			phone_number_4: "", // 电话号码
			phone_number_5: "", // 电话号码
			phone_number_6: "", // 电话号码
			phone_number_7: "", // 电话号码
			phone_number_8: "", // 电话号码
			phone_number_9: "", // 电话号码
			phone_number_10: "", // 电话号码
			phone_number_11: "", // 电话号码
			flag: number // 标志：0为未结束还需拨打，1为客户承诺还款，无需拨打
		}
	)
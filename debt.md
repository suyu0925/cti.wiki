客户案件库

	db.debt.insert(
		{
			id: "", // 个案序列号
			order: { // 委案
				name: "", // 委案方
				amount: "", // 委案金额
				datetime: "", // 委案日期
			},
			loan: { // 贷款
				contract: "", // 合同编号
				datetime: "", // 贷款日期
				amount: "", // 贷款金额
				terms: "", // 还款期数
				principal: "", // 未出剩余本金(暂不加测试值与字段）
				interest: "", // 未出剩余利息(暂不加测试值与字段）
				monthly: "", // 每期还款金额
				account: { // 还款账户
					name: "", // 还款帐户名称
					id: "", // 还款帐号
					bank: "" // 还款银行
				}
			},
			overdue: { // 逾期信息
				days: "", // 逾期天数
				terms: "", // 逾期期数
				amount: "", // 逾期金额
				principal: "", // 逾期本金
				interest: "", // 逾期利息
				default: "", // 逾期罚息
				expenses: "", // 逾期管理费
				datetime: "" // 逾期日期
			},
			borrower: { // 借款人
				name: { // 名字
					personal: "", // 人名
					office: "", // 单位名
				},
				gender: "", // 性别
				phone: {
					mobile: "", // 手机
					home: "", // 家庭电话
					office: "" // 单位电话
				},
				address: {
					home: "", // 家庭住址
					office: "", // 单位地址
					huji: "" // 户籍地址
				},
				id: {
					personal: "", // 证件号
					company: "" // 营业执照编号
				}
			},
			contacts: { // 联系人
				spouse: { // 配偶
					name: {
						personal: "",
						office: ""
					},
					phone: {
						home: "",
						mobile: ""
					},
					id: {
						personal: "",
						company: ""
					},
					address: {
						home: "",
						company: ""
					}
				},
				guarantor: { // 担保人
					name: "",
					phone: {
						home: "",
						mobile: ""
					},
					id: "",
					address: ""
				},
				other: [ // 其他联系人
					{
						name: "", // 名字
						phone: "", // 手机
						relationship: "" // 与借款人关系
					}
				]
			}
		}
	)


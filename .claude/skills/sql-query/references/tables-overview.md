# 数据表查询能力总览

> 本文件回答两个问题：**每张表是干什么的**、**能支持哪些排查场景**。
> 字段级查询规则（分区/路由/过滤字段）见各表目录下的 `{表名}.md` 的「## 查询规则」。
> 原始数据：`生产环境客服问题常用数据库表收集.xlsx`，测试同学为解决客服问题整理的常用查询表。

共 **83** 张表、**15** 个库、**10** 个业务分类。一张表属于多个分类时会在各分类下重复列出。

## 一、业务分类总览

| 业务分类 | 覆盖范围 |
| --- | --- |
| [商创](#商创) | 商家风控补贴 |
| [娱乐](#娱乐) | 抖音团购、存币、广告投放、美团授权 |
| [多金宝](#多金宝) | 商户会员卡 |
| [充电桩](#充电桩) | 二轮充电、保险、会员、收费、IC 卡、商家设备 |
| [汽充桩](#汽充桩) | 家充订单、站点、用户、VIP/保险/质保 |
| [中台](#中台) | 账单、经营报表、交易流水、会员权益 |
| [洗水](#洗水) | 订单与退款、商创活动、小乐 APP、IC 卡、工单、设备 IOT |
| [设备](#设备) | 初始化、设备信息、对接参数、协议、密钥 |
| [支付](#支付) | 体验期、分账与进件商户、提现、手续费、appid 路由 |
| [按摩](#按摩) | 第三方代扣、用户权益、京东权益、福利领取 |

## 二、各业务分类下的表

### 商创

| 库 | 表名 | 查询用途 |
| --- | --- | --- |
| `lyy_consumption` | `lyy_request_history` | 商家风控补贴明细 |

### 娱乐

| 库 | 表名 | 查询用途 |
| --- | --- | --- |
| `cmember` | `tiktok_activity_coupon` | 抖音门店 POI 与套餐 SKU 授权映射 |
| `cmember` | `tiktok_activity_order` | 抖音活动订单及核销记录 |
| `cmember` | `tiktok_activity_poi` | 抖音商户门店 POI 信息 |
| `massage_chair` | `coins_saver_order` | 兑币机存币/存分订单 |
| `master` | `lyy_media_ads_device` | 媒体广告投放设备及兑币机广告下发记录 |
| `master` | `meituan_store_apply` | 美团店铺申请与授权记录 |

### 多金宝

| 库 | 表名 | 查询用途 |
| --- | --- | --- |
| `small_venue` | `t_merchant_card` | 多金宝商户会员卡信息 |

### 充电桩

| 库 | 表名 | 查询用途 |
| --- | --- | --- |
| `advert` | `automatic_debit_order` | 第三方代扣订单 |
| `advert` | `cdz_debit_order` | 星会员签约与扣款订单 |
| `advert` | `lyy_cdz_activity_black_list` | 充电桩商创活动的用户、场地及商家黑名单 |
| `advert` | `lyy_cdz_insurance_buy_card` | 保险周卡/月卡及V会员/星会员保险月卡 |
| `advert` | `lyy_cdz_insurance_equipment_order_detail` | 设备整桩投保订单详情 |
| `advert` | `lyy_cdz_insurance_order` | 充电桩投保订单记录 |
| `advert` | `lyy_cdz_member_card` | V会员/星会员自动续费卡 |
| `advert` | `lyy_distributor_advertise_coupon` | 用户广告红包权益 |
| `commercial_charges` | `system_charge_config` | 系统收费配置 |
| `commercial_charges` | `system_charge_equipment` | 系统收费设备信息 |
| `commercial_charges` | `system_charge_equipment_bill` | 设备缴费单及收费规则 |
| `commercial_charges` | `system_charge_equipment_bill_flow` | 设备缴费流水 |
| `massage_chair` | `lyy_charging_equipment_port` | 二轮充电桩端口信息 |
| `massage_chair` | `lyy_charging_order` | 二轮充电订单 |
| `massage_chair` | `lyy_charging_order_power` | 二轮充电订单功率过程 |
| `massage_chair` | `lyy_ic_card` | IC 卡信息 |
| `massage_chair` | `lyy_ic_card_flow` | IC 卡金额流水 |
| `master` | `ad_org` | 商家/代理商基础信息，可按商家手机号查商家 |
| `master` | `ad_org_attach` | B端商户扩展属性（是否资金池商家） |
| `master` | `agent_equipment` | 代理商设备信息 |
| `master` | `equipment_charging_type` | 二轮充电桩场地配置 |
| `master` | `merchant_equipment` | 商户设备信息 |

### 汽充桩

| 库 | 表名 | 查询用途 |
| --- | --- | --- |
| `carcharging` | `family_equipment_vip` | 家充设备 VIP、保险及质保期限 |
| `carcharging` | `infra_station` | 汽车充电站基础信息 |
| `carcharging` | `member_user_info` | 汽车充电 C端用户信息 |
| `carcharging` | `order_charge` | 汽车充电（家充）订单 |

### 中台

| 库 | 表名 | 查询用途 |
| --- | --- | --- |
| `commercial_charges` | `merchant_message_config` | 商家经营快报消息配置 |
| `commercial_charges` | `merchant_product` | SAAS/AI 经营分析产品与账单信息 |
| `commercial_charges` | `receipt_bill` | SAAS/AI 经营分析收款账单 |
| `commercial_charges` | `receipt_bill_detail` | 收款账单明细 |
| `commercial_charges` | `receipt_bill_pay_trans` | 收款账单支付交易 |
| `commercial_charges` | `receipt_bill_pay_trans_detail` | 收款账单支付交易明细 |
| `commercial_charges` | `receipt_bill_refund_trans` | 收款账单退款交易 |
| `commercial_charges` | `receipt_bill_refund_trans_detail` | 收款账单退款交易明细 |
| `selectdb_payment` | `ads_order_info_agg` | 中台乐摇摇订单聚合信息 |
| `selectdb_payment` | `ads_payment_equipment_record_di` | 经营统计的收入概览、每日/时段趋势与收款分析 |
| `selectdb_payment` | `dwd_payment_payment_record_trade` | 移动端报表的订单交易记录及实际增加/退款金额 |
| `selectdb_payment` | `dwd_payment_refund_record_trade` | 中台退款交易流水 |
| `selectdb_payment` | `ods_unified_redeem_order` | 三方团购核销聚合记录（含美团、抖音） |
| `user_member` | `um_account` | 当前权益总量与剩余权益 |
| `user_member` | `um_account_benefit` | 账户权益明细 |
| `user_member` | `um_account_record` | 权益变动流水 |
| `user_member` | `um_benefit` | 商户配置的权益类型 |
| `user_member` | `um_benefit_scope` | 权益适用范围 |

### 洗水

| 库 | 表名 | 查询用途 |
| --- | --- | --- |
| `cmember` | `wash_activity_rule_equipment` | 洗水商创活动规则及参与设备名单 |
| `cmember` | `wash_dimension_user_info` | 洗水商创活动的用户维度退款、投诉信息 |
| `cmember` | `wash_product_order` | 洗水商创产品订单 |
| `lyy_infor` | `xiaole_black_user` | 小乐 APP 免跳转用户黑名单 |
| `lyy_infor` | `xiaole_life_user` | 小乐 APP 用户档案 |
| `lyy_infor` | `xiaole_life_user_relate` | 小乐 APP 用户与乐摇摇/乐爽用户的关联关系 |
| `lyy_infor` | `xiaole_user_no_app_request` | 用户不使用小乐 APP 的申请及审核记录 |
| `lyy_infor` | `xiaole_user_points_record` | 小乐 APP 积分获取与消耗流水 |
| `massage_chair` | `ic_card_limit_config` | IC 卡使用限额配置 |
| `massage_chair` | `lyy_ic_card` | IC 卡信息 |
| `massage_chair` | `lyy_ic_card_flow` | IC 卡金额流水 |
| `merchant` | `merchant_equipment_board` | 设备 IOT 信息及 XYJ/XYJY 归属 |
| `middle_stage` | `ticket` | 工单信息 |
| `order` | `order_info` | 乐摇摇业务订单主表 |
| `order` | `refund_order_info` | 乐摇摇业务订单退款记录 |

### 设备

| 库 | 表名 | 查询用途 |
| --- | --- | --- |
| `equipment` | `device` | 设备初始化记录 |
| `equipment` | `iot_equipment` | 设备基础信息（IMEI/ICCID/固件） |
| `equipment` | `iot_equipment_docking` | 安卓设备对接参数 |
| `equipment` | `iot_equipment_setting` | 设备协议配置 |
| `master` | `lyy_equipment_private_key` | 设备私钥与密码 |

### 支付

| 库 | 表名 | 查询用途 |
| --- | --- | --- |
| `master` | `experience_merchant_list` | 体验期商户信息 |
| `master` | `lyy_divide_merchant_info` | 分账商户信息 |
| `master` | `lyy_merchant_info` | 进件后的商户信息 |
| `master` | `lyy_payment` | 提现记录 |
| `master` | `lyy_swiftpass_merchant_detail` | 特约商户资料 |
| `master` | `payment_fee_deduction_equipment` | 支付手续费外扣设备及扣减配置 |
| `master` | `payment_info_config` | 商户支付 appid 路由配置 |

### 按摩

| 库 | 表名 | 查询用途 |
| --- | --- | --- |
| `advert` | `automatic_debit_order` | 第三方代扣订单 |
| `advert` | `automatic_debit_receive_record` | 第三方代扣记录状态 |
| `advert` | `insurance_order` | 用户权益订单 |
| `advert` | `insurance_user_benefit_card` | 用户第三方权益卡记录表 |
| `cmember` | `jd_insurance_start_record` | 京东权益的领取记录 |
| `cmember` | `massage_automatic_debit` | 用户领取福利的记录 |
| `cmember` | `promotion_activity_user` | 用户活动领取记录（用户活动卷） |

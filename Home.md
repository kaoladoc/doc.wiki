#考拉WMS接口文档

### 目录

* 通用参数定义
  * <a href="#CommonRequestParam">通用请求参数</a>
  * <a href="#CommonResponseParam">通用响应参数</a>
* 批次相关
  * <a href="#BatchInterpretation">批次相关概念</a>
  * <a href="#BatchAttributeDefinition">批次属性定义</a> 
  * <a href="#SkuBatchAttribute">商品批次属性对象模型</a>
  * <a href="#BatchNoApply">批次号申请接口</a>
  * <a href="#BatchAttributeQuery">批次属性查询接口</a>
* 入库单场景
  * <a href="#InboundPush">入库单推送接口</a>
  * <a href="#InboundCancel">入库单取消接口</a>
  * <a href="#InboundCallback">入库单回调接口</a>
  * <a href="#InboundConfirm">入库单确认入库接口</a>
  * <a href="#IsAllocationOutPush">是否需要越库推送接口</a>
  * <a href="#stockInNotify">到库通知</a>
* 出库单场景
  * <a href="#OutboundPush">出库单推送接口</a>
  * <a href="#OutboundCancel">出库单取消接口</a>
  * <a href="#OutboundCallback">出库单回调接口</a>
  * <a href="#OutboundConfirm">出库单确认出库接口</a>
* 盘点单场景
  * <a href="#CheckCallback">盘点单回调接口</a>
* 理货报告场景
  * <a href="#TallyStatusCallback">理货报告状态回传接口</a>
  * <a href="#TallyDetailCallback">理货报告详情回传接口</a>
  * <a href="#TallyResultPush">理货报告审核状态结果推送接口</a>
* 质检报告场景
  * <a href="#QualityReportPush">质检报告推送接口</a>
* 用户订单出库场景
  * <a href="#UserOrderPush">用户订单推送接口</a>
  * <a href="#UserOrderCancel">用户订单取消接口</a>
  * <a href="#UserOrderModify">用户订单修改接口</a>
  * <a href="#UserOrderCallback">用户订单出库回调接口</a>
  * <a href="#QueryOrderPushInfo">用户订单信息查询接口</a>
  * <a href="#PushSimpleOrder">简易订单推送接口</a>
  * <a href="#CancelSimpleOrder">简易订单取消接口</a>
  * <a href="#InventoryAllocateCallBack">简易订单分配库存回调接口</a>
* 用户订单退货入库场景
  * <a href="#ReturnOrderPush">用户订单退货入库推送接口</a>
  * <a href="#ReturnOrderCallback">用户退货订单入库回调接口</a>
  * <a href="#ReturnOrderFailCallback">用户退货订单入库失败回调接口</a>
* 库存相关
  * <a href="#InventoryQuery">库存查询接口</a>
  * <a href="#InventoryAdjustment">库存调整接口</a>
  * <a href="#QueryPurchase">查询采购单入库时间接口</a>
  * <SPAN style="TEXT-DECORATION: line-through">批次库存查询接口(废弃)</SPAN>
  * <SPAN style="TEXT-DECORATION: line-through">批次库存同步接口(废弃)</SPAN>
* 商品资料相关
  * <a href="#GoodsInfoPush">商品资料推送接口</a>
  * <a href="#GoodsInfoQuery">商品资料查询接口</a>
  * <a href="#GoodsPacSpecificationPush">商品箱规推送接口</a>
  * <a href="#GoodsInfoUpload">商品资料上传接口</a>
  * <a href="#GoodsParseValidPeriod">商品效期解读接口</a>
  * <a href="#PacSpecAdjustNotify">仓库箱规重测通知接口</a>
  * <a href="#PacSpecPush">仓库箱规数据下发接口</a>
  * <a href="#PacSpecUpload">仓库箱规数据回传接口</a>
  * <a href="#SkuDifferenceAdjustNotify">商品长宽高重量差异重测通知接口</a>
  * <a href="#GoodsSuitComponentQuery">商品套装资料查询接口</a>
  * <SPAN style="TEXT-DECORATION: line-through">商品类目结构查询接口(废弃)</SPAN>
* 快速理货相关
    * <a href="#ReceiptGoodsOrderCallback">收货报告回调接口</a>
  * <a href="#ReceiptGoodsOrderAuditStatePush">收货报告审核结果推送</a>
  * <a href="#ReceiptGoodsOrderAbnormalTaskPush">异常任务处理意见推送</a>
  * <a href="#ReceiptGoodsOrderAbnormalTaskCallback">异常任务处理结果回调</a>
  * <a href="#StorageRejectAbnormalDetail">异常任务仓库驳回</a>
* 出库申请相关
    * <a href="#outboundApply">出库申请接口</a>
    * <a href="#outboundApplyResult">出库申请审核结果推送</a>
* 冻结解冻相关
    * <a href="#kaolaFreeze">冻结推送接口(考拉发起)</a>
    * <a href="#kaolaFreezeCallback">冻结回调接口</a>
    * <a href="#kaolaUnfreeze">解冻(考拉发起)</a>
    * <a href="#wmsFreeze">冻结申请接口(仓库发起)</a>


* 其他
  * <a href="#SkuDeclarationCallback">报关报检单号回传接口</a>
  * <a href="#PackVideoCallback">打包视频回传接口</a>
  * <a href="#DeclarationCallback">清关完成回调接口</a>
  * <a href="#storageCapacityCallback">库容信息回调接口</a>
  * <a href="#StorageAcsCallback">仓库回传运单和笼车关系给分拨中心接口</a>
  * <a href="#PushAcs">运单批次信息推送接口</a>
  * <a href="#countryms">原产国编码与原产国名对应关系</a>
  * <a href ="#declPort">清关口岸名称及对应代码</a>
  * 物流轨迹查询接口
  * 供应商全量库存同步接口
  * 地推考拉小店订单回调接口
  * <SPAN style="TEXT-DECORATION: line-through">SKU效期回传接口(废弃)</SPAN>
  * <SPAN style="TEXT-DECORATION: line-through">效期信息查询接口(废弃)</SPAN>


##通用参数定义

<a id="CommonRequestParam">通用请求参数</a>

注：以下通用请求参数均放在http请求的head参数中，业务参数序列化成Json对象放在POST请求的Body中。

Content-Type: application/json;charset=UTF-8

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
accesskey|String (不超过64个字符) |否|接入方唯一标识，接入时由考拉分配(服务商回调接口必填，考拉推送接口不带该参数)
wmsid   | String (不超过64个字符)  | 是 | WMS服务商在考拉系统中的代码，接入时由考拉分配
storageid | int | 是 | WMS服务商的仓库在考拉系统中的ID，接入时由考拉分配
merchantid|int|是|商户号(测试环境523代表自营，线上543代表自营)
sign | String（不超过2000个字符） | 是 | <a href="#encrypRSA ">rsa加密</a>，对body部分做加密,utf-8,sign做了16进制转换


<a id="CommonResponseParam">通用响应参数</a>


名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
success|boolean|是|是否调用成功
error_code|Integer|否|错误码
error_msg| String |否|错误描述

示例：

成功响应：
````json
{
  "success": true
}
````

失败响应：
````json
{
  "success":false,
  "error_code":1000,
  "error_msg":"签名错误"
}
````

## 批次相关

<a id="BatchInterpretation">批次相关概念</a>

批次属性：既维护商品批次库存粒度的属性，一个Sku不同批次属性的库存需要单独管理。考拉目前最多从5个批次属性角度维护商品的批次库存（详情见<a href="#BatchAttributeDefinition">批次属性定义</a>,后续可能会增加批次属性），其中采购单号（purchase_id）为必填项，其他4个未选填项。每个商品批次库存的最粗粒度只包含采购单号，最细粒度包含表格中的所有维度。一个商品需要哪些批次属性的管理被定义在商品信息中，通过商品资料的推送/查询接口与WMS同步。

批次号：批次号是用于维护一个Sku具有相同批次属性的库存的唯一标识。批次号由考拉系统进行生成和管理。WMS服务商在维护批次库存的时候需要通过<a href="#BatchNoApply">批次号申请接口</a>向考拉申请分配批次号，双方系统在后续的出入库接口中需要带上批次信息。

批次号的生成规则：考拉通过对批次属性Key和批次属性值排序之后进行hash算法生成的字符串。考拉保证一个Sku相同批次属性的库存具有相同的批次号。一个Sku不同的批次批次号是唯一的，不同的Sku批次号可能相同(hash冲突)。

<a id="BatchAttributeDefinition">批次属性定义</a>

批次属性 | 批次属性Key | 批次属性值类型 |必填|描述
------------- | ------------- | ------------- | ------------- | -------------
采购单号|purchase_id|String|是|入库类型是采购单入库的入库单号。调拨入库时的会在商品明细里面带上溯源信息标识原仓的采购入库单号，转入仓需要维护。
生产日期|production_date|String（不超过10个字符）|否|格式：yyyy-MM-dd 
失效日期|expiration_date|String（不超过10个字符）|否|格式：yyyy-MM-dd
生产批次|production_batch|String（不超过64个字符）|否|由生产厂家提供
原产国代码|origin_country|String（不超过5个字符）|否|国别地区报关代码表 3位数字代码

<a id="SkuBatchAttribute">商品批次属性对象模型(SkuBatchAttribute)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id|String (不超过64个字符)|是|SkuId
batch_no|String (不超过64个字符)|否|批次号 wms请求/查询批次号时由考拉返回
purchase_id|String|是|采购入库单号 采购单号为批次属性唯一必填字段
production_date|String（不超过10个字符）|否|格式：yyyy-MM-dd 
expiration_date|String（不超过10个字符）|否|格式：yyyy-MM-dd
production_batch|String（不超过64个字符）|否|由生产厂家提供
origin_country|String（不超过5个字符）|否|二位国家字母代码

<a id="BatchNoApply">批次号申请接口（WMS服务商 -> 考拉）</a>

请求URI：/wms/batch/apply

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_details|List\<<a href="#SkuBatchAttribute">SkuBatchAttribute</a>\>|是|需要生成批次的Sku批次属性列表

示例：

````json
{
  "sku_details":[
    {
      "sku_id":"34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
      "purchase_id":"1234",
      "production_date":"2018-05-28",
      "expiration_date":"2018-09-28",
      "production_batch":"NO-123678"
    }
  ]
}
````

响应参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_details|List\<<a href="#SkuBatchAttribute">SkuBatchAttribute</a>\>|是|已经生成批次的Sku批次属性列表

示例：

````json
{
  "success": true,
  "sku_details": [{
    "sku_id": "34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
    "batch_no": "sdkhcskncdksnkjsnvll",
    "purchase_id": "1234",
    "production_date": "2018-05-28",
    "expiration_date": "2018-09-28",
    "production_batch": "NO-123678"
  }]
}
````

<a id="BatchAttributeQuery">批次属性批量查询接口（WMS服务商 -> 考拉）</a>

请求URI：/wms/batch/query

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_details|List\<<a href="#SkuBatchAttribute">SkuBatchAttribute</a>\>|是|需要查询的批次号列表

示例：

````json
{
  "sku_details":[
    {
      "sku_id":"34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
      "batch_no":"sdkhcskncdksnkjsnvll"
    }
  ]
}

````

响应参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_details|List\<<a href="#SkuBatchAttribute">SkuBatchAttribute</a>\>|是|Sku批次属性列表

示例：

````json
{
  "success": true,
  "sku_details": [{
    "sku_id": "34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
    "batch_no": "sdkhcskncdksnkjsnvll",
    "purchase_id": "1234",
    "production_date": "2018-05-28",
    "expiration_date": "2018-09-28",
    "production_batch": "NO-123678"
  }]
}
````

##入库单场景

<a id="InboundPush">入库单推送 (考拉 -> WMS服务商)</a>


请求URI：由WMS服务商定义

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
inbound_no|String (不超过100个字符)|是|入库单号 采购入库时是采购单号，调拨入库时是调拨单号，TC转运RDC时是子交货单号
purchase_id|Long|否|交货单号信息 TC转运RDC时填写，并用此字段申请批次号
inbound_type|int|是|入库单类型 0:采购入库 1:调拨入库 2:普通入库单 4:TC预约单 5:TC转运RDC
contract_no|String (不超过128个字符)|否|合同编号
transport\_order\_id|String (不超过200个字符)|否|提单号
expect\_arrival\_time|String (不超过19个字符)|否|预计到货时间 格式：yyyy-MM-dd HH:mm:ss
currency_type| Integer| 否 |货币类型
supplier_id| Integer |否|供应商在考拉系统中的Id
is\_direct\_supplier| Integer| 否|区分商品是否为直采，0-扫货，1-直采
sku_details|List\<<a href="#SkuDetail" target="_self">SkuDetail</a>\>|是|SKU出入库明细
remark|String (不超过200个字符)|否|备注
carton_details|List\<<a href="#CartonDetails" target="_self">CartonDetails</a>\>|是|TC预约单 场景 装箱详情
is_allocation_out|int |是|是否需要调拨出库 0：需要 1：不需要

示例：

````json
{
  "inbound_no": "676899",
  "inbound_type": 0,
  "contract_no": "1232323",
  "transport_order_id": "1232323",
  "expect_arrival_time": "2018-09-10 10:23:56",
  "remark": "备注",
  "is_allocation_out":0,
  "sku_details": [{
    "sku_id": "34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
    "good_count": 10,
    "bad_count": 10,
    "primary_defective_count": 10,
    "secondary_defective_count": 10,
    "advent_count": 10,
    "batch_detail": [{
        "batch_no": "6e119db085fb0045f9224cbdf7de9f1a",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      },
      {
        "batch_no": "4d45c03b678c12e2487fb8b20c673ba0",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      }
    ],
    "trace_detail": [{
        "inbound_no": "714721",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      },
      {
        "inbound_no": "359102",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      }
    ]
  }]
}
````

<a id="InboundCancel">入库单取消 (考拉 -> WMS服务商)</a>


请求URI：由WMS服务商定义

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
inbound_no|String (不超过100个字符)|是|入库单号
inbound_type|int|是|入库单类型 0:采购入库 1:调拨入库 2:普通入库单 4:TC预约单

示例：

````json
{
  "inbound_no":"",
  "inbound_type":0
}
````

<a id="InboundCallback">入库单回调 (WMS服务商 -> 考拉)</a>


请求URI：/wms/inbound/callback

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
inbound_no|String (不超过100个字符)|是|入库单号
inbound_type|int|是|入库单类型 0:采购入库 1:调拨入库 2:普通入库单 4:TC预约单
remark|String (不超过200个字符)|否|备注
arrival\_begin\_time| String (不超过19个字符) |否|入库开始时间 格式：yyyy-MM-dd HH:mm:ss
arrival\_end\_time| String (不超过19个字符) |否|入库结束时间 格式：yyyy-MM-dd HH:mm:ss
sku_details|List\<<a href="#SkuDetail" target="_self">SkuDetail</a>\>|是|SKU入库明细
sku\_volume\_infos|List\<<a href="#SkuVolumeInfo" target="_self">SkuVolumeInfo</a>\>|否|SKU体积信息 POP入仓必填

示例：

````json
{
  "inbound_no": "674555",
  "inbound_type": 0,
  "remark": "",
  "arrival_begin_time": "2018-05-28 12:23:56",
  "arrival_end_time": "2018-09-12 12:23:56",
  "sku_details": [{
    "sku_id": "34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
    "good_count": 10,
    "bad_count": 10,
    "primary_defective_count": 10,
    "secondary_defective_count": 10,
    "advent_count": 10,
    "batch_detail": [{
        "batch_no": "6e119db085fb0045f9224cbdf7de9f1a",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      },
      {
        "batch_no": "4d45c03b678c12e2487fb8b20c673ba0",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      }
    ],
    "trace_detail": [{
        "inbound_no": "714721",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      },
      {
        "inbound_no": "359102",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      }
    ]
  }],
  "sku_volume_infos": [{
    "sku_id": "34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
    "weight": 8,
    "depth": 9,
    "width": 10,
    "height": 12,
    "capacity_type": "S"
  }]
}
````

<a id = "IsAllocationOutPush">是否需要越库</a>

请求URI：

请求参数

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
inbound_no | String |是|入库单号
is_allocation_out | int | 是 | 是否需要调拨出库 0：需要 1：不需要

````
{
  "inbound_no": "123456",
  "is_allocation_out":0
}
````
响应参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
inbound_no | String |是|入库单号
result | int | 是|0允许更新 1不允许更新
````
{
  "inbound_no": "123456",
  "result":1,
}
````

<a id = "stockInNotify">到库通知</a>

请求URI：/wms/purchase/arrival/notify  

请求参数

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
purchase_order_id| Long|是|入库单号

````
{
  "purchase_order_id": 123456,
}
````


<a id="SkuVolumeInfo">商品体积数据模型(SkuVolumeInfo)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id|String (不超过64个字符)|是|仓库SkuId
weight|int|是|商品重量 单位:克
depth|int|是|商品长度 单位:毫米
width|int|是|商品宽度 单位:毫米
height|int|是|商品高度 单位:毫米
capacity_type|String (不超过1个字符)|否|POP必填 体积类型:(S \| M \| L)

<a id="InboundConfirm">入库单确认入库 (考拉 -> WMS服务商)</a>


请求URI：由WMS服务商定义

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
inbound_no|String (不超过100个字符)|是|入库单号
inbound_type|int|是|入库单类型 0:采购入库 1:调拨入库 2:普通入库单
stock_in_time|long|是|采购入库入库时间

示例：

````json
{
  "inbound_no": "",
  "inbound_type": 0,
  "stock_in_time": 1550640913000

}
````

##出库单场景
<a id="OutboundPush">出库单推送</a>


请求URI：由WMS服务商定义

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
outbound_no|String (不超过100个字符)|是|出库单号
outbound_type|int|是|出库单类型 1:提货出库 2:分销出库 3:转仓出库 5:退货供应商 6:POP提货 7:次品报废 8:TC转运RDC, 11:调拨出（只针对大泰坦）
is_dispatched|ini|条件必填|分销出库时必填,是否配送 0:不配送 1:配送
contacts|String|否|出库联系人
phone| String |否|出库联系人电话
address|String|否|配送地址
inbound_no |String (不超过100个字符)|否|转出仓的采购入库单号（TC场景）
total\_advice\_count|int|否|总出库单数（TC场景）
advice_id|String|否|转运建议ID（TC场景）
remark|String (不超过200个字符)|否|备注
in_storage_id|long|否|转入仓仓库id,转仓单必填
in_storage_name|String (不超过512个字符)|否|转入仓仓库名称,转仓单必填
sku_details|List\<<a href="#SkuDetail" target="_self">SkuDetail</a>\>|是|SKU出入库明细
carton_details|List\<<a href="#CartonDetails" target="_self">CartonDetails</a>\>|否|TC 出库单 场景 装箱详情

示例：

````json
{
  "outbound_no": "ZC273686",
  "outbound_type": 3,
  "is_dispatched": 0,
  "contacts": "赵XX",
  "phone": "13988888888",
  "address": "浙江省杭州市滨江区网商路599号",
  "inbound_no": "674555",
  "total_advice_count": 100,
  "advice_id": "123232",
  "remark": "备注",
  "sku_details": [{
    "sku_id": "34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
    "good_count": 10,
    "bad_count": 10,
    "primary_defective_count": 10,
    "secondary_defective_count": 10,
    "advent_count": 10,
    "batch_detail": [{
        "batch_no": "6e119db085fb0045f9224cbdf7de9f1a",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      },
      {
        "batch_no": "4d45c03b678c12e2487fb8b20c673ba0",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      }
    ],
    "trace_detail": [{
        "inbound_no": "714721",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      },
      {
        "inbound_no": "359102",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      }
    ]
  }]
}
````


<a id="OutboundCancel">出库单取消 (考拉 -> WMS服务商)</a>


请求URI：由WMS服务商定义

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
outbound_no|String (不超过100个字符)|是|出库单号
outbound_type|int|是|出库单类型 1:提货出库 2:分销出库 3:转仓出库 5:退货供应商 6:POP提货 7:次品报废 8:TC转仓出库 11:调拨出（只针对大泰坦）

示例：

````json
{
  "outbound_no": "ZC273686",
  "outbound_type": 3
}

````

<a id="OutboundCallback">出库单回调 (WMS服务商 -> 考拉)</a>


请求URI：/wms/outbound/callback

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
outbound_no|String (不超过100个字符)|是|出库单号
cainiao_store_code|String|否|菜鸟仓库code（菜鸟仓必填）
outbound_type|int|是|出库单类型 1:提货出库 2:分销出库 3:转仓出库 5:退货供应商 6:POP提货 7:次品报废 8:TC转仓出库 11:调拨出库
outbound_status|int|否|10打托完成 20部分发运 30已发运(回传出库单状态时必填)
remark|String (不超过200个字符)|否|备注
sku_details|List\<<a href="#SkuDetail" target="_self">SkuDetail</a>\>|是|SKU出库明细
loading_details|List\<<a href="#LoadingDetails" target="_self">LoadingDetails</a>\>|否|装载清单，调拨出库回传装载计划用
loading_count|int|否|总装载单数量，回传最后一个装载单时，outbound_status传30，同时传入loading_count，考拉据此判断已全部接收
````json
{
  "outbound_no": "ZC273686",
  "cainiao_store_code": "xxx",
  "outbound_type": 3,
  "outbound_status": 10,
  "remark": "备注",
  "sku_details": [{
    "sku_id": "34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
    "auction_id": 12345567,
    "good_count": 10,
    "bad_count": 10,
    "primary_defective_count": 10,
    "secondary_defective_count": 10,
    "advent_count": 10,
    "batch_detail": [{
      "batch_no": "6e119db085fb0045f9224cbdf7de9f1a",
      "good_count": 10,
      "bad_count": 10,
      "primary_defective_count": 10,
      "secondary_defective_count": 10,
      "advent_count": 10
    }, {
      "batch_no": "4d45c03b678c12e2487fb8b20c673ba0",
      "good_count": 10,
      "bad_count": 10,
      "primary_defective_count": 10,
      "secondary_defective_count": 10,
      "advent_count": 10
    }],
    "trace_detail": [{
      "inbound_no": "714721",
      "good_count": 10,
      "bad_count": 10,
      "primary_defective_count": 10,
      "secondary_defective_count": 10,
      "advent_count": 10
    }, {
      "inbound_no": "359102",
      "good_count": 10,
      "bad_count": 10,
      "primary_defective_count": 10,
      "secondary_defective_count": 10,
      "advent_count": 10
    }]
  }],
  "loading_details": [{
    "loading_no": "xxx",
    "pallet_details": [{
      "pallet_no": "6e119db085fb0045f9224cbdf7de9f1a",
      "carton_details": [{
        "carton_no": "xxx",
        "weight": "xxx",
        "volume": "xxx",
        "damage_identification": 1,
        "sku_details": []
      }]
    }]
  }],
  "loadingCount": 2
}
````

<a id="OutboundConfirm">出库单确认入库 (考拉 -> WMS服务商)</a>


请求URI：由WMS服务商定义

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
outbound_no|String (不超过100个字符)|是|出库单号
outbound_type|int|是|出库单类型 1:提货出库 2:分销出库 3:转仓出库 5:退货供应商 6:POP提货 7:次品报废 8:TC转仓出库

示例：

````json
{
  "outbound_no": "ZC273686",
  "outbound_type": 3
}

````

##盘点单场景

<a id="CheckCallback">盘点单回调 (WMS服务商 -> 考拉)</a> 


请求URI：/wms/check/callback

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
check_no|String (不超过100个字符)||盘点单号(WMS需保证不同WMS唯一性)
check_type|int|是|0:盘盈 1:盘亏
remark|String|否|备注
sku_details|List\<<a href="#SkuDetail" target="_self">SkuDetail</a>\>|是|SKU出入库明细

示例：

````json
{
  "check_no": "stockloss20180923",
  "check_type": 1,
  "remark": "盘亏备注",
  "sku_details": [{
    "sku_id": "34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
    "good_count": 10,
    "bad_count": 10,
    "primary_defective_count": 10,
    "secondary_defective_count": 10,
    "advent_count": 10,
    "batch_detail": [{
      "batch_no": "6e119db085fb0045f9224cbdf7de9f1a",
      "good_count": 10,
      "bad_count": 10,
      "primary_defective_count": 10,
      "secondary_defective_count": 10,
      "advent_count": 10
    }, {
      "batch_no": "4d45c03b678c12e2487fb8b20c673ba0",
      "good_count": 10,
      "bad_count": 10,
      "primary_defective_count": 10,
      "secondary_defective_count": 10,
      "advent_count": 10
    }],
    "trace_detail": [{
      "inbound_no": "714721",
      "good_count": 10,
      "bad_count": 10,
      "primary_defective_count": 10,
      "secondary_defective_count": 10,
      "advent_count": 10
    }, {
      "inbound_no": "359102",
      "good_count": 10,
      "bad_count": 10,
      "primary_defective_count": 10,
      "secondary_defective_count": 10,
      "advent_count": 10
    }]
  }]
}
````

## 理货报告场景

<a id ="TallyStatusCallback">理货报告状态回传接口(WMS服务商 -> 考拉)</a>
 

请求URI：/wms/tally/statusCallback

场景说明：pop入仓(merchantId 不等于 543(测试环境523))不支持理货

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
storage\_tally\_num|String（不超过64个字符）|是|仓库理货单号
purchase_ids|List\<Long\>|否|理货单中采购单id集合，如果是转仓理货该字段不传
bill_no| String（不超过128个字符） |否|提运单号
arrival_time| String（不超过19个字符） |否|到货时间 格式：yyyy-MM-dd HH:mm:ss
unload_time| String（不超过19个字符） |否|卸货时间 格式：yyyy-MM-dd HH:mm:ss
tally\_start\_time | String（不超过19个字符） |否|理货开始时间 格式：yyyy-MM-dd HH:mm:ss
tally\_end\_time| String（不超过19个字符） |否|理货结束时间 格式：yyyy-MM-dd HH:mm:ss
tally_company| String（不超过200个字符） |否|理货公司
declare_company| String（不超过200个字符） |否|报关公司
declare\_start\_time| String（不超过19个字符） |否|报关开始时间 格式：yyyy-MM-dd HH:mm:ss
declare\_end\_time| String（不超过19个字符） |否|报关结束时间 格式：yyyy-MM-dd HH:mm:ss
stock\_start\_time| String（不超过19个字符） |否|上架开始时间 格式：yyyy-MM-dd HH:mm:ss
stock\_end\_time| String（不超过19个字符） |否|上架结束时间 格式：yyyy-MM-dd HH:mm:ss
status|int|是|理货状态 货物到仓：100 卸货完成：101 理货开始：200 理货结束：201 报关开始：300 报关结束：301 上架开始：400 上架结束：401
tally_type|int|否|理货类型 0:采购单理货 1:转仓理货 2:TC理货 采购单理货可以不填该字段

示例：

````json
{
  "storage_tally_num": "SOT161020003",
  "purchase_ids": [123434, 434353],
  "bill_no": "CS333333YD",
  "arrival_time": "2018-02-13 10:45:34",
  "unload_time": "2018-02-13 10:45:34",
  "tally_start_time": "2018-02-13 10:45:34",
  "tally_end_time": "2018-02-13 10:45:34",
  "tally_company": "考拉",
  "declare_company": "考拉",
  "declare_start_time": "2018-02-13 10:45:34",
  "declare_end_time": "2018-02-13 10:45:34",
  "stock_start_time": "2018-02-13 10:45:34",
  "stock_end_time": "2018-02-13 10:45:34",
  "status": 200,
  "tally_type": 1
}
````

<a id ="TallyDetailCallback">理货报告详情回传接口(WMS服务商 -> 考拉)</a>

请求URI：/wms/tally/detailCallback

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
storage\_tally\_num|String|是|仓库理货单号
tally_type|int|否|理货类型 0:采购理货 1:转仓理货 2.TC理货 采购理货可以不填该字段
purchase\_tally\_infos|List\<<a href="#TallInfo">TallInfo</a>\>|是|理货详情

示例：

````json
{
  "storage_tally_num": "SOT161020003",
  "tally_type": 1,
  "purchase_tally_infos": [{
    "purchase_order_id": 123434,
    "product_cn_name": "商品中文名称",
    "sku_id": "34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
    "actual_material_num": "23244343",
    "purchase_material_num": "23244343",
    "actual_bar_code": "23244343",
    "sku_bar_code": "23244343",
    "unit": "个",
    "good_count": 10,
    "bad_count": 2,
    "total_count": 21,
    "reject_count": 0,
    "diff_types": [100, 101, 102],
    "packing_list_pn": "csdcsdcdscd",
    "weight": 3.7,
    "length": 2.4,
    "width": 8.9,
    "height": 7.8,
    "desc_pic_url": ["http://www.163.com", "http://www.126.com"],
    "pic_problem_desc": "描述",
    "goods_transfer_no": "ZC1223224",
    "expiry_infos": [{
      "batch_no": "2324243",
      "production_date": "2018-09-18",
      "expiry_date": "2018-09-18",
      "good_count": 10,
      "bad_count": 2,
      "remark": "备注"
    }]
  }]
}
````

<a id ="TallyResultPush">理货报告审核状态结果推送接口(考拉 -> WMS服务商)</a>


请求URI：由WMS服务商定义

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
storage\_tally\_num|String|是|仓库理货单号
status|int|是|1:审核通过 2:审核驳回
data|String|否|扩展信息
示例：

````json
{
  "storage_tally_num": "SOT161020003",
  "status": 1,
  "data": "审核通过"
}
````

<a id="TallInfo">理货报告详情模型(TallInfo)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
purchase\_order\_id|Long|否|采购单id，转仓理货不填该字段，转仓理货填下面的goods\_transfer\_no,新到货商品没有采购单Id的可以使用之前已存在的某个采购单Id
product\_cn\_name|String|是|商品中文名称
sku_id|String|是|SkuId
actual\_material\_num|String|否|实际料号
purchase\_material\_num|String|否|采购单料号
actual\_bar\_code|String|是|实物条码
sku\_bar\_code|String|是|sku条码
unit|String|是|最小售卖单位
good_count| Integer |是|良品数量
bad_count| Integer |是|次品数量
primary_defective_count| Integer |是|一级残次数量
secondary_defective_count| Integer |是|二级残次数量
advent_count| Integer |是|临期品数量
total_count| Integer |是|合计数量
reject_count| Integer |是|拒收数量
diff_types|List\<Integer\>|否|差异或到货问题描述类型：100：质量问题，101：效期问题，102：到货异常，103：数据不符，104：箱单不符，105：包装问题
packing\_list\_pn|String|否|箱单PN
weight|float|是|重量(g)
length| float |否|长(cm)
width| float |否|宽(cm)
height| float |否|高(cm)
desc\_pic\_url|List\<String\>|否|照片
pic\_problem\_desc|String|否|图片问题描述
goods\_transfer\_no|String|否|转仓单号
expiry_infos|List\<<a href="#TallExpiryInfo">TallExpiryInfo</a>\>|废弃|理货效期明细

<a id="TallExpiryInfo">理货报告效期详情模型(TallExpiryInfo)</a>
 
名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
batch_no|String|是|批次号
production_date| String |否|生产日期
expiry_date| String |否|失效日期
good_count|int|是|良品数量
bad_count| int |是|次品数量
remark| String |否|备注


## 质检报告场景

<a id ="QualityReportPush">质检报告推送接口(考拉 -> WMS服务商)</a>


请求URI：由WMS服务商定义

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
purchase_id|String|是|采购单号
qc_id|String|是|QC单号目前和采购单号一致
remark|String|是|备注
inventory|List\<<a href="#QualityReportDetail">QualityReportDetail</a>\>|是|质检报告详情

示例：

````json
{
  "purchase_id": 232342,
  "qc_id": 232342,
  "remark": "备注",
  "inventory": [{
    "sku_id": "34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
    "from_qty_grade": "A",
    "to_qty_grade": "B",
    "count": 10
  }]
}
````


<a id ="QualityReportDetail">质检报告详情模型(QualityReportDetail)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id|String|是|采购单号
from\_qty\_grade|String|是|源质量等级 A:次品 B:二级残次 C:一级残次 D:临期品 E:良品
to\_qty\_grade|String|是|目的质量等级 A:次品 B:二级残次 C:一级残次 D:临期品 E:良品
count|int|是|数量


## 用户订单出库场景


<a id="UserOrderPush">用户订单推送接口(考拉 -> WMS服务商)</a>


请求URI：由WMS服务商定义

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
order\_id| String ||订单号
payment\_id| String ||支付单号
pay\_method\_id|int||支付方式 网易宝跨境,支付宝跨境 etc的int值
purchaser\_acount| String ||购买人帐号
buyer\_name| String ||购买人姓名
purchaser\_tel| String ||购买人联系方式
purchaser\_address| String ||购买人地址
coupon\_amount|BigDecimal||使用的优惠券金额 单位：元 币种：人民币 
total\_count|int||商品总件数
order\_create\_time| String ||下单时间 格式：yyyy-MM-dd HH:mm:ss
pay\_time| String ||支付时间 格式：yyyy-MM-dd HH:mm:ss
shop\_id| String ||第三方在网仓注册的店铺ID
transport\_service\_code| String ||物流公司编码，SF，ZTO，EMS等用于面单打印 见物流公司编码表
transport\_order\_id| String ||物流单号
clear\_transport\_service\_code | String |否|国际物流公司编码，SF，ZTO，EMS，三段式（仓，清，配分离）的情况下用于WMS判断交接方，不能用于面单打印
logis\_company\_id|int||物流企业id，用于与mm对接的同步物流状态接口
receiver\_id| String ||RSA加密的身份证号
id\_pics|List\<String\>||加密的身份证正反面照片URL
receiver\_zip| String ||收件人邮编
receiver\_province| String ||收件人省份
receiver\_city| String ||收件人城市
receiver\_county| String ||收件人县区
receiver\_address| String ||收件人地址
receiver\_name| String ||收件人姓名
receiver\_mobile| String ||收件人手机
receiver\_phone| String ||收件人固定电话
logistic\_mark| String ||快递公司大头笔
owner\_type|int||渠道信息
channel\_id| String ||渠道Id
channel\_name| String ||渠道名称
main\_goods\_name| String ||主商品名称
neutral\_package|int||包装类型 0：海淘 1代表中性包装 2拼团包装 3考拉工厂店包装 4礼盒包装 5美学包装 6考拉之星包装 60线下店 61企业购
remark| String ||订单备注 目前为预留字段
goods\_delcare\_id| String ||个人物品申报单预录入号码(清单编号)
customs\_release\_method| String ||海关放行、查验代码 POP统一查验:500，放行:800
order\_goods\_amount| BigDecimal ||订单货款 单位：元 币种：人民币 杭州秀品保税仓使用
order\_total\_amount| BigDecimal ||订单实付金额 单位：元 币种：人民币 杭州秀品保税仓使用
order\_tax\_amount| BigDecimal ||订单税款 单位：元 币种：人民币 杭州秀品保税仓使用
logistic\_condition|int||物流标记，0：普通 1：次日达标记
logistic\_type|int||自选物流标记，0：没有自选物流，1：有自选物流
pay\_info|<a href="#OrderPayInfo"> OrderPayInfo </a>||支付相关信息 个人物品清关时必填
net\_weight|BigDecimal||净重（ 理论重量） 单位：千克
order\_items|List\<<a href="#OrderItem">OrderItem</a>\>||商品明细
pack\_mats|List\<<a href="#OrderPackMatsDetail">OrderPackMatsDetail</a>\>||包材推荐信息
import\_type|int||进口类型
fee\_info|<a href="#OrderFeeInfo">OrderFeeInfo</a>||费用信息
decl\_port| String ||清关口岸代码
invoice\_flags|List<<a href="#OrderInvoiceFlag">OrderInvoiceFlag</a>>||发票数据
merchant\_id|int||商家id
e\_storage\_no| String ||给中外运使用的, value="netease", 中外运使用该字段+stock_id来标识客户
bargain\_currency| String ||币种编码, 中外运专用字段
supply\_channel| String ||中外运专用
source\_value|String||溯源码值
source\_graph\_value| String ||溯源码图值
last\_out\_time|String|否|应发货时间 格式：yyyy-MM-dd HH:mm:ss
order\_collect\_time|String|否|应揽收时间 格式：yyyy-MM-dd HH:mm:ss
shunt|String|否|订单分流信息
aging\_product\_name|String|否|时效产品名称
warehouse\_production\_priority|int|否|仓库生产优先级
ebp\_code|String|否|电商平台编码
ebp\_name|String|否|电商平台名字
ebc\_code|String|否|电商企业编码
ebc\_name|String|否|电商企业名字
assure\_code|String|否|担保企业代码
ebp\_ciq\_code|String|否|电商平台国检编码
ebp\_ciq\_name|String|否|电商平台国检名称
pre\_sale|Integer|否|是否是预售订单，0-否，1-是(POP认证仓使用)(废弃)
declare\_order\_id|String|否|申报订单号(外部平台申报订单号)
logis\_declare\_code|String|否|物流企业代码（总署海关备案编码）
logis\_declare\_name|String|否|物流企业名称（总署海关备案编名称）
distribution_order_id|String|否|分销订单号
production_modes|int|否|生产模式 0:toC订单（默认） 1:toB订单
distribution_models|int|否|配送方式 10:自提 20:考拉承运
deliver_priority_code|int|否|发货优先级 1表示不需要优先发货，2表示需要优先发货，默认值为1

<a id="UserOrderCancel">用户订单取消接口(考拉 -> WMS服务商)</a>


请求URI：由WMS服务商定义

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
order\_id| String |是|订单号

<font color="red">关于订单取消的说明（重要）：</font>

  考拉调用WMS接口示例：
  {
    "order_id":"test_order_id",    // 订单号
  }
  WMS同步返回是否取消：
  {
    "success":true/false,
    "error_code":wms返回的错误码,0(默认值):接口正常;10:业务异常-已打包不能取消;11:业务异常-已出库不能取消;20:系统异常-wms系统内部异常，取消失败 //int 类型
    "error_msg":"失败原因"
  }
  此处的『失败原因』请第三方WMS结合自身系统及仓库实操提供考拉一份列表
  常见的原因如：订单已打包；不存在的订单号
  特别说明①
  如果考拉发起取消订单请求，WMS系统应首先检查此订单是否已经被取消了，若已经取消，直接返回true即可：
  {
    "success":true,
    "error_msg":"重复取消订单"
  }
  特别说明②
  一旦订单取消，WMS系统应立即释放锁定库存，并停止对此订单的后续操作
  特别说明③
  如果仓库系统不存在的订单，接收到了取消请求，也需要返回成功
  {
    "success":true,
    "error_msg":"订单不存在"
  }
  特别说明④
  有极小概率会出现先推送取消再推送订单情况，需校验推送订单是否是已取消订单，如果是则推送订单的请求直接返回false即可。

<a id="UserOrderModify">用户订单修改接口(考拉 -> WMS服务商)</a>


请求URI：由WMS服务商定义

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
order_id| String |是|订单号
receiver_zip| String |是|收件人邮编
receiver_province| String |是|收件人省份
receiver_city| String |是|收件人城市
receiver_county| String |是|收件人县区
receiver_address| String |是|收件人地址
receiver_id| String |是|RSA加密的身份证号
receiver_name| String |是|收件人姓名
receiver_mobile| String |是|收件人手机
receiver_phone| String |是|收件人固定电话

<a id="UserOrderCallback">用户订单出库回调接口(WMS服务商 -> 考拉)</a>


请求URI：/wms/userorder/callback

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
order_id| String |是|订单号
order_status|int|是|订单状态  50：打单 100：分拣 200：打包 300：发货 400：分拣缺货 500：海关扣留
weight|float|否|包裹重量 发货（300）时必填 单位：克
domestic\_weights|List\<Float\>|否|包裹重量列表 发货（300）时需要返回包裹实际重量 单位：克 多包裹场景必填
transport\_service\_code|String|否|物流公司编码 仓配一体发货（300）时必填
transport\_service\_code\_list|List\<String\>|否|物流公司编码列表 仓配一体发货（300）且多包裹场景时必填
transport\_order\_id| String |否|物流单号 仓配一体发货（300）时必填 
transport\_order\_id\_list|List\<String\>|否|物流单号列表 仓配一体发货（300）且多包裹场景时必填
receiver_zip| String |否|收件人邮编
receiver_province| String |否|收件人省份
receiver_city| String |否|收件人城市
receiver_county| String |否|收件人县区
receiver_address| String |否|收件人地址
receiver_name| String |否|收件人姓名
receiver_mobile| String |否|收件人手机
receiver_phone| String |否|收件人固定电话
merchant\_id|int|否|商家id 发货（300）时必填
op_time|String|是|实际操作时间 格式：yyyy-MM-dd HH:mm:ss
package\_material\_list|List\<<a href="#OrderPackageMaterial">OrderPackageMaterial</a>\>|否|订单包材费列表
surcharge_list|List\<<a href="#Surcharge">Surcharge</a>\>|否|订单额外附加费编码列表
order_items|List\<<a href="#UserOrderSkuDetail">UserOrderSkuDetail</a>\>|否|物品清单，发货（300）时需要填写物品列表，其他子状态不需要
lack_items|List\<<a href="#OrderLackDetail">OrderLackDetail</a>\>|否|缺货详细清单，分拣缺货（400）时需要填写物品列表，其他子状态不需要
declare_port_name|String|否|出区报关口岸 POP认证仓必填
declare_port|String|否|出区报关口岸编码(<a href="#declPort">清关口岸编码</a>) POP认证仓必填
exit_declare_no|String|否|出区申报单号(清单编号) POP认证仓必填
trace\_code\_url|String|否|溯源码链接（宁波大仓使用）

<a id ="OrderPayInfo"> 订单推送支付信息模型(OrderPayInfo)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
payment_id|String||支付交易号 支付公司提供
payment\_company\_name| String ||支付企业名称
platform_domain| String ||电商平台域名
platform_id| String ||电商平台编号
platform_name| String ||电商平台名称
pay_amount|BigDecimal||支付金额 单位：元 币种：通常为人民币
pay\_currency\_code|String||支付币制代码
pay\_rmb\_amount| BigDecimal ||人民币金额 单位：元

<a id ="OrderItem">订单推送商品对象模型(OrderItem)</a>
 
名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id|String (不超过64个字符)|是|SkuId
product_no|String (不超过100个字符)|否|海关备案料号
qty|int||数量
weight|float|否|重量 单位：克
unit_price|BigDecimal|否|单价 单位：元
unit\_price\_aliases|BigDecimal|否|单价别名 单位：元
code_ts|String (不超过60个字符)|否|行邮税号
origin_country|String（不超过5个字符）|否|原产国代码
hs_code|String (不超过128个字符)|否|海关HS编码
goods_name|String (不超过100个字符)|否|商品名称
goods\_english\_name|String (不超过500个字符)|否|商品英文名称
goods_model|String (不超过200个字符)||商品规格、型号
declare\_goods\_unit|String (不超过100个字符)|否|申报计量单位编码
declare\_goods\_count|BigDecimal|否|申报数量
first_unit|String (不超过255个字符)|否|第一单位编码
first_count| BigDecimal |否|第一数量
second_unit|String (不超过255个字符)|否|第二单位编码
second_count| BigDecimal |否|第二数量
goods_order|int|否|商品在订单中的顺序(仓库申报必填)
unit|String (不超过100个字符)|否|商品的申报计量单位 
qty_grade|String (不超过2个字符)|否|质量等级 A：次品 B：二级残次 C：一级残次 D：临期品 E：良品 F：退货品
goods\_real\_time\_cost| BigDecimal |否|实时成本 RSA加密 币种：人民币 单位：元
batch_detail|List\<<a href="#BatchDetail" target="_self">BatchDetail</a>\>|否|出入库批次明细
order\_detail\_tax|BigDecimal|否|订单明细税额 上海保税仓使用
seq\_no|String|否|备案商品序号
barcode|String|否|商品条码
gross\_weight|BigDecimal|否|毛重 单位：千克
net\_weight|BigDecimal|否|净重 单位：千克
sub\_sku|String|否|套装商品的成分商品信息
gname|String|否|金二系统备案的商品名称





<a id ="OrderPackMatsDetail">订单推送包材推荐对象模型(OrderPackMatsDetail)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
box_pn|String||纸箱型号
box_name|String||纸箱名称
pack\_goods\_infos|List\<<a href="#OrderPackGoodsInfo">OrderPackGoodsInfo</a>\>||包材对应的商品详情

<a id ="OrderPackGoodsInfo">订单推送包材中的商品对象模型(OrderPackGoodsInfo)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id|String (不超过64个字符)|是|SkuId
qty|int|是|商品数量

<a id ="OrderFeeInfo">订单推送费用对象模型(OrderFeeInfo)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
tax| String ||订单对应产生的税费 币种: 人民币 单位:元
freight| String ||运费 币种: 人民币 单位:元
insurance| String ||保费 币种: 人民币 单位:元
deduction_amount| String ||购抵扣金额 币种: 人民币 单位:元
deduction_note|String||抵扣金额说明抵扣金额为0时填”无”，String类型

<a id ="OrderInvoiceFlag">订单推送发票对象模型(OrderInvoiceFlag)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sellerTaxName|String|是|销方税号名称(注意这里是驼峰的)
num|int|是|发票数量

<a id ="OrderPackageMaterial">订单出库运单包材对象模型(OrderPackageMaterial)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
billno|String|是|运单号
order\_package\_material\_list|List\<<a href="#PackageMateria">PackageMateria</a>\>|是|

<a id ="PackageMateria">订单出库包材对象模型(PackageMateria)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
package\_material\_code|String|是|包材编码
package\_material\_num|int|是|包材使用的数量

<a id ="Surcharge">订单出库额外附加费模型(Surcharge)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
surcharge_code|String|是|额外费用编码
surcharge_num|int|是|额外费用数量

<a id ="OrderLackDetail">订单出库缺货对象模型(OrderLackDetail)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id|String (不超过64个字符)|是|SkuId
count|int|是|缺货数量
reason|int|是|缺货原因 1：实物缺货 2：商品质量问题 3：效期问题 4：盘亏不及时 5：其他
responsibility|int|是|责任方 1：仓库 2：非仓库
remark|String|否| 其他原因 reason = 5 时必填

<a id ="UserOrderSkuOriginDetail">订单出库商品溯源模型(UserOrderSkuOriginDetail)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
purchase_id|String (不超过64个字符)|是|入库单号 订单出库溯源场景下既采购单号，POP认证仓无采购单默认传 -1
batch_id|String|是|批次id 仓库定义的批次号
expire_date|String|是|失效日期 格式：yyyy-MM-dd
count|int|是|当前采购单下，批次下商品的数量
origin_country|String|否|原产国代码(<a href="#countryms">原产国代码与原产国名称对应关系</a>) POP认证仓必填
start_port|String|否|起运港(港口城市名) POP认证仓必填
start_time|String|否|启运时间 格式：yyyy-MM-dd HH:mm:ss POP认证仓必填
trans_code|Integer|否|运输方式(1、海运 2、陆运 3、空运 4、其他) POP认证仓必填，填写编码
import_port|String|否|进口口岸(在中国境内首次报关口岸名称) POP认证仓必填
declare_no|String|否|入区报关单号  POP认证仓必填
import_port_name|String|否|货物入保税区时实际申报报关口岸名称(进区海关) POP认证仓必填
import_port_code|String|否|货物入保税区时实际申报报关口岸编码(<a href="#declPort">清关口岸编码</a>) POP认证仓必填

<a id ="UserOrderSkuDetail">订单出库商品模型(UserOrderSkuDetail)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id|String (不超过64个字符)|是|SkuId
qty|int|是|Sku出库总数量
qty_grade|String (不超过1个字符)|是|质量等级 A：次品 B：二级残次 C：一级残次 D：临期品 E：良品 F：退货品
imei_num|List\<String\>|否|串号列表 高价仓特有字段
anti\_fake\_type|String|否|防伪码类型(anti_fake_A:16位长度的编码; anti_fake_B:12位长度的编码; anti_fake_C:24位长度的编码; anti_fake_E:8位长度的编码) 
anti\_fake\_code\_list|List\<String\>|否|防伪码列表 数量要和qty一致
order_origins|List\<<a href="#UserOrderSkuOriginDetail">UserOrderSkuOriginDetail</a>\>|是|订单溯源信息
batch_detail|List\<<a href="#BatchDetail" target="_self">BatchDetail</a>\>|是|出入库批次明细(POP认证仓非必填)

<a id ="QueryOrderPushInfo">用户订单信息查询接口</a>

请求URI：/wms/orderInfo/query

请求参数:

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
order_id|String|是|订单号
响应参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
order\_info|<a href="#UserOrderPush">StorageOrder</a>|是|订单信息

<a id="PushSimpleOrder">简易订单推送接口(考拉 -> WMS服务商)</a>


请求URI：由WMS服务商定义

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
order\_id| String |是|订单号
is\_simple|boolean|是|是否简易订单
transport\_service\_code|String|是|物流公司编码
order\_create\_time|String|否|下单时间
transport\_order\_id|String|是|物流单号
order_items|List\<<a href ="#SimpleOrderItem">SimpleOrderItem</a>\>|是|简易订单商品明细

<a id ="SimpleOrderItem">简易订单推送商品对象模型(SimpleOrderItem)</a>
 
名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id|String (不超过64个字符)|是|SkuId
product_no|String (不超过100个字符)|是|海关备案料号
qty|int|是|数量
goods_name|String|是|商品名
qty_grade|String|是|质量等级
origin_country|String|是|原产国代码 指定原产国发货

<a id="CancelSimpleOrder">简易订单取消接口(考拉 -> WMS服务商)</a>


请求URI：由WMS服务商定义

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
order\_id| String |是|订单号


<a id="InventoryAllocateCallBack">简易订单分配库存回调接口(WMS服务商 -> 考拉)</a>


请求URI：/wms/inventoryAllocate/callback	

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
order_id| String |是|订单号
allocation_details|List\<<a href="#InventoryAllocateDetail">InventoryAllocateDetail</a>\>

<a id="InventoryAllocateDetail">库存分配详情(InventoryAllocateDetail)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id|String|是|Skuid
inspection_no|String|是|报检单号
customs_flow_no|String|是|海关流水号
count|Integer|是|数量
qty_grade|String|是|质量等级
produce_no|String|是|料号
origin_country|String|是|原产国代码


## 用户订单退货入库场景

<a id ="ReturnOrderPush">用户退货订单推送接口(ReturnOrderPush)</a>


请求URI：由WMS服务商定义

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
return\_order\_no|String||售后服务单号
order_id|String||订单号
declare_no|String||申报单号
transport\_order\_id|String||提单号
logistics_company|String||物流公司
type|int||退货单类型
container_no|String||包裹容器号
way_billno|String||原运单号
return_way\_billno|String||退运单号
pack_no|int||件数
order_price|String||订单金额
return_remark|String||退货理由
logistics_code|String||物流企业代码
logistics_name|String||物流企业名称
buyer\_id\_type|String||订购人证件类型 int 类型1-身份证,2-其它
buyer\_id\_number|String||订购人证件号码
buyer_name|String||订购人姓名
buyer_telephone|String||订购人电话类型
invt_no|String||申请退货的原始清单编号
pre_no|String||预录入编号
inventory|List\<<a href="#ReturnOrderSkuDetail">ReturnOrderSkuDetail</a>\>||售后服务单明细

<a id ="ReturnOrderCallback">用户退货订单入库回调接口(ReturnOrderCallback)</a>


请求URI：/wms/returnorder/callback

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
return\_order\_no|String|是|售后服务单号
type|int|是|3-订单维度退货入库(废弃) 4-包裹维度退货入库 5-保税区退货入库 6-退货综合仓 7- 直邮仓退货到香港coe直邮仓 8-小店退货入库
remark|String|否|备注
inventory|List\<<a href= "#ReturnOrderCallbackSkuDetail">ReturnOrderCallbackSkuDetail</a>\>|是|退货明细


<a id ="ReturnOrderFailCallback">用户退货订单入库失败回调接口(ReturnOrderFailCallback)</a>


请求URI：/wms/returnorder/failcallback

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
return\_order\_no|String|是|售后服务单号
order_id| String |是|订单号
remark| String |是|备注


<a id ="ReturnOrderSkuDetail">退货单商品模型(ReturnOrderSkuDetail)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id|String (不超过64个字符)|是|SkuId
goods_name|String (不超过100个字符)|是|商品中文名称
product_no|String (不超过100个字符)|否|料号
barcode|String (不超过100个字符)|是|商品条码
sku_desc|String (不超过200个字符)|是|商品规格
good_qty|int|否|良品退货数 非保税退货必填 保税退货取qty字段
bad_qty|int|否|次品退货数 非保税退货必填 保税退货取qty字段
primary\_defective\_qty|int|否|一级残次退货数 非保税退货必填 保税退货取qty字段
secondary\_defective\_qty|int|否|二级残次退货数 非保税退货必填 保税退货取qty字段
advent_qty|int|否|临期品退货数 非保税退货必填 保税退货取qty字段
return_remark|String|否|商品退货备注
goods_order|String|否|商品序列号 退货入保税区必填 用于向电子海关推送订单和申报单时保持商品的顺序一致，从1开始不超过50
qty|int|否|数量 退货入保税区必填 非保税退货取各质量等级字段
unit_price|String|否|单价 单位：元 币种：人民币 退货入保税区必填
code_ts|String|否|行邮税号 退货入保税区必填
unit|String|否|计量单位 退货入保税区必填
note|String|否|备注 退货入保税区必填
batch_detail|List\<<a href="#BatchDetail" target="_self">BatchDetail</a>\>|是|出入库批次明细
return_batch_detail|List\<<a href="#ReturnBatchDetail" target="_self">ReturnBatchDetail</a>\>|是|退货推送服务商明细

<a id ="ReturnOrderCallbackSkuDetail">退货单入库回调商品模型(ReturnOrderCallbackSkuDetail)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id|String|是|商品skuId
goods_name|String|是|商品名称
product_no|String|是|料号
sku_desc|String|是|商品规格
good_qty|int|是|良品退货数
bad_qty|int|是|次品退货数
primary\_defective\_qty|int|是|一级残次退货数
secondary\_defective\_qty|int|是|二级残次退货数
advent_qty|int|是|临期品退货数
return_remark|String|否|商品退货备注
batch_detail|List\<<a href="#BatchDetail" target="_self">BatchDetail</a>\>|是|出入库批次明细

## 库存相关

<a id ="InventoryQuery">库存查询接口(考拉->WMS服务商)</a>


请求URI：由WMS服务商定义

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_ids|List\<String\>|是|需要查询库存的SKUID列表

示例：

````json
{
  "sku_ids": [
    "34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
    "34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
    "34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c"
  ]
}
````

响应参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
inventory|List\<<a href="#SkuInventory">SkuInventory</a>\>|是|商品库存模型列表
示例：

````json
{
  "success": true,
  "error_msg": "",
  "error_code": null,
  "inventory": [{
    "sku_id": "N81-c6ecc19ffa5e42c1a12213b62ecf7486",
    "good_count": 10,
    "bad_count": 10,
    "primary_defective_count": 10,
    "secondary_defective_count": 10,
    "advent_count": 10,
    "batch_detail": [{
      "batch_no": "6e119db085fb0045f9224cbdf7de9f1a",
      "good_count": 5,
      "bad_count": 5,
      "primary_defective_count": 5,
      "secondary_defective_count": 5,
      "advent_count": 5
    }, {
      "batch_no": "4d45c03b678c12e2487fb8b20c673ba0",
      "good_count": 5,
      "bad_count": 5,
      "primary_defective_count": 5,
      "secondary_defective_count": 5,
      "advent_count": 5
    }]
  }]
}
````

<a id ="SkuInventory">商品库存模型(SkuInventory)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id|String (不超过64个字符)||SkuId
good_count|int|是|良品数量
bad_count|int|是|次品数量
primary\_defective\_count|int|是|一级残次数量
secondary\_defective\_count|int|是|二级残次数量
advent_count|int|是|出入库临期品数量
batch_detail|List\<<a href="#BatchDetail">BatchDetail</a>\>|是|批次明细

<a id ="InventoryAdjustment">库存调整接口(WMS服务商 -> 考拉)</a>

请求URI：/wms/inventory/adjustment

请求参数

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
check_no|String|是|仓库库存调整单号
type|int|是|库存调整单类型 0:普通库存调整单 1:质检报告库存调整单(仅支持次品转到一级残次，二次残次和临期三个质量等级)
relate_id|String|否|相关单号 当type=1时，该值回传<a href="#QualityReportPush">质检报告推送</a>时的qc_id，其他情况下该值为空
remark|String|否|备注
adjust_reason|int|否|调整原因(库内单据审批流线上化的仓库必须传此字段): 1仓库致残 2仓库效期维护错误 3商品品质异常（非仓库原因） 4临期品转残 5QC/国检抽检致残 6QC效期解读错误 7维修后转良 8放宽标准转良
inventory|List\<<a href="#InventoryAdjustmentInfo">InventoryAdjustmentInfo</a>\>|是|库存调整明细

示例：

````json
{
  "check_no": "sdcsdcsd",
  "type": 1,
  "relate_id": "121213",
  "remark": "备注",
  "inventory": [{
      "sku_id": "N81-c6ecc19ffa5e42c1a12213b62ecf7486",
      "from_batch_no": "6e119db085fb0045f9224cbdf7de9f1a",
      "to_batch_no": "7eta9db085fb0045f9224cbdf7de9f1a",
      "from_qty_grade": "A",
      "to_qty_grade": "B",
      "count": 10
    },
    {
      "sku_id": "N81-7efgcc19ffa5e42c1a12213b62ecf7486",
      "from_batch_no": "90119db085fb0045f9224cbdf7de9f1a",
      "to_batch_no": "6e119db085fb0045f9224cbdf7de9f1a",
      "from_qty_grade": "A",
      "to_qty_grade": "B",
      "count": 10
    }
  ]
}
````

<a id="QueryPurchase">查询采购单入库时间接口</a>

请求URI：/wms/inbound/time/query

请求参数

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
purchase_id| List<Long> |是|采购单id(不超过100)

响应参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
purchase_stock_in|List\<<a href="#PurchaseStockIn">PurchaseStockIn</a>\>|是|采购单入库详情

示例：

````json
{
  "success": true,
  "error_msg": "",
  "error_code": null,
  "purchase_order": [{
    "purchase_id": 165829,
    "stock_in_time": 1550539470000
  }]
}
````



<a id ="InventoryAdjustmentInfo">库存调整对象模型(InventoryAdjustmentInfo)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id| String |是|SkuId
from\_batch\_no| String |是|调整的源批次号，详情见<a href="#BatchInterpretation">批次相关概念</a>
to\_batch\_no| String |是|调整的目的批次号，详情见<a href="#BatchInterpretation">批次相关概念</a>
from\_qty\_grade| String |是|从哪个质量等级转  A:次品 B:二级残次 C:一级残次 D:临期品 E:良品
to\_qty\_grade| String |是|转到哪个质量等级  A:次品 B:二级残次 C:一级残次 D:临期品 E:良品
count|int|是|调整的数量

## 商品资料相关

<a id ="GoodsInfoPush">商品资料推送接口(考拉 -> WMS服务商)</a>


请求URI：由WMS服务商定义

请求参数

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku\_base\_infos|List\<<a href="#SkuBaseInfo">SkuBaseInfo</a>\>|是|商品基础信息列表

示例：

````json
{
  "sku_base_infos": [{
    "advent_prd_sold_days": 120,
    "brand_name": "AMERICAN ENGLISH",
    "code_ts": "09029900",
    "composite_tax_rate": "0.11900",
    "consumption_tax": "0001",
    "customs_alias": "",
    "expiration_days": 1095,
    "first_unit_count": 0.120000,
    "goods_declare_count": 0.000000,
    "goods_id": 1989228,
    "goods_name": "AE 纯植物专业沙龙丰盈养发精华素 120毫升",
    "goods_no": "",
    "hscode10_des": "",
    "is_bill": 0,
    "kaola_factory_shop": false,
    "last_category_name": "护发素",
    "mat_des": "气泡膜包裹整体+胶带固定接口",
    "mat_name_list": ["气泡膜/珍珠棉"],
    "need_advent_manage": 0,
    "need_exp_manage": 1,
    "origin_country": "美国",
    "picture_url_list": ["http://haitao.nos.netease.com/84ed76c280cb4a6cb9e5dafe00ede3161527062743780jhitqa4u12099.jpg", "http://haitao.nos.netease.com/1c426aece55b454e8152ba10d6d7bf9f1527062744218jhitqagz12100.jpg", "http://haitao.nos.netease.com/51c382b4c9674465a80e628f722467781527062744466jhitqanu12101.jpg", "http://haitao.nos.netease.com/a91a0f987f8a478e950eaaf2339c073f1527062744584jhitqar212102.jpg", "http://haitao.nos.netease.com/0c80f177ccb14e838bbf3b9d147b33ed1526555714634jhafuvxx13128.jpg"],
    "product_sku_code": "7000000441517",
    "second_unit_count": 1.000000,
    "shelf_limit_days": 30,
    "sku_barcode": "602000054436",
    "sku_desc": "默认",
    "sku_id": "N9001-1805b9ce1b0742659b399e71f43ecd0b",
    "sku_type": 0,
    "storage_id": 9001,
    "storage_limits_days": 365,
    "storage_name": "广州南沙保税仓",
    "suggest_price": 198,
    "update_time": 1527820954684,
    "value_added_tax": "001",
    "value_added_tax_rate": "0.17",
    "warehouse_limit_days": 548,
    "weight": "0.120000",
    "multi_record_list":[{"ciq_record_no":"2016040623TAXHSCODE00005941","cus_record_no":"","origin_country":"142","product_sku_code":"7000000075762"},{"ciq_record_no":"","cus_record_no":"K47000018000007033","origin_country":"143","product_sku_code":"7000000075763"}],
    "expire_risk_days": 123,
    "goods_form": 0,
    "outer_pack_material": 1,
    "inner_pack_material": 0,
    "press_mouth": 1,
    "folded": 1,
    "personal_sensitive": 1,
    "light_luxury": 1,
    "large_piece": 0,
    "serial_num_control": 0,
    "smelled": 0,
    "gift_product": 0,
    "easy_break": 0,
    "high_value": 0,
    "dangerous": 0,
    "thermostatic": 1,
    "hang_security_tag": 1,
    "twice_sale": 1
  }]
}
````

<a id ="GoodsInfoQuery">商品资料查询接口(WMS服务商 -> 考拉)</a>


请求URI：/wms/skuinfo/query

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_ids|List\<String\>|是|需要查询商品基础信息的SkuId列表

示例：

````json
{
  "sku_ids": [
    "N9001-1805b9ce1b0742659b399e71f43ecd0b"
  ]
}
````

响应参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku\_base\_infos|List\<<a href="#SkuBaseInfo">SkuBaseInfo</a>\>|是|商品基础信息列表

示例：

````json
{
  "success": true,
  "sku_base_infos": [{
    "advent_prd_sold_days": 120,
    "brand_name": "AMERICAN ENGLISH",
    "code_ts": "09029900",
    "composite_tax_rate": "0.11900",
    "consumption_tax": "0001",
    "customs_alias": "",
    "expiration_days": 1095,
    "first_unit_count": 0.120000,
    "goods_declare_count": 0.000000,
    "goods_id": 1989228,
    "goods_name": "AE 纯植物专业沙龙丰盈养发精华素 120毫升",
    "goods_no": "",
    "hscode10_des": "",
    "is_bill": 0,
    "kaola_factory_shop": false,
    "last_category_name": "护发素",
    "mat_des": "气泡膜包裹整体+胶带固定接口",
    "mat_name_list": ["气泡膜/珍珠棉"],
    "need_advent_manage": 0,
    "need_exp_manage": 1,
    "origin_country": "美国",
    "picture_url_list": ["http://haitao.nos.netease.com/84ed76c280cb4a6cb9e5dafe00ede3161527062743780jhitqa4u12099.jpg", "http://haitao.nos.netease.com/1c426aece55b454e8152ba10d6d7bf9f1527062744218jhitqagz12100.jpg", "http://haitao.nos.netease.com/51c382b4c9674465a80e628f722467781527062744466jhitqanu12101.jpg", "http://haitao.nos.netease.com/a91a0f987f8a478e950eaaf2339c073f1527062744584jhitqar212102.jpg", "http://haitao.nos.netease.com/0c80f177ccb14e838bbf3b9d147b33ed1526555714634jhafuvxx13128.jpg"],
    "product_sku_code": "7000000441517",
    "second_unit_count": 1.000000,
    "shelf_limit_days": 30,
    "sku_barcode": "602000054436",
    "sku_desc": "默认",
    "sku_id": "N9001-1805b9ce1b0742659b399e71f43ecd0b",
    "sku_type": 0,
    "storage_id": 9001,
    "storage_limits_days": 365,
    "storage_name": "广州南沙保税仓",
    "suggest_price": 198,
    "update_time": 1527820954684,
    "value_added_tax": "001",
    "value_added_tax_rate": "0.17",
    "warehouse_limit_days": 548,
    "weight": "0.120000",
    "multi_record_list":[{"ciq_record_no":"2016040623TAXHSCODE00005941","cus_record_no":"","origin_country":"142","product_sku_code":"7000000075762"},{"ciq_record_no":"","cus_record_no":"K47000018000007033","origin_country":"143","product_sku_code":"7000000075763"}],
    "expire_risk_days": 123,
    "goods_form": 0,
    "outer_pack_material": 1,
    "inner_pack_material": 0,
    "press_mouth": 1,
    "folded": 1,
    "personal_sensitive": 1,
    "light_luxury": 1,
    "large_piece": 0,
    "serial_num_control": 0,
    "smelled": 0,
    "gift_product": 0,
    "easy_break": 0,
    "high_value": 0,
    "dangerous": 0,
    "thermostatic": 1,
    "hang_security_tag": 1,
    "twice_sale": 1
  }]
}
````

<a id="SkuBaseInfo">商品基础信息模型(SkuBaseInfo)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id|String (不超过64个字符)|是|仓库SkuId
sku_type|int|是|SKU类型 0:普通商品 1:套装商品
goods_id|long|是|商品Id
category\_name\_list|List\<String\>|否|类目列表（一级类目到末级类目）
last\_category\_name|String (不超过200个字符)|否|末级类目
goods_name|String (不超过100个字符)|是|商品中文名称
goods\_en\_name|String (不超过500个字符)|否|商品英文名称
customs_alias|String (不超过128个字符)|否|商品通关别名（海淘模式使用）
sku_desc|String (不超过200个字符)|否|SKU销售属性的说明 例：颜色-黄色
storage_id|int|是|仓库id
storage_name|String (不超过100个字符)|否|仓库名称
sku_barcode|String (不超过100个字符)|是|商品条码，如果是一品多码以半角逗号分隔，要求增量更新不能覆盖
product\_sku\_code|String (不超过100个字符)|否|商品料号
brand_name|String (不超过100个字符)|否|品牌名称
origin_country|String（不超过5个字符）|否|原产国
goods_no|String (不超过1000个字符)|否|货号
is_bill|int|是|是否开发票 0:否 1:是
need\_exp\_manage|int|是|需要效期管理 0:否 1:是
expiration_days|int|否|保质期
warehouse\_limit\_days|int|否|入库拒收期
storage\_limits\_days|int|否|库存预警期
shelf\_limit\_days|int|否|临保下架期
hscode10|String (不超过128个字符)|否|hs编码(10位海关编码)
hscode10_des|||hs编码中文描述
value\_added\_tax|String|否|增值税号
value\_added\_tax\_rate| String |否|增值税率
consumption_tax| String |否|消费税
composite\_tax\_rate| String |否|综合税率
weight|BigDecimal|否|毛重 单位:千克
code_ts|String (不超过60个字符)|否|行邮税号
goods\_declare\_unit|String (不超过255个字符)|否|申报计量单位
goods\_declare\_count|BigDecimal|否|申报数量
first_unit|String (不超过100个字符) ||第一单位
first\_unit\_count| BigDecimal |否|第一单位数量
second_unit|String (不超过100个字符) |否|第二单位
second\_unit\_count| BigDecimal |否|第二单位数量
picture\_url\_list|List\<String\>|否|商品主图列表
update_time|long|是|更新时间(仓库查询信息变更时间)
mat\_name\_list|List\<String\>|否|耗材名称列表
mat\_url\_list|List\<String\>|否|耗材使用图例
mat_des|String (不超过256个字符)|否|耗材使用描述
advent\_prd\_sold\_days|int|否|临期品售卖期
need\_advent\_manage|int|是|需要需要临期品售卖管理 0:否 1:是
sale_unit|String (不超过20个字符)|否|最小售卖单位
kaola\_factory\_shop|boolean|是|是否工厂店 false:非工厂店 true:考拉工厂店
suggest_price|BigDecimal|否|在线指导价 单位:元
cus\_record\_no|String (不超过128个字符)|否|商品海关备案号
ciq\_record\_no|String (不超过128个字符)|否|商品国检备案号
item\_no|String (不超过20个字符)|否|项号
item\_no\_name|String (不超过20个字符)|否|项号名称
batch_attribute |List\<String\>|是|批次属性列表以半角逗号分隔 purchase\_id:采购单号 production\_date:生产日期 expiration\_date: 失效日期 production\_batch: 生产批次 origin\_country:原产国
multi_record_list|List<JSONObject>|否|多原产国信息列表,list内容为料号，原产国，国检备案号，海关备案号的json对象
expire_risk_days|int|否|临期高风险天数
goods_form|int|否|商品形态; 1.固体、2.液体、3.粉末、4.其他
outer_pack_material|int|否|外包装材质; 0.其他、1.塑料、2.纸质、3.玻璃、4.金属、5.纺织、6.无外包装
inner_pack_material|int|否|商品材质; 0.其他、1.塑料、2.纸质、3.玻璃、4.金属、5.纺织
outer_pack_shape|int|否|外包装形状; 1.盒装、2.箱装、3.袋装、4.塑封、5.其他、6.无外包装
goods_shape|int|否|商品形状; 1.鸭嘴、2.立头、3.圆柱体、4.管状、5.笔状、6.不规则、7.可折叠、8.其他
press_mouth|int|否|是否压嘴类; 0.否、1.是
folded|int|否|是否可折叠; 0.否、1.是
personal_sensitive|int|否|是否个性敏感; 0.否、1.是
light_luxury|int|否|是否轻奢; 0.否、1.是
large_piece|int|否|是否大件; 0.否、1.是
serial_num_control|int|否|是否序列号管控（3C产品）; 0.否、1.是
smelled|int|否|是否气味商品; 0.否、1.是
gift_product|int|否|是否赠品; 0.否、1.是
easy_break|int|否|是否易破损; 0.否、1.是
high_value|int|否|是否高值品; 0.否、1.是
dangerous|int|否|是否危险品; 0.否、1.是
thermostatic|int|否|是否恒温品; 0.否、1.是
hang_security_tag|int|否|是否挂防伪标; 0.否、1.是
twice_sale|int|否|是否可二次售卖; 0.否、1.是
air_embargo|int|否|是否航空禁运; 0.否、1.是
cold_transportation|int|否|是否冷链运输; 0.否、1.是
seq_no|String|否|金二序号
length|BigDecimal|否|商品长 / cm
width|BigDecimal|否|商品宽 / cm
height|BigDecimal|否|商品高 / cm

<a id ="GoodsPacSpecificationPush">商品箱规推送接口(考拉 -> WMS服务商)</a>


请求URI：由WMS服务商提供

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
id|int|是|箱规Id
sku_id|String|是|SkuId
unit\_per\_pac|int|是|件/箱
package_length| BigDecimal |是|箱长(cm)
package_width| BigDecimal |是|箱宽(cm)
package_height| BigDecimal |是|箱高(cm)
package_volume| BigDecimal |是|体积/箱(cm³)
weight\_per\_pac|BigDecimal|是|重量/箱(kg)
layer\_per\_salver|int|是|层/托
pac\_per\_layer| int |是|箱/层
pac\_per\_salver| int |是|箱/托
is\_two\_salver| int |是|是否可叠两托0 否,1 是
is_default| int |是|是否默认箱柜0 否,1 是

示例：

````json
{
  "id": 123,
  "sku_id": "N9001-1805b9ce1b0742659b399e71f43ecd0b",
  "unit_per_pac": 1,
  "package_length": 2,
  "package_width": 3,
  "package_height": 4,
  "package_volume": 5,
  "weight_per_pac": 6,
  "layer_per_salver": 7,
  "pac_per_layer": 8,
  "pac_per_salver": 9,
  "is_two_salver": 0,
  "is_default": 1
}
````

<a id ="GoodsInfoUpload">商品资料上传接口(WMS服务商 -> 考拉)</a>


请求URI：/wms/skuinfo/upload

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
goods\_info\_list|List\<<a href="#StorageSkuBaseInfo">StorageSkuBaseInfo</a>\>|是|仓库商品基础资料列表

示例：

````json
{
  "goods_info_list": [{
    "sku_id": "N21226-fd8501da8e48410092eaba32a6c1543c",
    "sku_desc": "",
    "product_sku_code": "7000000814364",
    "goods_name": "考拉工厂店冷感两用枕垫",
    "sku_barcode": "SSM1803455501",
    "need_exp_manage": 0,
    "expiration_days": 1080,
    "sale_unit": "件",
    "storage_limits_days": 0,
    "shelf_limit_days": 0,
    "storage_id": 21226,
    "min_package_length": "280.0",
    "min_package_width": "150.0",
    "min_package_height": "20.0",
    "min_package_size": "840000.000",
    "actual_weight": "171.000"
  }]
}
````

<a id ="StorageSkuBaseInfo">仓库商品资料模型(StorageSkuBaseInfo)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id|String|是|SkuId
goods_name|String（不超过100个字符）|是|商品名称
sku_desc|String（不超过200个字符）|是|SKU销售属性的说明-颜色-黄色
sku_barcode|String（不超过500个字符）|是|Sku条形码
product\_sku\_code|String（不超过100个字符）|是|Sku料号
brand_name|String（不超过100个字符）|否|品牌名
need\_exp\_manage|Integer|是|是否需要效期管理
expiration_days|Integer|否|保质期
warehouse\_limit\_days|Integer|否|入库拒收期
storage\_limits\_days|Integer|否|库存预警期
shelf\_limit\_days|Integer|否|临保下架期
min\_package\_length|String|否|最小包装长 单位：毫米
min\_package\_width|String|否|最小包装宽 单位：毫米
min\_package\_height|String|否|最小包装高 单位：毫米
min\_package\_size|String|是|否小包装体积 单位：立方毫米
qty|String|否|箱规(每箱包装数量)
need\_bubble\_column|Integer|否|是否要求气泡柱
actual_weight|String|是|仓库理货称重的实际数值 单位：克
is_valuable|Integer|是|是否高价值商品
sale_unit|String|否|小售卖单位,袋/瓶
is_thermostat|Integer|是|是否需要恒温
is\_disable\_aero|Integer|是|是否航空禁运
is_dangerous|Integer|是|是否是危险品
sku_storage_type|Integer|否|商品仓储类型小件【10】大件【20】超大件【30】
goods_form|Integer|否|商品形态; 1.固体、2.液体、3.粉末、4.其他
outer_pack_material|Integer|否|外包装材质; 0.其他、1.塑料、2.纸质、3.玻璃、4.金属、5.纺织、6.无外包装 
inner_pack_material|Integer|否|商品材质; 0.其他、1.塑料、2.纸质、3.玻璃、4.金属、5.纺织 
outer_pack_shape|Integer|否|外包装形状; 1.盒装、2.箱装、3.袋装、4.塑封、5.其他、6.无外包装
goods_shape|Integer|否|商品形状; 1.鸭嘴、2.立头、3.圆柱体、4.管状、5.笔状、6.不规则、7.可折叠、8.其他



<a id ="GoodsParseValidPeriod">商品效期解读接口(WMS服务商 -> 考拉)</a>

请求URI： /wms/skuinfo/parseValidPeriod

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
storage\_sku\_id|String|是|仓库SkuId
valid\_period\_code|String|是|效期编码

示例：

````json
{
"storage_sku_id": "N21226-fd8501da8e48410092eaba32a6c1543c", 
"valid_period_code": "12A"
}
````

响应参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
valid_period_result|<a href="#ValidPeriodResponseDTOModel">ValidPeriodResponseDTO</a>|是|效期解读结果

示例：

````json
{
  "success": true,
  "error_code": null,
  "error_msg": "",
  "valid_period_result": {
    "date_type": 1,
    "date": 1543562767746,
    "format_date": "2018-11-20"
  }
}
````

<a id ="ValidPeriodResponseDTOModel">效期解读请求响应模型(ValidPeriodResponseDTO)</a> 

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
date_type|Integer|是|效期类型 1.生产日期,2.失效日期
date|Long|是| 效期明文, timestamp
format_date|String|是|效期明文格式化结果, yyyy-MM-dd

  
<a id ="PacSpecAdjustNotify">仓库箱规重测通知接口(考拉->WMS服务商)</a>

请求URI： 由WMS服务商提供

请求参数

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
adjust_pac_skuids|List\<<a href="#PacSpecAdjustNotifyDto">PacSpecAdjustNotifyDto</a>\>|是|需要重测校准的箱规数据集


<a id ="pacSpecAdjustNotifyDto">箱规重测校准通知模型(PacSpecAdjustNotifyDto)</a> 

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id|String|是|仓库SkuId
pac_specification|Integer|是|箱规

示例：

````json
{
"adjust_pac_skuids": [
  { "sku_id": "N9001-1805b9ce1b0742659b399e71f43ecd0b", "pac_specification":1},
  { "sku_id": "N9001-1805b9ce1b0742659b399e71f43ecd0b", "pac_specification":2}
   ]
}
````
<a id ="PacSpecPush">仓库箱规数据下发接口(考拉->WMS服务商)</a>

请求URI： 由WMS服务商提供

请求参数

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
pac_specifications|List\<<a href="#pacSpecificationsDTO">PacSpecificationsDTO</a>\>|是|箱规资料下发

示例：

````json
 {
  "pac_specifications": [
    {
      "sku_id": "N9001-1805b9ce1b0742659b399e71f43ecd0b",
      "package_barcode": "XXXXX",
      "pac_specification": 1,
      "package_length": 2.9,
      "package_width":  2.0,
      "package_height": 1.8,
      "weight_per_pac": 1,
      "is_original_package":0,
      "original_package_sent":1,
      "layer_per_salver":3,
      "pac_per_layer":4
    },
                {
      "sku_id": "N9001-1805b9ce1b0742659b399e71f43ecd0b",
      "package_barcode": "YYYYYY",
      "pac_specification": 2,
      "package_length": 3.91,
      "package_width":  3.01,
      "package_height": 2.8,
      "weight_per_pac": 2,
      "is_original_package":0,
      "original_package_sent":1,
      "layer_per_salver":3,
      "pac_per_layer":5
    }
  ]
}
````
<a id ="PacSpecUpload">仓库箱规数据上传接口(WMS服务商->考拉)</a>

请求url: /wms/pacspec/upload

请求参数

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
pac_specifications|List\<<a href="#pacSpecificationsDTO">PacSpecificationsDTO</a>\>|是|箱规资料回传

<a id ="pacSpecificationsDTO">箱规资料仓库回传(进销存下发)模型(PacSpecificationsDTO)</a> 


名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
package_barcode|String|否|外箱条码
sku_id|String|是|仓库SKU_ID
pac_specification|int|是|箱规（个）-  整数
package_length|BigDecimal|是|箱长（cm) - 两位小数
package_width|BigDecimal|是|箱宽（cm) - 两位小数
package_height|BigDecimal|是|箱高（cm）-  两位小数
weight_per_pac|BigDecimal|否|整箱重量（kg) - 3位小数
is_original_package|int|否|是否原箱（Y/N) 0: 否 1: 是
original_package_sent|int|否|是否可以原箱发货（Y/N) 0: 否 1: 是
layer_per_salver|int|否|每托层数（层/托）- 整数
pac_per_layer|int|否|每层箱数（箱/层）-  整数


示例：

````json
 {
  "pac_specifications": [
    {
      "sku_id": "N9001-1805b9ce1b0742659b399e71f43ecd0b",
      "package_barcode": "XXXXX",
      "pac_specification": 1,
      "package_length": 2.9,
      "package_width":  2.0,
      "package_height": 1.8,
      "weight_per_pac": 1,
      "is_original_package":0,
      "original_package_sent":1,
      "layer_per_salver":3,
      "pac_per_layer":4
    },
                {
      "sku_id": "N9001-1805b9ce1b0742659b399e71f43ecd0b",
      "package_barcode": "YYYYYY",
      "pac_specification": 2,
      "package_length": 3.91,
      "package_width":  3.01,
      "package_height": 2.8,
      "weight_per_pac": 2,
      "is_original_package":0,
      "original_package_sent":1,
      "layer_per_salver":3,
      "pac_per_layer":5
    }
  ]
}
````


<a id ="GoodsSuitComponentQuery"></a>
### 商品套装资料查询接口(WMS服务商 -> 考拉)

请求URI： /wms/skuinfo/

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku\_id|String|是|仓库SkuId

示例：

````json
{
"sku_ids": ["987654321","123456789"] 
}
````

响应参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
goods_suit_component_result_list|<a href="#GoodsSuitComponentResponseDTOModel">GoodsSuitComponentResponseDTO</a>|是|商品套装信息结果

<a id ="GoodsSuitComponentResponseDTOModel"></a>
### 商品套装资料查询响应模型(GoodsSuitComponentResponseDTO)
名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
id|Long|是|id
suit_related_id|Long|是| 套装商品选品表ID
suit_mm_sku_id|String|是|套装商品mm_sku_id
suit_sku_id|String|是|套装商品的仓库sku_id
component_mm_sku_id|String|是|成分商品mm_sku_id
component_sku_id|String|是|同仓库下成分商品的仓库sku_id
component_sku_barcode|String|是|成分sku条码
component_goods_name|String|是|成分商品名称
component_sku_desc|String|是|成分商品sku规格描述
count|Integer|是|数量
purchase_unit_price|BigDecimal|是|采购单价
status|Integer|是|0：正常，-1：已删除

示例：

````json
{
    "success": true,
	"error_code": null,
	"error_msg": "",
	"goods_suit_component_result_list": [{
		"id": 162767746,
		"suit_related_id": 15435,
		"suit_mm_sku_id": "987654321",
		"suit_sku_id": "987654321",
		"component_mm_sku_id": "123456789",
		"component_sku_id": "123456789",
		"component_sku_barcode": "172272102",
		"component_goods_name": "组合套装商品名称",
		"component_sku_desc": "组合套装商品描述",
		"count": 2,
		"purchase_unit_price": "172.000",
		"status": 0
	},{
		"id": 162767746,
		"suit_related_id": 15435,
		"suit_mm_sku_id": "987654321",
		"suit_sku_id": "987654321",
		"component_mm_sku_id": "123456789",
		"component_sku_id": "123456789",
		"component_sku_barcode": "172272102",
		"component_goods_name": "组合套装商品名称",
		"component_sku_desc": "组合套装商品描述",
		"count": 2,
		"purchase_unit_price": "172.000",
		"status": 0
	}]
}
````






<a id ="SkuDifferenceAdjustNotify">商品长宽高重量差异重测通知接口(考拉->WMS服务商)</a>

请求URI： 由WMS服务商提供

请求参数

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
adjust_sku_info|List\<<a href="#skuInfoAdjustNotifyDto">SkuInfoAdjustNotifyDto</a>\>|是|需要重测校准的长宽高重量数据集


<a id ="skuInfoAdjustNotifyDto">商品长宽高重量差异校准通知模型(SkuInfoAdjustNotifyDto)</a> 

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id|String|是|仓库SkuId
length|BigDecimal|否|商品长(mm), 保留两位小数; 单位: 毫米
width|BigDecimal|否|商品宽(mm), 保留两位小数; 单位: 毫米
height|BigDecimal|否|商品高(mm), 保留两位小数; 单位: 毫米
weight|BigDecimal|否|商品毛重(kg)，保留三位小数; 单位: 千克
operate_type|Integer|是| 操作类型 1. 测量长宽高 2. 测量毛重 3. 测量长宽高及毛重


示例：

````json
{
	"adjust_sku_info": [
		{
			"sku_id": "N24578-0f48cc6c07e24a648f3bb2684de5a047",
			"length": 130.00,
			"width": 79.00,
			"height": 79.00,
			"weight": 0.22,
			"operate_type": 3
		},
		{
			"sku_id": "N24578-1805b9ce1b0742659b399e71f43ecd0b",
			"length": 208.00,
			"width": 96.00,
			"height": 54.00,
			"weight": 0.61,
			"operate_type": 2
		},
		{
			"sku_id": "N24578-f52fe9be855648c6990f283ed7db9d15",
			"length": 130.00,
			"width": 90.00,
			"height": 10.00,
			"weight": 0.02,
			"operate_type": 1
		}
	]
}
````

## 快速理货相关
<a id="ReceiptGoodsOrderCallback">收货报告回调接口 (WMS服务商 -> 考拉)</a>


请求URI：/wms/receiptgoodsorder/callback

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
storage\_receipt\_num|String（不超过255个字符）|是|仓库收货单号
bill_no| String（不超过128个字符） |否|提运单号
arrival_time| String（不超过19个字符） |否|到货时间 格式：yyyy-MM-dd HH:mm:ss
unload_time| String（不超过19个字符） |否|卸货时间 格式：yyyy-MM-dd HH:mm:ss
tally\_start\_time | String（不超过19个字符） |否|理货开始时间 格式：yyyy-MM-dd HH:mm:ss
tally\_end\_time| String（不超过19个字符） |否|理货结束时间 格式：yyyy-MM-dd HH:mm:ss
tally_company| String（不超过200个字符） |否|理货公司
declare_company| String（不超过200个字符） |否|报关公司
declare\_start\_time| String（不超过19个字符） |否|报关开始时间 格式：yyyy-MM-dd HH:mm:ss
declare\_end\_time| String（不超过19个字符） |否|报关结束时间 格式：yyyy-MM-dd HH:mm:ss
stock\_start\_time| String（不超过19个字符） |否|上架开始时间 格式：yyyy-MM-dd HH:mm:ss
stock\_end\_time| String（不超过19个字符） |否|上架结束时间 格式：yyyy-MM-dd HH:mm:ss
tally_type|Integer|是|收货类型 0:采购理货 1:转仓理货 2:tc转运rdc理货 3:tc预约单理货
inbound_orders|List\<<a href="#ReceiptGoodsInboundDTO">ReceiptGoodsInboundDTO</a>\>|是|收货单中包含的入库单

示例：

````json
{
  "storage_receipt_num": "674555",
  "bill_no": "674555",
  "arrival_time": "2018-02-13 10:45:34",
  "unload_time": "2018-02-13 10:45:34",
  "tally_start_time": "2018-02-13 10:45:34",
  "tally_end_time": "2018-02-13 10:45:34",
  "tally_company": "公司1",
  "declare_company": "公司2",
  "declare_start_time": "2018-02-13 10:45:34",
  "declare_end_time": "2018-02-13 10:45:34",
  "stock_start_time": "2018-02-13 10:45:34",
  "stock_end_time": "2018-02-13 10:45:34",
  "tally_type": 0,
  "inbound_orders": [{
    "inbound_no": "123",
    "inbound_type": 0,
    "remark": "备注",
    "arrival_begin_time": "2018-02-13 10:45:34",
    "arrival_end_time": "2018-02-13 10:45:34",
    "sku_volume_infos": [{
            "sku_id": "34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
            "weight": 8,
            "depth": 9,
            "width": 10,
            "height": 12,
            "capacity_type": "S"
        }],
    "inbound_details": [{
            "sku_id": "34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
            "product_cn_name": "品名",
            "actual_material_num": "123A",
            "purchase_material_num": "123B",
            "actual_bar_code": "123C",
            "sku_bar_code": "123D",
            "unit": "件",
            "diff_types": [100,101],
            "packing_list_pn": "233",
            "weight": 8,
            "length": 9,
            "width": 10,
            "height": 12,
            "desc_pic_url": ["http://123.com"],
              "good_count": 8,          
              "bad_count": 8,         
              "primary_defective_count": 8,         
              "secondary_defective_count": 8,         
              "advent_count": 8,          
              "total_count": 8,         
              "diff_count": 8,          
              "reject_count": 8,          
              "batch_details": [{
                      "batch_no": "6e119db085fb0045f9224cbdf7de9f1a",
                      "good_count": 10,
                      "bad_count": 10,
                      "primary_defective_count": 10,
                      "secondary_defective_count": 10,
                      "advent_count": 10
                }],
                "trace_detail":[
                        {
                            "inbound_no":"714721",
                            "good_count":10,
                            "bad_count":10,
                            "primary_defective_count":10,
                            "secondary_defective_count":10,
                            "advent_count":10
                        },
                        {
                            "inbound_no":"359102",
                            "good_count":10,
                            "bad_count":10,
                            "primary_defective_count":10,
                            "secondary_defective_count":10,
                            "advent_count":10
                        }
                 ]
    }],
    "abnormal_details": [{
            "storage_abnormal_detail_id":"123",
            "img_url":"http://123",
            "goods_name":"商品名称",
            "sku_barcode":"123QAQ",
            "sku_id":"34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
            "abnormal_type":4546,
   	    "grade":1,
	    "batch_no":"6e119db085fb0045f9224cbdf7de9f1a",
            "abnormal_count":10,
            "remark":"仓库备注",
            "batch_due_date":"2018-11-19"
    }]
  }]
}
````
接口详细校验逻辑:

交货单回传场景:
1. abnormal_details.abnormal_type 的可回传枚举有: 101效期解读异常 102效期倒挂 103高临期风险 104低临期风险 105生成日期大于当前日期 200无异常 201破损-运输索赔 202破损 301品质异常 401多品到货 701多货
2. 当abnormal_details.abnormal_type 为103高临期风险或104低临期风险时, abnormal_details.batch_due_date 必填
3. 当abnormal_details.abnormal_type 为201破损-运输索赔、202破损、301品质异常时, abnormal_details.grade不允许为良品; abnormal_details.abnormal_type 为200无异常时, abnormal_details.grade仅允许为良品.
4. abnormal_details与inbound_details关联关系校验:

   4.1. abnormal_details是inbound_details的子集(除401多品到货和701多货以外).

   4.2. 401多品到货, skuId非必填, 如果填写则必须不在采购单的入库sku之中.

   4.3. 非401多品到货的异常, skuId必填且必须在采购单的入库sku之中.

   4.4. 非401多品到货且非701多货的异常, batch_no必填且sku当前批次良品总异常数量小于等于入库数量, 非良品异常数量等于入库数量(意即:入库时的一级残次 二级残次 临期品 次品 数量必须全量反映到异常明细中; 入库的异常良品数量不能超过入库总良品数量).

调拨单回传场景:
1. abnormal_details.abnormal_type 的可回传枚举有: 101效期解读异常 102效期倒挂 103高临期风险 104低临期风险 105生成日期大于当前日期 106商品过期 200无异常 201破损-运输索赔 202破损 301品质异常 401多品到货 701多货
2. 当abnormal_details.abnormal_type 为103高临期风险 104低临期风险时, abnormal_details.grade不允许为次品; abnormal_details.abnormal_type 为201破损-运输索赔 202破损时, abnormal_details.grade不允许为良品;abnormal_details.abnormal_type 为106商品过期时, abnormal_details.grade仅允许为次品.
3. abnormal_details与inbound_details关联关系校验:

   对于某个sku,判断回传入库总数量和出库总数量:

                3.1.若 入>出, 报错：多货部分请提交为多货异常;

                3.2.若 入<出, 先校验不能有多货异常，然后出库总数量 - 入库总数量 求得少货总数量, 然后以质量等级从高到低, 且该等级入库数量小于出库数量的顺序去分配少货数量, 并生成少货差异, 分配完毕后, 把少货部分从该等级的出库数量中临时扣减掉(方便后续比较);

                3.3.若入 == 出 或者 已经执行完 3.1和3.2:

                    3.3.1则分别对各质量等级求出数量变化量(入-出), 此时所有 负数相加绝对值 == 所有正数相加.对所有异常任务按照sku+质量等级的维度聚合后

                        对3.3.1中变化量为负数的等级,判断对应等级的异常任务数量是否 >=0 且 <=入库数量;
                        对3.3.31中变化量为正数的等级,判断对应等级的异常任务数量是否 >=变化量 且 <=入库数量;



<a id="ReceiptGoodsInboundDTO">收货报告采购单实体(ReceiptGoodsInboundDTO)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
inbound_no|String (不超过100个字符)|是|入库单号
inbound_type|Integer|是|入库单类型 0:采购入库 1:调拨入库 4 TC预约单
remark|String|否|备注
arrival\_begin\_time|String（不超过19个字符）|否|入库开始时间 格式：yyyy-MM-dd HH:mm:ss
arrival\_end\_time|String（不超过19个字符）|否|入库结束时间 格式：yyyy-MM-dd HH:mm:ss
sku\_volume\_infos|List\<<a href="#SkuVolumeInfo">SkuVolumeInfo</a>\>|否|sku体积信息 POP入仓必填
inbound_details|List\<<a href="#ReceiptGoodsInboundDetailDTO">ReceiptGoodsInboundDetailDTO</a>\>|是|收货明细
abnormal_details|List\<<a href="#ReceiptGoodsAbnormalDetailDTO">ReceiptGoodsAbnormalDetailDTO</a>\>|否|异常数据行
carton\_details|List\<<a href="#CartonDetails" target="_self">CartonDetails</a>\>|是|TC预约单 场景 装箱详情(回传体积信息)

<a id="ReceiptGoodsInboundDetailDTO">理货单入库明细(ReceiptGoodsInboundDetailDTO)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id|String (不超过64个字符)|是|SkuId
carton_no|String (不超过64个字符)|是|箱单号信息
product\_cn\_name|String|是|商品中文名称
actual\_material\_num|String|否|实际料号
purchase\_material\_num|String|否|采购单料号
actual\_bar\_code|String|是|实物条码
sku\_bar\_code|String|是|sku条码
unit|String|是|最小售卖单位
diff_types|List\<Integer\>|否|差异或到货问题描述类型：100：质量问题，101：效期问题，102：到货异常，103：数据不符，104：箱单不符，105：包装问题
packing\_list\_pn|String|否|箱单PN
weight|Float|是|重量(g)
length| Float |否|长(cm)
width| Float |否|宽(cm)
height| Float |否|高(cm)
desc\_pic\_url|List\<String\>|否|破损及异常照片
pic\_problem\_desc|String|否|图片问题描述
good_count|Integer|是|入库良品数量
bad_count|Integer|是|入库次品数量
primary\_defective\_count|Integer|是|入库一级残次数量
secondary\_defective\_count|Integer|是|入库二级残次数量
advent_count|Integer|是|入库临期品数量
total_count| Integer |是|合计数量
diff_count|Integer|是|差异数量
reject_count| Integer |是|拒收数量
batch_detail|List\<<a href="#BatchDetail" target="_self">BatchDetail</a>\>|是|入库批次明细
trace_detail|List\<<a href="#TraceDetail" target="_self">TraceDetail</a>\>|否|出入库溯源明细(兼容老的溯源接口，后续废弃)

<a id="ReceiptGoodsAbnormalDetailDTO">理货异常数据行(ReceiptGoodsAbnormalDetailDTO)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
storage\_abnormal\_detail\_id|String (不超过255个字符)|是|仓库的异常数据id
img_url|String (不超过2500个字符)|是|图片
goods_name|String|是|商品名称
sku_barcode|String|是|sku条码
sku_id|String|否|skuId
carton_no|String (不超过64个字符)|是|箱单号信息
abnormal_type|Integer|是|异常类型: 101效期解读异常、102效期倒挂、105生产日期大于当前日期、103高临期风险、104低临期风险、200无异常、201破损-运输索赔、202破损、301品质异常、401多品到货、701多货
grade|Integer|是|质量等级: 1次品、2二级残次、3一级残次、4临期品、5良品
batch_no|String|否|批次号(当异常类型为:101效期解读异常、102效期倒挂、105生产日期大于当前日期、103高临期风险、104低临期风险、200无异常、201破损-运输索赔、202破损、301品质异常 时必填)
abnormal_count|Integer|是|异常数量
remark|String|否|仓库备注
batch\_due\_date|String|否|批次到期日 yyyy-MM-dd 异常类型为高临期和低临期时必填

<a id="ReceiptGoodsOrderAuditStatePush">收货报告审核结果推送 (考拉 -> WMS服务商)</a>


请求URI：由wms服务商提供

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
storage\_receipt\_num|String（不超过255个字符）|是|仓库收货单号

示例：

````json
{
  "storage_receipt_num": "674555"
}
````

<a id="ReceiptGoodsOrderAbnormalTaskPush">异常任务处理意见推送 (考拉 -> WMS服务商)</a>


请求URI：由wms服务商提供

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
storage\_abnormal\_detail\_id|String（不超过255个字符）|是|仓库的异常数据id
handling_suggestion|Integer|是|处理意见: 12收货上架 6退供应商 7销毁 8待仓库复核
remark|String（不超过2500个字符）|否|处理备注
related_no|String（不超过255个字符）|否|异常关联单号
related\_order\_type|Integer|否|异常关联单据类型 1采购单 2属性调整单

示例：

````json
{
  "storage_abnormal_detail_id": "674555",
  "handling_suggestion": 4,
  "remark": "新建采购单",
  "related_no": "674555",
  "related_order_type":1
}
````

<a id="ReceiptGoodsOrderAbnormalTaskCallback">异常任务处理结果回调 (WMS服务商 -> 考拉)</a>


请求URI：/wms/abnormaldetail/callback

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
storage\_abnormal\_detail\_id|String（不超过255个字符）|是|仓库的异常数据id
related_no|String（不超过255个字符）|否|异常关联单号
related\_order\_type|Integer|否|异常关联单据类型 1采购单 2属性调整单
callback\_type|Integer|否|仓库回传类型 0,消息下发至仓库回传信息(原数据回传)，1，仓库驳回数据回传，默认值为0
abnormal_detail|<a href="#ReceiptGoodsAbnormalDetailDTO" target="_self">ReceiptGoodsAbnormalDetailDTO</a>|否|要更新异常数据行时传此参数(老的异常任务异常任务id同上面的仓库的异常数据id)
abnormal_detail_list|List\<<a href="#ReceiptGoodsAbnormalDetailDTO" target="_self">ReceiptGoodsAbnormalDetailDTO</a>\>|否|要更新异常数据行时传此参数-(仓库驳回类型1回传时候,新生成的子任务,异常数据id都为新的)
示例：

````json
{
  "storage_abnormal_detail_id": "674555",
  "related_no": "674555",
  "callback_type": 0,
  "related_order_type": 3,
  "abnormal_detail": {
      "storage_abnormal_detail_id":"123",
        "img_url":"http://123",
        "goods_name":"商品名称",
        "sku_barcode":"123QAQ",
        "sku_id":"34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
        "abnormal_type":4546,
        "grade":1,
        "batch_no":"6e119db085fb0045f9224cbdf7de9f1a",
        "abnormal_count":10,
        "remark":"仓库备注",
        "batch_due_date":"2018-11-19"
  },"abnormal_detail_list": [{
      "storage_abnormal_detail_id":"123",
        "img_url":"http://123",
        "goods_name":"商品名称",
        "sku_barcode":"123QAQ",
        "sku_id":"34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
        "abnormal_type":4546,
        "grade":1,
        "batch_no":"6e119db085fb0045f9224cbdf7de9f1a",
        "abnormal_count":10,
        "remark":"仓库备注",
        "batch_due_date":"2018-11-19"
  }],

}
````

<a id="StorageRejectAbnormalDetail">异常任务仓库驳回 (WMS服务商 -> 考拉)</a>


请求URI：/wms/abnormaldetail/storageReject

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
storage\_abnormal\_detail\_id_List|List\<String \>（不超过255个字符）|是|仓库的异常数据idList
storage\_id|Long|是|仓库id
示例：

````json
{
  "storage_abnormal_detail_id_list": ["674555"],
  "storage_id":1234
}
````

## 出库申请相关
<a id="outboundApply">出库申请接口（WMS服务商 -> 考拉）</a>

请求URI:/wms/outbound/apply

请求参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
apply_no  | String  | 是 | 申请单号
type  | int | 是 | 申请类型（100：次品报废）
reason  | int | 是 | 申请原因（100：次品出库）
remark  | String  | 否 | 备注
apply_items | List\<<a href="#SkuDetail" target="_self">SkuDetail</a>\>| 是  | 申请单明细

示例：

````
{
  "reason": "出库申请单的原因",
  "apply_no": "apply123456",
  "type":100,
  "apply_items": [{
    "sku_id": "34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
    "good_count": 10,
    "bad_count": 10,
    "primary_defective_count": 10,
    "secondary_defective_count": 10,
    "advent_count": 10,
    "batch_detail": [{
        "batch_no": "6e119db085fb0045f9224cbdf7de9f1a",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      },
      {
        "batch_no": "4d45c03b678c12e2487fb8b20c673ba0",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      }
    ],
    "trace_detail": [{
        "inbound_no": "714721",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      },
      {
        "inbound_no": "359102",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      }
    ]
  }]
}
````

<a id="outboundApplyResult">出库申请审核结果推送（考拉 -> WMS服务商）</a>

请求URI：

请求参数

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
result | int |是|审核结果: 1:拒绝；0：通过
apply_no | String |是|出库申请单号
related_no | String | 否 |关联出库单号（result为0时必填）
reject_reason | String | 否 | 拒绝原因

````
示例：

{
  "result": 0,
  "apply_no": "OUT-APPLY-20181527128560151",
  "related_no": "20181527128560151",
  "reject_reason": "库存数据不一致"
}
````
## 冻结解冻相关
<a id ="kaolaFreeze">冻结推送接口(考拉发起)</a>

请求URI：

请求参数

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
freeze_no | String |是|冻结单号
reason | int | 是 | 冻结原因 冻结原因 0 QC布控拦截 1海关冻结 2商品待调查 3商品条码待重贴 4商品待测量 5库内丢失冻结 6待贴商品条码
outbound_intercept | int | 是 | 处理方式类型， 0不拦截 1拦截（已仓库已作业订单是否拦截）
remark  | String  | 否 | 备注
freeze_detail | List\<<a href="#freezeDetail" target="_self">FreezeDetail</a>\>| 是  | 冻结明细

示例：

````
{
  "freeze_no": "123456",
  "reason": 0,
  "outbound_intercept":0,
  "remark":"123"
  "freeze_detail": [{
    "sku_id": "34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
    "good_count": 10,
    "bad_count": 10,
    "primary_defective_count": 10,
    "secondary_defective_count": 10,
    "advent_count": 10,
    "batch_detail": [{
        "batch_no": "6e119db085fb0045f9224cbdf7de9f1a",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      },
      {
        "batch_no": "4d45c03b678c12e2487fb8b20c673ba0",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      }]
 
  }]
}
````

<a id ="kaolaFreezeCallback">冻结回调接口</a>

请求URI：/wms/freeze/callback

请求参数

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
freeze_no | String |是|冻结单号
remark  | String  | 否 | 备注
child_no | String | 是 | wms分批回传子单号
freeze_detail | List\<<a href="#FreezeDetail" target="_self">FreezeDetail</a>\>| 是  | 仓库实际冻结明细

示例：

````
{
  "freeze_no": "123456",
  "freeze_detail": [{
    "sku_id": "34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
    "good_count": 10,
    "bad_count": 10,
    "primary_defective_count": 10,
    "secondary_defective_count": 10,
    "advent_count": 10,
    "batch_detail": [{
        "batch_no": "6e119db085fb0045f9224cbdf7de9f1a",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      },
      {
        "batch_no": "4d45c03b678c12e2487fb8b20c673ba0",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      }]
 
  }]
}
````


<a id ="kaolaUnfreeze">解冻(考拉发起)</a>

请求URI：

请求参数

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
freeze_no | String |是|冻结单号
remark | String | 否 | 备注
freeze_detail | List\<<a href="#freezeDetail" target="_self">FreezeDetail</a>\>| 是  | 解冻明细

````
{
  "freeze_no": "123456",
  "remark":"已完成",
  "freeze_detail": [{
      "sku_id": "34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
      "good_count": 10,
      "bad_count": 10,
      "primary_defective_count": 10,
      "secondary_defective_count": 10,
      "advent_count": 10,
      "batch_detail": [{
          "batch_no": "6e119db085fb0045f9224cbdf7de9f1a",
          "good_count": 10,
          "bad_count": 10,
          "primary_defective_count": 10,
          "secondary_defective_count": 10,
          "advent_count": 10
        },
        {
          "batch_no": "4d45c03b678c12e2487fb8b20c673ba0",
          "good_count": 10,
          "bad_count": 10,
          "primary_defective_count": 10,
          "secondary_defective_count": 10,
          "advent_count": 10
        }]
   
    }]
}
````
响应参数：

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
freeze_no | String |是|冻结单号
result | int | 是|0失败 1成功
storage_id | int | 是 | 仓库id
freeze_detail | List\<<a href="#freezeDetail" target="_self">FreezeDetail</a>\>| 是  | 解冻明细
````
{
  "freeze_no": "123456",
  "result":1,
  "storage_id":123,
  "freeze_detail": [{
      "sku_id": "34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
      "good_count": 10,
      "bad_count": 10,
      "primary_defective_count": 10,
      "secondary_defective_count": 10,
      "advent_count": 10,
      "batch_detail": [{
          "batch_no": "6e119db085fb0045f9224cbdf7de9f1a",
          "good_count": 10,
          "bad_count": 10,
          "primary_defective_count": 10,
          "secondary_defective_count": 10,
          "advent_count": 10
        },
        {
          "batch_no": "4d45c03b678c12e2487fb8b20c673ba0",
          "good_count": 10,
          "bad_count": 10,
          "primary_defective_count": 10,
          "secondary_defective_count": 10,
          "advent_count": 10
        }]
   
    }]
}
````


<a id ="wmsFreeze">冻结(仓库发起)</a>

请求URI：/wms/freeze/apply

请求参数

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
freeze_no | String |是|冻结单号
reason | int | 是 | 冻结原因 0 QC布控拦截 1海关冻结 2商品待调查 3商品条码待重贴 4商品待测量 5库内丢失冻结 6待贴商品条码
outbound_intercept | int | 是 | 处理方式类型， 0不拦截 1拦截（已仓库已作业订单是否拦截）
freeze_detail | List\<<a href="#FreezeDetail" target="_self">FreezeDetail</a>\>| 是  | 申请单明细

示例：

````
{
  "freeze_no": "123456",
  "reason": 0,
  "outbound_intercept":0,
  "freeze_detail": [{
    "sku_id": "34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
    "good_count": 10,
    "bad_count": 10,
    "primary_defective_count": 10,
    "secondary_defective_count": 10,
    "advent_count": 10,
    "batch_detail": [{
        "batch_no": "6e119db085fb0045f9224cbdf7de9f1a",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      },
      {
        "batch_no": "4d45c03b678c12e2487fb8b20c673ba0",
        "good_count": 10,
        "bad_count": 10,
        "primary_defective_count": 10,
        "secondary_defective_count": 10,
        "advent_count": 10
      }]
 
  }]
}
````

## 其他
<a id ="SkuDeclarationCallback">报关报检单号回传接口(WMS服务商 -> 考拉)</a>

请求URI：/wms/skudeclaration/callback

请求参数

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
inbound_no |String|是|入库单号（采购单号或者转仓入库单号）
inbound_type|int|是|入库单类型 0:采购入库 1:调拨入库 和入库单推送时的类型一致
sku_items|List\<<a href="#SkuDeclaration">SkuDeclaration</a>\>|是|商品报关报检单号列表

示例：

````json
{
  "inbound_no": "676899",
  "inbound_type": 0,
  "sku_items": [{
    "sku_id": "N81-c6ecc19ffa5e42c1a12213b62ecf7486",
    "declare_no": "NO-243434",
    "declare_time": "2017-11-21 00:00:00",
    "inspect_no": "NO-243434",
    "inspect_time": "2017-11-2100:00:00"
  }, {
    "sku_id": "N81-V6ecc19ffa5e42c1a12213b62ecf7486",
    "declare_no": "NO-243434",
    "declare_time": "2017-11-21 00:00:00",
    "inspect_no": "NO-243434",
    "inspect_time": "2017-11-2100:00:00"
  }]
}
````

<a id ="SkuDeclaration">商品报关报检单号模型(SkuDeclaration)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id|String (不超过64个字符)|是|SkuId
declare_no|String|是|报关单号（保税仓采购入库时必填，区间调拨入库必填）
declare_time|String|是|报关时间 格式：yyyy-MM-dd HH:mm:ss
inspect_no|String|是|报检单号（保税仓采购入库时必填）
inspect_time|String|是|报检时间 格式：yyyy-MM-dd HH:mm:ss

<a id ="PackVideoCallback">打包视频回传接口(WMS服务商 -> 考拉)</a>


请求URI：/wms/packvideo/callback

请求参数:

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
order_ids|List\<String\>|是|订单号列表
urls|List\<String\>|是|打包视频链接

示例：

````json
{
  "order_ids": ["2018052019070950110940618"],
  "urls": ["http://1.192.90.130:8080/D:/shipin/2018-05-21/F_20180521_120440219688_1_18.avi"]
}
````

<a id ="DeclarationCallback">清关完成回调接口(WMS服务商 -> 考拉)</a>


请求URI：/wms/declaration/callback

请求参数:

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
out_orders|List\<<a href="#GoodsPassOrder">GoodsPassOrder</a>\>|是|清关订单号信息

示例：

````json
{
  "out_orders": [{
    "order_id": "2018051219300000209259934",
    "transport_order_id": "120417707245",
    "transport_service_code": "ZTO-GZ",
    "out_time": "2018-05-2115:58:09",
    "out_city": "广州"
  }]
}
````

<a id ="GoodsPassOrder">订单清关信息模型(GoodsPassOrder)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
order_id|String|是|订单号
transport\_order\_id|String|是|运单号
transport\_service\_code|String|是|物流商代码
out_time|String|是|出关时间 格式: yyyy-MM-dd HH:mm:ss
out_city|String|是|出关城市

<a id ="storageCapacityCallback">库容信息回传接口</a>

请求URI：/wms/storageCapacity/callback

请求参数:

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
locator\_info\_list|List\<<a href="#Locator">Locator</a>\>|是|仓库库容信息列表，一次最多回传100个

<a id ="Locator">商品库位信息模型(Locator)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
locator_id|String|是|库位编码
locator_type|int|是|库位类型：0托拍库位、1轻型库位、2高层库位、3条形库位、4其他库位
snapshot_date|String|是|快照时间
locator_length|long|是|库位体积:长mm
locator_width|long|是|库位体积:宽mm
locator_height|long|是|库位体积:高mm
locator_items|List\<<a href="#LocatorItems">LocatorItems</a>\>|是|库位商品信息

<a id ="LocatorItems">商品库位信息模型(LocatorItems)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id|String|是|skuid
sku_capacity|long|是|商品体积mm
batch_detail|List\<<a href="#BatchDetail" target="_self">BatchDetail</a>\>|是|出入库批次明细

<a id ="StorageAcsCallback">仓库回传运单和笼车关系给分拨中心接口</a>

请求URI：/wms/acs/cageBilloNoMapCallback

限制条件：必须一次性将当前笼车所有运单完整回调

返回参数：考拉对当前笼车和运单生成一个批次号，仓库将次批次号保存下来用于后期排查问题

请求参数:

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
casecar_no|String|是|笼车编号
order_billnos|List\<<a href="#OrderBillNo">OrderBillNo</a>\>|是|订单运单编号列表，一次性最多推送1000运单订单号

示例：

````json
{
  "order_billnos": [{
    "order_id": "2018051219300000209259934",
    "billno": "120417707245"
 
  },{
    "order_id": "2018051219300000209259933",
    "billno": "120417707246"
 
  }],
  "casecar_no": "F02561454"
}
````

响应参数:

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
allocate\_batch\_no|String|是|批次号
 

示例：

````json
{
  "success":true,
  "error_code":200,
  "error_msg":"",
  "allocate_batch_no":"20180928140300123"
}
````
<a id ="PushAcs">运单批次信息推送接口</a>


接口描述：因为一辆快递车绑定运单号过多，为防止出现报文过大引起超时情况，采用分片推送，考拉保证所有分片信息中不出现重复运单号

必要条件：仓库需允许考拉重复推送，保证接口幂等。

请求参数:

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
handover\_batch\_id|String|是|快递车交接次号
handover_time|String|是|交接时间 yyyy-MM-dd HH:mm:ss
license_no|String|是|车牌号
logistics_company|String|是|物流公司
current_shared|Integer|是|当前分片数 从0开始 
total_shared|Integer|是|总分片数,若总分片数是5，则当前分片数会从0,1,2,3,4依次推送 
total_count|Integer|是|交接批次运单总数量
order_billnos|List\<<a href="#OrderBillNo">OrderBillNo</a>\>|是|订单运单编号列表，一次性最多推送1000运单订单号

<a id ="OrderBillNo">订单运单信息模型(OrderBillNo)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
order_id|String|是|订单号
billno|String|是|运单号

<span id =""></span>
### 物流轨迹查询接口
名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------

<span id =""></span>
### 供应商全量库存同步接口(供应商直发接口WMS服务商无需对接)
名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------


<span id =""></span>
### 地推考拉小店订单回调接口(线下店接口WMS服务商无需对接)
名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------



##通用数据模型定义

<a id ="SkuDetail">商品出入库详情模型(SkuDetail)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id|String (不超过64个字符)|否|SkuId（skuId和货品id必填其一）
auction_id|Long|否|货品id（skuId和货品id必填其一）
purchase_id|long|否|【新增】采购单号，针对TC不拆箱理货的场景，为最早的溯源来源采购单号
good_count|int|是|出入库良品数量
bad_count|int|是|出入库次品数量
primary\_defective\_count|int|是|出入库一级残次数量
secondary\_defective\_count|int|是|出入库二级残次数量
advent_count|int|是|出入库临期品数量
batch_detail|List\<<a href="#BatchDetail" target="_self">BatchDetail</a>\>|否|出入库批次明细（WMS服务商回调必填，考拉推送数据非必填）
trace_detail|List\<<a href="#TraceDetail" target="_self">TraceDetail</a>\>|否|出入库溯源明细(兼容老的溯源接口，后续废弃)
purchase_stock|List\<<a href="#PurchaseStockIn" target="_self">PurchaseStockIn</a>\>|否|转仓入库，推送原始采购单考拉入库时间


````json
{
  "sku_id":"34922-68a3e5516d7a7dc21fbe0e7ee13bfc1c",
  "good_count":10,
  "bad_count":10,
  "primary_defective_count":10,
  "secondary_defective_count":10,
  "advent_count":10,
  "batch_detail":[
    {
      "batch_no":"6e119db085fb0045f9224cbdf7de9f1a",
      "good_count":10,
      "bad_count":10,
      "primary_defective_count":10,
      "secondary_defective_count":10,
      "advent_count":10
    },
    {
      "batch_no":"4d45c03b678c12e2487fb8b20c673ba0",
      "good_count":10,
      "bad_count":10,
      "primary_defective_count":10,
      "secondary_defective_count":10,
      "advent_count":10
    }
  ],
  "trace_detail":[
    {
      "inbound_no":"714721",
      "good_count":10,
      "bad_count":10,
      "primary_defective_count":10,
      "secondary_defective_count":10,
      "advent_count":10
    },
    {
      "inbound_no":"359102",
      "good_count":10,
      "bad_count":10,
      "primary_defective_count":10,
      "secondary_defective_count":10,
      "advent_count":10
    }
  ]
}
````
<a id ="BatchDetail">商品批次库存模型(BatchDetail)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
batch_no|String (不超过64个字符)|否|批次号 详情见<a href="#BatchInterpretation">批次相关概念（回传必传）</a>
origin_country|String|否|原产国代码 指定原产国发货
purchase_id|Long|否|采购单号 指定采购单发货
good_count|int|是|良品数量
bad_count|int|是|次品数量
primary\_defective\_count|int|是|一级残次数量
secondary\_defective\_count|int|是|二级残次数量
advent_count|int|是|临期品数量
sort|int|否|顺序（申报相关）

<a id ="ReturnBatchDetail">退货批次库存模型(ReturnBatchDetail)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
batch_no|String (不超过64个字符)|否|批次号 详情见<a href="#BatchInterpretation">批次相关概念</a>
origin_country|String|否|原产国代码 
purchase_id|long|是|采购单号 
good_count|int|是|良品数量
bad_count|int|是|次品数量
primary\_defective\_count|int|是|一级残次数量
secondary\_defective\_count|int|是|二级残次数量
advent_count|int|是|临期品数量
production_date|String|否|生产日期
expiration_date|String|否|失效日期
production_batch|String|否|由生产厂家提供 
serial_number|String|否|序列号管理的商品填写


<a id ="TraceDetail">商品溯源库存模型(TraceDetail)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
inbound_no|String (不超过64个字符)|是|入库单号（溯源场景就是采购单号）
good_count|int|是|良品数量
bad_count|int|是|次品数量
primary\_defective\_count|int|是|一级残次数量
secondary\_defective\_count|int|是|二级残次数量
advent_count|int|是|临期品数量

<a id ="LoadingDetails">装载清单(LoadingDetails)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
loading_no|String (不超过64个字符)|是|装载单号信息
pallet_details|List\<<a href="#PalletDetails" target="_self">PalletDetails</a>\>|是|托盘详情

<a id ="DeliveryOrders">交货单信息(DeliveryOrders)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
delivery_order_no|Long|是|交货单号信息
pallet_details|List\<<a href="#PalletDetails" target="_self">PalletDetails</a>\>|是|托盘详情
destination_storage_id|Long|是|目的RDC仓库id
destination_storage_name|String|是|目的RDC仓库名称

<a id ="PalletDetails">托盘详情(PalletDetails)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
pallet_no|String (不超过64个字符)|是|托盘单号信息
carton_details|List\<<a href="#CartonDetails" target="_self">CartonDetails</a>\>|是|装箱详情

<a id ="CartonDetails">装箱详情(CartonDetails)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
carton_no|String (不超过64个字符)|是|箱单号信息
outbound_no|String (不超过64个字符)|否|出库单单号
storage_id|long (不超过64个字符)|否|目的地仓库id
storage_name|String (不超过64个字符)|否|目的地仓库名称
weight|String (不超过64个字符)|否|箱重量
volume|String (不超过64个字符)|否|箱体积
damage_identification|int|否|损坏标识 0 正常 1 损坏
sku_details|List\<<a href="#SkuDetail" target="_self">SkuDetail</a>\>|是|sku详情

<a id ="PurchaseStockIn">采购入库(PurchaseStockIn)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
purchase_id|Long|是|采购单id
stock_in_time|Long|是|入库时间

<a id ="freezeDetail">QC布控商品冻结模型(FreezeDetail)</a>

名称  | 类型 | 必填 | 描述
------------- | ------------- | ------------- | -------------
sku_id |String (不超过64个字符)|是|仓库sku
good_count|int|否|良品数量
bad_count|int|否|次品数量
primary_defective_count|int|否|一级残次数量
secondary_defective_count|int|否|二级残次数量
advent_count|int|否|临期品数量
batch_detail|List\<<a href="#BatchDetail" target="_self">BatchDetail</a>\>|是|冻结批次

<a id ="countryms">原产国编码与原产国名对应关系</a>

code | 原产国 |
--- | ---|
101|阿富汗
102|巴林
103|孟加拉国
104|不丹
105|文莱
106|缅甸
107|柬埔寨
108|塞浦路斯
109|朝鲜
110|中国香港
111|印度
112|印度尼西亚
113|伊朗
114|伊拉克
115|以色列
116|日本
117|约旦
118|科威特
119|老挝
120|黎巴嫩
121|中国澳门
122|马来西亚
123|马尔代夫
124|蒙古
125|尼泊尔
126|阿曼
127|巴基斯坦
128|巴勒斯坦
129|菲律宾
130|卡塔尔
131|沙特阿拉伯
132|新加坡
133|韩国
134|斯里兰卡
135|叙利亚
136|泰国
137|土耳其
138|阿联酋
139|也门共和国
141|越南
142|中国
143|中国台湾
144|东帝汶
145|哈萨克斯坦
146|吉尔吉斯斯坦
147|塔吉克斯坦
148|土库曼斯坦
149|乌兹别克斯坦
201|阿尔及利亚
202|安哥拉
203|贝宁
204|博茨瓦那
205|布隆迪
206|喀麦隆
207|加那利群岛
208|佛得角
209|中非共和国
210|塞卜泰
211|乍得
212|科摩罗
213|刚果
214|吉布提
215|埃及
216|赤道几内亚
217|埃塞俄比亚
218|加蓬
219|冈比亚
220|加纳
221|几内亚
222|几内亚(比绍)
223|科特迪瓦
224|肯尼亚
225|利比里亚
226|利比亚
227|马达加斯加
228|马拉维
229|马里
230|毛里塔尼亚
231|毛里求斯
232|摩洛哥
233|莫桑比克
234|纳米比亚
235|尼日尔
236|尼日利亚
237|留尼汪
238|卢旺达
239|圣多美和普林西比
240|塞内加尔
241|塞舌尔
242|塞拉利昂
243|索马里
244|南非
245|西撒哈拉
246|苏丹
247|坦桑尼亚
248|多哥
249|突尼斯
250|乌干达
251|布基纳法索
252|民主刚果
253|赞比亚
254|津巴布韦
255|莱索托
256|梅利利亚
257|斯威士兰
258|厄立特里亚
259|马约特岛
301|比利时
302|丹麦
303|英国
304|德国
305|法国
306|爱尔兰
307|意大利
308|卢森堡
309|荷兰
310|希腊
311|葡萄牙
312|西班牙
313|阿尔巴尼亚
314|安道尔
315|奥地利
316|保加利亚
318|芬兰
320|直布罗陀
321|匈牙利
322|冰岛
323|列支敦士登
324|马耳他
325|摩纳哥
326|挪威
327|波兰
328|罗马尼亚
329|圣马力诺
330|瑞典
331|瑞士
334|爱沙尼亚
335|拉脱维亚
336|立陶宛
337|格鲁吉亚
338|亚美尼亚
339|阿塞拜疆
340|白俄罗斯
343|摩尔多瓦
344|俄罗斯联邦
347|乌克兰
349|塞尔维亚和黑山
350|斯洛文尼亚
351|克罗地亚
352|捷克共和国
353|斯洛伐克
354|马其顿
355|波斯尼亚-黑塞哥维那共和
356|梵蒂冈城国
401|安提瓜和巴布达
402|阿根廷
403|阿鲁巴岛
404|巴哈马
405|巴巴多斯
406|伯利兹
408|玻利维亚
409|博内尔
410|巴西
411|开曼群岛
412|智利
413|哥伦比亚
414|多米尼亚共和国
415|哥斯达黎加
416|古巴
417|库腊索岛
418|多米尼加共和国
419|厄瓜多尔
420|法属圭亚那
421|格林纳达
422|瓜德罗普
423|危地马拉
424|圭亚那
425|海地
426|洪都拉斯
427|牙买加
428|马提尼克
429|墨西哥
430|蒙特塞拉特
431|尼加拉瓜
432|巴拿马
433|巴拉圭
434|秘鲁
435|波多黎各
436|萨巴
437|圣卢西亚
438|圣马丁岛
439|圣文森特和格林纳丁斯
440|萨尔瓦多
441|苏里南
442|特立尼达和多巴哥
443|特克斯和凯科斯群岛
444|乌拉圭
445|委内瑞拉
446|英属维尔京群岛
447|圣其茨-尼维斯
448|圣皮埃尔和密克隆
449|荷属安地列斯群岛
450|安圭拉
501|加拿大
502|美国
503|格陵兰
504|百慕大
601|澳大利亚
602|库克群岛
603|斐济
604|盖比群岛
605|马克萨斯群岛
606|瑙鲁
607|新喀里多尼亚
608|瓦努阿图
609|新西兰
610|诺福克岛
611|巴布亚新几内亚
612|社会群岛
613|所罗门群岛
614|汤加
615|土阿莫土群岛
616|土布艾群岛
617|萨摩亚
618|基里巴斯
619|图瓦卢
620|密克罗尼西亚联邦
621|马绍尔群岛
622|帕劳共和国
623|法属波利尼西亚
625|瓦利斯和浮图纳

<a id ="declPort">清关口岸名称及对应代码</a>

清关口岸 | code |
--- | ---|
杭州电子口岸|2991
宁波北仑海关|3105
郑州电子口岸|4611
广州机场|5141
重庆电子口岸|8012
北京电子口岸|0127
天津电子口岸|0213
深圳电子口岸|5349
广州南沙口岸|5165
青岛电子口岸|4258
东莞保税物流中心|5220
苏州吴江综保区|2390
苏州工业园综保区|2381
金义综保区|2924
宁波梅山保税港区|3117
北京亦庄物流|0130
上海保税区|2246
广州萝岗|5133
福州加工|3520
义乌保税物流中心|2923
郑州新郑海关|4612
渝贸园区|8015
上海嘉定|2232
合肥出口加工区|3313
上海机场|2244
萝岗新银河|5224
平潭海关|3516
上海松江|2235
南沙新港|5166

<a id="encrypRSA ">EncrypRSA加签方法Java示例</a>
```
import org.apache.commons.codec.binary.Base64;
import org.apache.commons.lang3.StringUtils;
import org.apache.log4j.Logger;

import javax.crypto.Cipher;
import java.io.ByteArrayOutputStream;
import java.nio.charset.Charset;
import java.security.*;
import java.security.spec.PKCS8EncodedKeySpec;
import java.security.spec.X509EncodedKeySpec;

/**
 * 类: EncrypRSA <br>
 */
final class EncrypRSA {

    private static final Logger logger = Logger.getLogger(EncrypRSA.class);

    private static final char[] HEX_LOOKUP_STRING = new char[]{'0', '1', '2', '3', '4', '5', '6', '7', '8', '9', 'a',
            'b', 'c', 'd', 'e', 'f'};

    private static final int MAX_ENCRYPT_BLOCK = 117;

    private static final int MAX_DECRYPT_BLOCK = 128;

    public static final String SIGN_ALGORITHMS = "SHA1WithRSA";

    // 数字签名，密钥算法
    public static final String RSA_KEY_ALGORITHM = "RSA";

    /**
     * 本方法用于产生1024位RSA公私钥对。
     *
     * @return 私钥、公钥
     */
    protected static String[] genRSAKeyPair() {
        KeyPairGenerator rsaKeyGen = null;
        KeyPair rsaKeyPair = null;
        try {
            logger.error("Generating a pair of RSA key ... ");
            rsaKeyGen = KeyPairGenerator.getInstance(RSA_KEY_ALGORITHM);
            SecureRandom random = new SecureRandom();
            random.setSeed(("" + System.currentTimeMillis() * Math.random() * Math.random())
                    .getBytes(Charset.forName("UTF-8")));
            rsaKeyGen.initialize(1024, random);
            rsaKeyPair = rsaKeyGen.genKeyPair();
            PublicKey rsaPublic = rsaKeyPair.getPublic();
            PrivateKey rsaPrivate = rsaKeyPair.getPrivate();

            String privateAndPublic[] = new String[2];
            privateAndPublic[0] = bytesToHexStr(rsaPrivate.getEncoded());
            privateAndPublic[1] = bytesToHexStr(rsaPublic.getEncoded());
            logger.error("私钥:" + privateAndPublic[0]);
            logger.error("公钥:" + privateAndPublic[1]);
            logger.error("1024-bit RSA key GENERATED.");
            System.out.println("私钥:" + privateAndPublic[0]);
            System.out.println("公钥:" + privateAndPublic[1]);

            return privateAndPublic;
        } catch (Exception e) {
            logger.error("genRSAKeyPair error：" + e.getMessage(), e);
            return null;
        }
    }


    /**
     * 公钥加密
     *
     * @param publicKey 公钥
     * @param src       明文
     * @param encode    编码方式
     * @return
     * @throws Exception
     */
    protected static String encrypt(PublicKey publicKey, String src, String encode) throws Exception {
        Cipher cipher = Cipher.getInstance(RSA_KEY_ALGORITHM);
        cipher.init(Cipher.ENCRYPT_MODE, publicKey);
        byte[] data = src.getBytes(encode);
        int inputLen = data.length;
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        int offSet = 0;
        byte[] cache;
        int i = 0;
        // 对数据分段加密
        while (inputLen - offSet > 0) {
            if (inputLen - offSet > MAX_ENCRYPT_BLOCK) {
                cache = cipher.doFinal(data, offSet, MAX_ENCRYPT_BLOCK);
            } else {
                cache = cipher.doFinal(data, offSet, inputLen - offSet);
            }
            out.write(cache, 0, cache.length);
            i++;
            offSet = i * MAX_ENCRYPT_BLOCK;
        }
        byte[] encryptedData = out.toByteArray();
        out.close();
        return Base64.encodeBase64String(encryptedData);
    }

    /**
     * 私钥解密
     *
     * @param privateKey 私钥
     * @param data       密文
     * @param encode     编码方式
     * @return
     * @throws Exception
     */
    protected static String decrypt(PrivateKey privateKey, String data, String encode) throws Exception {
        Cipher cipher = Cipher.getInstance(RSA_KEY_ALGORITHM);
        cipher.init(Cipher.DECRYPT_MODE, privateKey);
        byte[] encryptedData = Base64.decodeBase64(data);
        int inputLen = encryptedData.length;
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        int offSet = 0;
        byte[] cache;
        int i = 0;
        // 对数据分段解密
        while (inputLen - offSet > 0) {
            if (inputLen - offSet > MAX_DECRYPT_BLOCK) {
                cache = cipher.doFinal(encryptedData, offSet, MAX_DECRYPT_BLOCK);
            } else {
                cache = cipher.doFinal(encryptedData, offSet, inputLen - offSet);
            }
            out.write(cache, 0, cache.length);
            i++;
            offSet = i * MAX_DECRYPT_BLOCK;
        }
        byte[] decryptedData = out.toByteArray();
        out.close();
        return new String(decryptedData, encode);
    }

    protected static String bytesToHexStr(byte[] bcd) {
        StringBuffer s = new StringBuffer(bcd.length * 2);
        byte[] arr$ = bcd;
        int len$ = bcd.length;

        for (int i$ = 0; i$ < len$; ++i$) {
            byte aBcd = arr$[i$];
            s.append(HEX_LOOKUP_STRING[aBcd >>> 4 & 15]);
            s.append(HEX_LOOKUP_STRING[aBcd & 15]);
        }

        return s.toString();
    }

    protected static byte[] hexStrToBytes(String s) {
        byte[] bytes = new byte[s.length() / 2];

        for (int i = 0; i < bytes.length; ++i) {
            bytes[i] = (byte) Integer.parseInt(s.substring(2 * i, 2 * i + 2), 16);
        }

        return bytes;
    }

    /**
     * 得到私钥对象
     *
     * @param key 密钥字符串（经过16进制编码）
     * @throws Exception
     */
    protected static PrivateKey getPrivateKey(String key) throws Exception {
        try {
            byte[] keyBytes = hexStrToBytes(key.trim());
            PKCS8EncodedKeySpec keySpec = new PKCS8EncodedKeySpec(keyBytes);
            KeyFactory keyFactory = KeyFactory.getInstance(RSA_KEY_ALGORITHM);
            return keyFactory.generatePrivate(keySpec);
        } catch (Exception e) {
            String info = "getPrivateKey failed: " + key + " | " + e.getMessage();
            logger.error(info, e);
            throw e;
        }
    }

    /**
     * 得到公钥对象
     *
     * @param key 密钥字符串（经过16进制编码）
     * @throws Exception
     */
    protected static PublicKey getPublicKey(String key) throws Exception {
        java.security.Security.addProvider(new org.bouncycastle.jce.provider.BouncyCastleProvider());
        try {
            byte[] keyBytes = hexStrToBytes(key.trim());
            X509EncodedKeySpec keySpec = new X509EncodedKeySpec(keyBytes);
            KeyFactory keyFactory = KeyFactory.getInstance(RSA_KEY_ALGORITHM);
            return keyFactory.generatePublic(keySpec);
        } catch (Exception e) {
            String info = "getPublicKey failed: " + key + " | " + e.getMessage();
            logger.error(info, e);
            throw e;
        }
    }

    /**
     * 本方法使用SHA1withRSA签名算法产生签名
     *
     * @param privateKey privateKey 签名时使用的私钥(16进制编码)
     * @param src        src 签名的原字符串
     * @return String 签名的返回结果(16进制编码)。当产生签名出错的时候，返回null。
     * @throws PayException
     */
    public static String sign(PrivateKey privateKey, String src, String encode) throws Exception {
        try {
            Signature sigEng = Signature.getInstance(SIGN_ALGORITHMS);
            sigEng.initSign(privateKey);
            sigEng.update(src.getBytes(encode));
            byte[] signature = sigEng.sign();
            return bytesToHexStr(signature);
        } catch (Exception e) {
            String info = "sign failed: " + src + " | " + e.getMessage();
            logger.error(info, e);
            throw e;
        }
    }

    /**
     * 本方法使用SHA1withRSA签名算法验证签名
     *
     * @param publicKey pubKey 验证签名时使用的公钥(16进制编码)
     * @param sign      sign 签名结果(16进制编码)
     * @param src       src 签名的原字符串
     * @throws NoSuchAlgorithmException
     * @throws InvalidKeyException
     * @throws PayException             验证失败时抛出异常
     */
    public static boolean verify(PublicKey publicKey, String sign, String src, String encode) throws Exception {
        if (StringUtils.isBlank(sign) /*|| StringUtils.isBlank(src)*/) {
            throw new RuntimeException("sign or src isBlank");
        }
        Signature sigEng = Signature.getInstance("SHA1withRSA");
        sigEng.initVerify(publicKey);
        sigEng.update(src.getBytes(encode));
        byte[] sign1 = hexStrToBytes(sign);
        if (!sigEng.verify(sign1)) {
            throw new RuntimeException("验证签名失败");
        }
        return true;
    }


    public static void main(String[] args) throws Exception {
        // 生成公私钥
        String[] genRSAKeyPair = genRSAKeyPair();

        String privateKey = "30820276020100300d06092a864886f70d0101010500048202603082025c02010002818100853f6c3a00a32c8b79de3c9a984e27df4eb8851c834bc7555901bf3e65fc497ba58eb5e9ffa3527ad292792d8114fb6f4ac36f36aa0c524471bfff7e519dc0df72967b04dcc2f394c17c4e8d01aa87ff60868fcb5e37eb63918cc199656ae0f4b9b966ecbbe6cf906919c070cdbc3bc1bf6bf54bfe4d7be0569127bd5a3eda8102030100010281804188fd08d6116b323a41349b70775822fb8bc3644fab30a1e881f47693206f5fd2008bb6481622d5e7c544b63dbb7d22b2a9c6842344a61da5b8a1c7960ab9b635ef5391ce9b0e5e80a4cf145203cc954550755fd174d833e2244a9647333a167a8fb30ec838ad82b0a0eed41032f9bdf79508201e596e82b7647765eba7a7f5024100cd1b866c7783f362d20034418c2725e74115e0412895a8b0c123a89f1a92f448b7504fe8f09dc90ae97b1d4bbe6f221e1ea9920e9701257faee19c176a364b7b024100a64f59532574a67bda6966ae792c71847267ffdb5b23b2622aa3e136111b98f2a8668508ad2214463ef7283743547ca17f342343b4b0b630d3fa4e8bc694233302403f27317da6530f96a6d87f3e8b7be654cd1a82412dd0deef0599082b6d10407d3f4c503e860fdf3e27e3cb826df1640ce81e0825cbe3037bcc0a1578b430618f0241009180f6cbb2077ee8f94c22141fdbec6d4e9302dcedbe2b818b80d9b72dfc91322c779588e3c0df301e42ab22be7b9a96c8eddab48fcfd376a0df6bfd0a7decd50240074a1fc739fa24a2c2febba824c0dc53c6897e00516e31faacf05f282a8ede0dd415acc1ba3ae7c5541fc12e68fbcd80e07ee0ce871a78023cb62c7dc61c5c6f";
        String publicKey = "30819f300d06092a864886f70d010101050003818d0030818902818100853f6c3a00a32c8b79de3c9a984e27df4eb8851c834bc7555901bf3e65fc497ba58eb5e9ffa3527ad292792d8114fb6f4ac36f36aa0c524471bfff7e519dc0df72967b04dcc2f394c17c4e8d01aa87ff60868fcb5e37eb63918cc199656ae0f4b9b966ecbbe6cf906919c070cdbc3bc1bf6bf54bfe4d7be0569127bd5a3eda810203010001";

        String aaa = "";

        // 用私钥加签
        String ccc = sign(getPrivateKey(privateKey), aaa, "UTF-8");

        // 用公钥解签
        boolean verify = verify(getPublicKey(publicKey), ccc, aaa, "UTF-8");

        System.out.println(verify);
    }

}
```
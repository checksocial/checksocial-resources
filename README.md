# CheckSocial 资料库

这里汇总 CheckSocial 网页端的 11 项检测、文件规范和结果说明。可从[官网](https://checksocial.ai)进入后台，或查看[使用指南](https://checksocial.ai/guides/)和[常见问题](https://checksocial.ai/faq/)。

## 按问题查找资料

- [如何按国家整理号码](https://github.com/checksocial/checksocial-resources/issues/7)
- [如何区分号码状态、平台开通和活跃度](https://github.com/checksocial/checksocial-resources/discussions/1)
- [如何估算检测费用](https://github.com/checksocial/checksocial-resources/issues/4)
- 浏览全部 [Issues](https://github.com/checksocial/checksocial-resources/issues) 和 [Discussions](https://github.com/checksocial/checksocial-resources/discussions)

## 检测项目录

| 平台或用途 | 检测项 |
|---|---|
| WhatsApp | [开通检测](https://checksocial.ai/whatsapp/number-checker/) · [活跃度检测](https://checksocial.ai/whatsapp/activity-checker/) · [头像画像检测](https://checksocial.ai/whatsapp/profile-checker/) |
| Telegram | [开通检测](https://checksocial.ai/telegram/number-checker/) · [活跃度检测](https://checksocial.ai/telegram/activity-checker/) · [头像画像检测](https://checksocial.ai/telegram/profile-checker/) |
| iMessage | [开通检测](https://checksocial.ai/imessage/number-checker/) |
| RCS | [开通检测](https://checksocial.ai/rcs/number-checker/) |
| Facebook | [开通检测](https://checksocial.ai/facebook/number-checker/) |
| 号码状态 | [空号检测](https://checksocial.ai/phone/number-validation/) |
| 网络信息 | [运营商检测](https://checksocial.ai/phone/carrier-lookup/) |

## 准备文件

支持 TXT、CSV，最大 100 MB，编码可用 UTF-8 或 GBK。每行一个号码，CSV 读取第一列。号码可带或不带国家区号。系统会清理空格、横线和括号，统一格式并去重。

每个任务只选一个国家和一个检测项。上传后可手动修改识别出的国家。其他国家的号码不参与本次检测，混合名单请按国家分开提交。

## 解读结果

结果都是 Excel 表格。全部结果包含每个号码的全部字段，有效名单只包含符合当前检测条件的号码，不符合条件的号码可以另外下载无效名单。

| 要核对的问题 | 查看方法 |
|---|---|
| 号码是否在用 | 查看空号检测结果。平台开通状态不能说明号码仍在用。 |
| 最近一次可见的在线时间 | WhatsApp 活跃度表查看 `last_active_at`，Telegram 活跃度表查看 `last_seen_at`。两张表的 `active_days` 都表示距最近一次在线的天数。 |
| 头像链接为空 | 可能没有头像，也可能是对方的隐私设置导致无法获取头像。 |
| 头像属性为空 | 可能没有获取到头像，也可能是照片判断不出来。先看 `avatar_url`，不能据此判断账号是否开通。 |
| 查到了运营商，为什么有效名单里没有这个号码 | 有效名单要求线路类型 `number_type` 有值。仅返回运营商 `carrier` 的记录可在全部结果中查看。 |

## 计费和退款

提交时按有效条数预扣，完成后按有结论的条数结算。明确的未开通结果也属于有结论。去重后的有效号码需达到该检测项的最低提交条数才能提交。有结论的条数少于最低提交条数时，按最低提交条数计费。具体单价和最低提交条数见[价格页](https://checksocial.ai/pricing/)。

多扣部分自动退回。关闭网页不影响任务。任务失败会全额退款，超过 24 小时仍未完成的任务自动失败并全额退款。

## 合理使用

检测结果反映的是检测当时平台给出的状态，不代表身份核验、号码归属，也不代表对方同意被联系。请只检测你有权处理的号码，并遵守适用的隐私法规和各平台条款。

WhatsApp、Telegram、iMessage、RCS、Facebook 等名称及商标归各自所有者，与 CheckSocial 无隶属或背书关系。

---

由 CheckSocial 维护。可通过 [Telegram 联系客服](https://t.me/checksocial)。

*最后核对日期 2026-12-29*

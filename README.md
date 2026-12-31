# Kita AI · 三端互动 Demo

[在 GitHub Actions 发布](https://github.com/erichoang996-commits/kitaai/actions/workflows/demo.yml) · [发布成功后打开演示](https://erichoang996-commits.github.io/kitaai/)

[下载可离线操作的 ZIP](https://github.com/erichoang996-commits/kitaai/archive/refs/heads/main.zip) · 解压后打开 public/index.html 即可使用三端。

首次发布前在 [Settings → Pages](https://github.com/erichoang996-commits/kitaai/settings/pages) 选择 GitHub Actions 作为 Source。

在 Actions 选择 **Publish Kita AI Demo → Run workflow → main → Run workflow**。完成后打开运行记录中的 github-pages 链接。

当前为 V3.0 第 23 版内测。顶部切换官网、工作台与管理端。只使用虚构数据，进度保存在当前浏览器中。真实 AI、WhatsApp、支付和邮件均未接入。仓库只包含单文件 Demo、预览图和发布配置。

## 第 23 版体验

1. 按下方第 21、22 版说明完成原报价签约、变更申请和内部审批。
2. 在订单内已批准的变更单点击「发送到聊天」。核对会话、版本与追加金额，签发新的演示买方验证码。
3. 顾客聊天中找到补充协议，输入新验证码并接受。回订单点击增补任务链接。原报价、原任务与账目保持不变。
4. 也可以尝试撤回或拒绝另一份补充协议。此版本只演练网站内确认，未提供正式电子签章或自动收费。

<img src="examples/add23.png" alt="手机端补充协议接受记录" width="325">

## 第 22 版体验

1. 先按下方第 21 版的步骤接受报价，并申请增加商品摄影。
2. 在工作台「订单」找到红色变更申请，填写追加费用 250.50、增加天数 3、有效期 14 天，预览原单与估价合计的差异。
3. 提交审批。默认可单人批准。若启用了多人审批，可通过「玩法」切换管理员，再进入「订单」审批。
4. 点击「退回草稿」重新估价，展开历史版本查看原估价和审批人。内部审批不会改动原订单、自动收费或发送补充协议。

<img src="examples/change22.png" alt="手机端变更估价及审批" width="325">

## 第 21 版体验

1. 在顾客聊天输入「我要做一个网店，有 50 个商品，需要在线支付和配送，预算 RM5000」。
2. 工作台收件箱审核报价，勾选「交付计划」，三项分别填 7、14、21 天，指定负责人并填写排除项和客户配合事项。
3. 提交、批准并发到聊天。签发买方验证码，回到顾客聊天用验证码接受报价。订单中可直接定位各项交付任务。
4. 在已签报价中选择「申请变更」，填写新增事项。订单内显示红色待估价草稿，原金额和任务保持不变。

<img src="examples/plan21.png" alt="交付计划与任务链接" width="325">

## 第 20 版体验

1. 在顾客聊天输入「我要做一个网店，有 50 个商品，需要在线支付和配送，预算 RM5000」。
2. 工作台 → 设置 → 审批门槛，合同金额设为 4000，所需审批人数设为 3，开启管理员先审、所有者终审并保存。
3. 工作台收件箱打开该访客，提交 RM4800 的报价。通过顶部「玩法」依次切换到 Mina 和 Noor，各批准一次。
4. 点击顶部「工作台」回到所有者身份，打开审批列表并完成终审，再手动发送到聊天。仅模拟发送，不会实际扣费。

![两位管理员已审批](examples/triple20.png)
<img src="examples/triple20-mobile.png" alt="手机端审批进度" width="320">

## 第 19 版体验

- **官网与工作台** 最近的顾客聊天发出消息后，在工作台收件箱选择对应访客并人工接管。点击「向访客发送文件」并确认，回到顾客聊天打开「收到的文件」。支持 UTF-8 TXT，每份最多 8 KiB。
- **渠道** 工作台内选择「渠道 → 模拟接收文件」，在收件箱打开 WhatsApp Demo 的 kitafold-demo.txt。使用本地样本，不会发出真实消息。
- **知识库** 在「文件」上传内容为 Warranty covers fittings. 的 TXT，审核发布后检索「保修」。结果显示原文和版本，点击条目可回查来源。当前支持十组常用业务词的七语检索。

### 模拟渠道附件
![收件箱中的本地测试文件](examples/channel19.png)
### 检索已发布知识
![七语词表检索](examples/lookup19.png)
### 手机接收附件
<img src="examples/delivery19.png" alt="顾客聊天中的纯文本预览" width="325">

## 更多体验
- 工作台中打开试聊，运行报价回放。初始目录应通过 32 条，支付价格改成 RM 1200 后可看到 24 条差异。
- 点击铃铛查看待办，筛选逾期任务并标记完成。
- 管理端打开成本管理，试算费用、发布限额或将历史版本加载为草稿。

### 官网
![官网](examples/website.png)
### 工作台
![工作台](examples/workspace.png)
### 管理端
![管理端](examples/admin.png)
### 多语言报价回放
![回放](examples/replay.png)

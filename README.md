# 趣味 Next.js 项目集

13 个独立的小工具。每个目录都有自己的依赖、锁文件和页面入口。仓库根目录没有统一服务，不需要一次启动所有项目。

## 先试会议成本计时器

用 Node.js 22 或 24 和 npm。在仓库根目录进入子项目，按锁文件安装依赖，启动只监听本机的开发服务。

```bash
cd meeting-cost-clock
npm ci
npm run dev -- --hostname 127.0.0.1
```

打开 <http://127.0.0.1:3006/>。填写模拟参会人数和时薪，开始计时后查看估算成本。无需注册或 API Key。结束后按 Ctrl+C 停止服务。

其他工具同样从各自目录运行。端口以各自的 `package.json` 或终端输出为准。已有服务占用端口时，先核对它是什么，不要关闭无关进程。

## 项目入口

| 应用 | 入口 | 试用说明 |
| --- | --- | --- |
| YouTube Title Gen | [clip-title-gen](clip-title-gen/) | 根据输入和模板生成标题草稿，不保证点击率。 |
| Domain Scorer | [domain-scorer](domain-scorer/) | 按名字特征给参考分，不查询成交价或可注册状态。 |
| Invoice Generator | [invoice-generator](invoice-generator/) | 填写和导出发票样式，不是报税或开票平台。 |
| Link In Bio | [link-in-bio](link-in-bio/) | 编辑链接页并预览，试用用合成内容。 |
| Meeting Cost Clock | [meeting-cost-clock](meeting-cost-clock/) | 按输入人数、时薪和经过时间估算成本。 |
| Newsletter Digest | [newsletter-digest](newsletter-digest/) | 用演示订阅数据整理简报，示例标题不是实时新闻。 |
| Price Pilot | [price-pilot](price-pilot/) | 用仓内数据和输入假设算短租定价参考，不代表实时行情。 |
| Resume Scorer | [resume-scorer](resume-scorer/) | 按规则点评简历文本，用样例而非真实个人资料试用。 |
| Thread Forge | [thread-forge](thread-forge/) | 把长文整理成串文草稿，不等于发布到 X。 |
| Habit Streak | [habit-streak](habit-streak/) | 体验习惯打卡和连续记录。 |
| 汉字笔顺练习器 | [stroke-order-trainer](stroke-order-trainer/) | 查看与逐步练习笔顺。 |
| 声调闯关 | [tone-trainer](tone-trainer/) | 练习普通话声调。 |
| HSK 词汇星图 | [vocab-starmap](vocab-starmap/) | 按词汇星图探索练习内容。 |

## 本地验证

单个应用的生产构建在对应目录运行 `npm run build`。跨项目回归用例 [tests/hardening.test.cjs](tests/hardening.test.cjs) 需要六个子项目安装各自的锁定依赖，因为测试直接用它们的 TypeScript：

```bash
for app in stroke-order-trainer link-in-bio thread-forge newsletter-digest meeting-cost-clock tone-trainer; do
  (cd "$app" && npm ci) || exit 1
done
node --test tests/hardening.test.cjs
```

回归测试覆盖笔顺切换、损坏的本地存储、导出内容和剪贴板失败分支。不代表 13 个工具都完成了浏览器、导出或部署验收。不要把真实简历、账单或内部资料提交到仓库。

# 趣味 Next.js 项目集 · Fun Next Tools

13 个独立的 Next.js 小工具合集（出海 SaaS 工具 + 中文教学小应用）。每个子目录都有自己的 `package.json`、依赖锁文件和页面入口。仓库根目录没有统一服务，不需要一次启动所有项目。

## 先试会议成本计时器

使用 Node.js 22 或 24 和 npm。在仓库根目录进入任一子项目，按锁文件安装依赖，启动只监听本机的开发服务：

```bash
git clone https://github.com/shengdabai/Fun-Next-Tools.git
cd Fun-Next-Tools/meeting-cost-clock
npm ci
npm run dev -- --hostname 127.0.0.1
```

打开 <http://127.0.0.1:3006/>。填写模拟参会人数和时薪，开始计时后查看估算成本。无需注册或 API Key。结束后按 Ctrl+C 停止服务。

其他工具同样从各自目录运行，常用命令统一为 `npm ci`、`npm run dev -- --hostname 127.0.0.1`、`npm run build` 和 `npm run start`。端口以各自的 `package.json` 或终端输出为准。已有服务占用端口时，先核对它是什么，不要关闭无关进程。

## 13 个独立应用索引

| 目录 | 应用名称 | 分类 | 默认端口 | 试用说明 |
| --- | --- | --- | :---: | --- |
| [`clip-title-gen/`](clip-title-gen/) | YouTube Title Gen | 出海 SaaS 工具 | 3008 | 根据输入和模板生成标题草稿，不保证点击率。 |
| [`domain-scorer/`](domain-scorer/) | Domain Scorer | 出海 SaaS 工具 | 3009 | 按名字特征给参考分，不查询成交价或可注册状态。 |
| [`habit-streak/`](habit-streak/) | Habit Streak | 效率工具 | 3007 | 体验习惯打卡、热力图和连续记录（含 `tests/` 单元测试）。 |
| [`invoice-generator/`](invoice-generator/) | Invoice Generator | 出海 SaaS 工具 | 3003 | 填写和导出发票样式，不是报税或开票平台。 |
| [`link-in-bio/`](link-in-bio/) | Link In Bio | 出海 SaaS 工具 | 3010 | 编辑链接页并预览/导出，试用用合成内容。 |
| [`meeting-cost-clock/`](meeting-cost-clock/) | Meeting Cost Clock | 出海 SaaS 工具 | 3006 | 按输入人数、时薪和经过时间估算会议成本。 |
| [`newsletter-digest/`](newsletter-digest/) | Newsletter Digest | 出海 SaaS 工具 | 3011 | 用演示订阅数据整理简报，示例标题不是实时新闻。 |
| [`price-pilot/`](price-pilot/) | Price Pilot | 出海 SaaS 工具 | 3012 | 用仓内数据和输入假设算短租定价参考，不代表实时行情。 |
| [`resume-scorer/`](resume-scorer/) | Resume Scorer | 出海 SaaS 工具 | 3004 | 按规则点评简历文本，用样例而非真实个人资料试用。 |
| [`thread-forge/`](thread-forge/) | Thread Forge | 出海 SaaS 工具 | 3005 | 把长文整理成串文草稿，不等于发布到 X。 |
| [`stroke-order-trainer/`](stroke-order-trainer/) | 汉字笔顺练习器 | 中文教学 | 3000 | 查看与逐步练习汉字笔顺。 |
| [`tone-trainer/`](tone-trainer/) | 声调闯关 | 中文教学 | 3001 | 练习普通话声调与记录最佳成绩。 |
| [`vocab-starmap/`](vocab-starmap/) | HSK 词汇星图 | 中文教学 | 3002 | 基于 D3 的 HSK 词汇星图可视化与练习。 |

## 目录结构

```text
Fun-Next-Tools/
├── <app-name>/                 # 13 个独立 Next.js 15 + React 19 + TypeScript 应用
│   ├── package.json            # 各应用独立依赖与 dev / build / start 脚本
│   ├── next.config.js
│   └── src/app/                # Next.js App Router 页面入口
├── habit-streak/tests/         # Habit Streak 单元测试（page.test.mjs, storage.test.mjs）
├── tests/hardening.test.cjs    # 跨项目回归测试（覆盖 6 个子项目）
├── .github/dependabot.yml      # 依赖更新配置
└── LICENSE                     # MIT 开源许可
```

## 本地验证与构建

单个应用的生产构建与启动在对应子目录执行：

```bash
cd <app-name>
npm ci
npm run build
npm run start
```

运行 `habit-streak` 单元测试：

```bash
node --test habit-streak/tests/*.test.mjs
```

跨项目回归用例 [`tests/hardening.test.cjs`](tests/hardening.test.cjs) 需要六个子项目安装各自的锁定依赖，因为测试直接用它们的 TypeScript：

```bash
for app in stroke-order-trainer link-in-bio thread-forge newsletter-digest meeting-cost-clock tone-trainer; do
  (cd "$app" && npm ci) || exit 1
done
node --test tests/hardening.test.cjs
```

回归测试覆盖笔顺切换、损坏的本地存储、导出内容和剪贴板失败分支。不代表 13 个工具都完成了浏览器、导出或部署验收。不要把真实简历、账单或内部资料提交到仓库。

## 许可

本项目采用 [MIT License](LICENSE) 开源许可。

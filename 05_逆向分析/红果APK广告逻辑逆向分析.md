# 红果免费漫剧 APK 广告逻辑逆向分析

| 项目 | 内容 |
| --- | --- |
| 分析对象 | `/Users/nickallen/Downloads/base.apk` |
| 应用身份 | `com.kylin.read`，versionName 7.4.7.32，versionCode 74732 |
| 设备参照 | Xiaomi 25098PN5AC / Android 17（与四轮真机日志一致） |
| 分析日期 | 2026-12-09 |
| 分析方式 | 静态逆向（aapt / dexdump / dex 字符串索引），未联网、未修改目标应用 |
| 配套文档 | `../02_文档与原型/广告跳过助手_项目全流程记录.md`（真机实证） |

---

## 一、结论先行

对 147 MB 的 APK、26 个 dex（约 144 万条字符串）完成静态逆向后，四个核心结论如下：

1. **广告体系是字节系「番茄 OneStop 一站式广告 SDK + 红果自有 `com.dragon.read.ad` 业务层」的双层结构**，不是简单的弹窗控件。广告以「数据模型驱动 + 视图容器 + Lynx 动态渲染」方式插入到正片流中。
2. **竖屏广告的「上滑继续观看短剧」是可读的原生 `TextView`**，由 `LGQ9G969/Q9G6.Q9G6()` 写入；同一个 TextView 用 `Gq9Gg6Qg(J)` 显示倒计时秒数。这从 APK 层面**证实**了四轮真机日志的结论——竖屏提示可作为可靠触发信号，倒计时文案必须排除。
3. **横屏/全屏广告的提示与倒计时由 Lynx 自绘渲染**，dex 中不存在「上滑继续观看剧集」字符串；View 层仅保留 `onCountDownFinish 可滑动`、`强制观看，开始倒计时`、`skipLandingPageIsFinished` 等内部日志。这解释了为什么无障碍节点树读不到横屏提示——**不是漏扫，是根本不存在于节点树**。
4. **APK 内部已有明确的横竖屏决策枚举** `ALLOW_PORTRAIT` / `ALLOW_LANDSCAPE_NON_OUTER` / `SUPPRESS_LANDSCAPE_OUTER`，以及强制观看时长 `getForceTime()`。外部工具无法直接调用这些内部状态，只能依靠**可观测的界面变化**（广告角标出现/撤下）做阶段判断——这正是现有 1.0.8「阶段感知」方案的设计依据，逆向结果支持继续沿该方向优化，而非退回猜词规则。

---

## 二、APK 基础信息与技术栈

### 2.1 基础属性

| 项 | 值 |
| --- | --- |
| 包名 | `com.kylin.read`（内部代码包 `com.dragon.read`） |
| 版本 | 7.4.7.32 / 74732 |
| minSdk / targetSdk | 21 / 35 |
| 文件规模 | 147 MB 安装包，解压后约 370 MB，23,747 个文件 |
| dex 数量 | 26 个（classes.dex ~ classes26.dex），共约 253 MB |
| native 库 | 122 个 `.so`，含 `libhost.so`(7.5MB)、`liblynx.so`(4.9MB)、`libkrypton*.so`、`libTTWebViewSdkFlipped.so`、`libanimax.so` 等 |

### 2.2 关键 SDK 识别

| 标识 | 含义 |
| --- | --- |
| `com.bytedance.admetaversesdk` | 字节广告元界 SDK，提供 `BaseAdData` / `BannerAdData` / `InspireAdData` |
| `com.bytedance.tomato.onestop.base.model.OneStopAdModel/OneStopAdData` | 番茄一站式广告统一数据模型 |
| `com.dragon.read.ad.*` | 红果自有广告业务层（本次分析重点） |
| `com.dragon.read.pbrpc.AdContext / AdUrlData / InsertAdRitType` | 广告上下文、广告链接、插入广告位类型 |
| `com.dragon.read.ad.cep.AdCepManager` | 广告 CEP（复杂事件处理）管理器 |
| Lynx / `liblynx.so` | 字节跨端渲染框架，用于广告界面与提示的自绘渲染 |
| 穿山甲（Pangolin / TTAd） | 日志中出现 `穿山甲摇一摇`、`isPangleAd`、`enable_ttad0_ua` 等开关 |

---

## 三、广告插入体系：类型、触发与决策

### 3.1 广告类型全景（依据类名与日志字符串）

| 广告类型 | 关键类 / 证据 | 说明 |
| --- | --- | --- |
| 竖屏短剧中插 | `LGQ9G969/Q9G6`（上滑提示 TextView） | 本次工具主要处理对象 |
| 横屏/全屏短剧中插 | `SeriesLandscapeAdOneStopView`、`NativeSeriesLandscapeAdOneStopView`、`LandscapeOneStopAdModel` | 日志标签 `[横版短剧中插]` |
| 漫剧/漫画中插 | `CartoonOneStopAdPresenter`、`CartoonOneStopAdView`，日志 `[漫画中插广告]` / `mannor_comics` | 用户所说「红果免费漫剧」对应链路 |
| 章前品牌广告 | `BrandChapterFrontAdPresenter`，日志 `[品牌topView]` | 有独立强制观看倒计时 |
| 章末广告 | `KylinChapterEndAdServiceImpl`、`BsChapterEndAdService` | 章末打赏/激励入口 |
| 开屏广告 | `OpeningScreenADActivity`、`getSplashAdView` | 有 VIP/免广/卸载重装保护开关 |
| 激励视频 | `BsRewardService`、`ExcitationAdProductData` | 用户主动观看换权益 |
| 信息流/暗投广告 | `loadInfoFlowAd`、`音频页播放页暗投信息流广告` | 非视频播放主链路 |
| 摇一摇广告 | `[穿山甲摇一摇]` 系列日志 | 感应器触发 |

### 3.2 插入触发链（反汇编日志字符串还原）

广告插入遵循「触发 → 评估 → 请求 → 去重 → 展示 → 生命周期」六段式，strings 中出现完整状态日志：

```
1. 收到广告请求: trigger=
1. 翻页触发: position=
1. 开始组装广告请求: rit=
1. 开始评估广告插入: source=
1. 跳过广告插入: 当前已有插入流程进行中
3. 跳过广告插入: 待插广告不存在或已失效
4. 跳过广告插入: targetPosition 非法
3. 跳过广告请求: coordinator 已销毁
跳过广告请求: Rerank 条件晚变化且 fallback 实验开关关闭
```

要点：

- **插入位置由 `targetPosition` 指定**，非法位置会直接跳过——说明广告是按剧集/段落位置精确插入，而非随机弹窗。
- **Rerank 重排机制**：`SeriesAdRerank`、`SeriesAdRuntimeDecision`、`SeriesAdInsertDeduplicator` 决定同一广告位最终是否展示，存在去重（基于 `req_id`）。
- **服务端策略可覆盖端上行为**：日志 `服务端策略，非强制广告`、`enablePreciseTrigger`、`enableHorizontalSeriesRerank` 表明是否强制观看、是否精准触发均由服务端下发。

### 3.3 免广告与强制观看开关

| 配置 | 位置 | 作用 |
| --- | --- | --- |
| `isAdFreeVip` / `is_adFree_vip` / `adFreeShow` | config | 免广会员标识 |
| `disableInsertAd` | config | 关闭插入广告 |
| `命中阅读器免广告`、`所有场景免广告` | 日志 | 端上判定后不请求广告 |
| `ShortSeriesLandscapeInsertAdConfig` | ssconfig | 横屏插入广告配置 |
| `GetForceTime()` | `SeriesLandscapeAdOneStopView` | 横屏强制观看时长 |
| `ExperimentUtil.Q9G6()` | 章前广告 | 章前强制观看秒数 |

---

## 四、竖屏广告：提示与倒计时的原生实现（关键证据）

### 4.1 类结构与字节码

反汇编 `classes24.dex` 定位到：

```
Class descriptor : 'LGQ9G969/Q9G6;'
Superclass       : 'LqQG6G9/Gq66Qq;'   ← OneStop 广告 View 抽象基类
Instance field   : qq : Landroid/widget/TextView;
```

三个关键方法：

| 方法 | 字节码要点 | 作用 |
| --- | --- | --- |
| `<init>(Context)` | `new TextView` → `setGravity(居中)` → `setTextColor(白)` → `GradientDrawable` 圆角灰底 → `setPadding` → `addView` → `setVisibility(8=GONE)` | 创建提示条，初始隐藏 |
| `Gq9Gg6Qg(J)V` | `StringBuilder.append(J)` + `append((char)115)` → `TextView.setText` | 把秒数拼成 `Ns`（如 `7s`）显示，**这是倒计时态** |
| `Q9G6()V` | `const-string "上滑继续观看短剧"` → `TextView.setText` | **倒计时结束，切换为可上滑提示** |

### 4.2 对跳过策略的直接推论

1. 竖屏提示是**同级节点中的原生 TextView**，无障碍服务可稳定读取 `text="上滑继续观看短剧"`。
2. 倒计时与提示**复用同一个 TextView**：倒计时态文本形如 `Ns`（如 `4s后可继续上滑观看短剧` 或纯 `4s`），提示态为固定文案。因此：
   - 触发必须要求文本包含「上滑」；
   - 必须排除倒计时文案（含 `s后可`、`剩余`、`\d+s` 等形态）。
3. 提示条初始 `GONE`，只在广告阶段可见——这解释了真机日志中提示节点 y 坐标大幅变化（界面动画/滚动）但文本内容稳定的现象。
4. 结论：**竖屏路径无需兜底，严格按「广告角标命中 + 可读上滑提示」触发即可**，与 1.0.7/1.0.8 现行逻辑一致，不要改动。

---

## 五、横屏/全屏广告：Lynx 自绘与阶段信号（关键证据）

### 5.1 视图层

```
Lcom/dragon/read/ad/onestop/serieslandscape/ui/SeriesLandscapeAdOneStopView;
Lcom/dragon/read/ad/onestop/serieslandscape/native/NativeSeriesLandscapeAdOneStopView;
Lcom/dragon/read/ad/onestop/serieslandscape/model/LandscapeOneStopAdModel;   ← getForceTime()
```

反汇编提取的字符串集合（原样摘录）：

```
[横版短剧中插]
强制观看，开始倒计时
onCountDownFinish 可滑动
服务端策略，非强制广告
skipLandingPage.onInVisible, skipLandingPageSeconds=%s, remainingMs=%s, isCounting=%s
skipLandingPageIsFinished / skipLandingPageIsFinished 没有结束
enablePreciseTrigger / [精准触发]onHolderSelected() timeGap:
enableHorizontalSeriesRerank
notFirstShowText 横版不展示剧集面板
refreshContainerView 使用预加载缓存，添加LynxView到阅读器视图
关键回调  需要统计LynxView 加载状况
```

### 5.2 为什么无障碍读不到横屏提示

- dex 全量字符串中**不存在**「上滑继续观看剧集」（只存在竖屏的「上滑继续观看短剧」和「上滑继续看短剧」）。
- View 字符串显示 `refreshContainerView ... 添加LynxView到阅读器视图`——横屏提示由 **LynxView 动态渲染**，走 Canvas/自绘路径，不生成 Android 原生 `TextView` 节点。
- 因此横屏广告节点树只剩 `desc="广告"` 角标与广告正文——与第 2、4 轮真机快照中 49 次横屏快照 `countdown=NONE`、`cue=NONE` 完全吻合。

### 5.3 横竖屏决策枚举（反汇编实锤）

```
enum SeriesAdRuntimeDecision {
    ALLOW_PORTRAIT,               // 竖屏放行
    ALLOW_LANDSCAPE_NON_OUTER,    // 横屏非外层放行
    SUPPRESS_LANDSCAPE_OUTER      // 横屏外层抑制
}
```

决策方法 `Ggg6q.g6.Q9G6(IZ)` 字节码逻辑：

```
if (boolean 参数 != 0)  →  ALLOW_PORTRAIT
else if (LGQ696g/GQG66Q.Q9G6(int) == true)  →  SUPPRESS_LANDSCAPE_OUTER
else  →  ALLOW_LANDSCAPE_NON_OUTER
```

含义：**App 内部按「竖屏 / 横屏外层 / 横屏非外层」三类场景做不同广告决策**。外部工具无法读取这个枚举，但可以推定：全屏观看处于横屏分支，广告策略与竖屏不同，必须单独设计触发逻辑。

### 5.4 强制观看时长来源

`BrandChapterFrontAdPresenter.QgQQq6(...)` 字节码：

```
invoke-static ExperimentUtil.Q9G6() → int（强制观看秒数）
AdLog.i("强制观看，开始倒计时, forceWatchTime: %s", 秒数)
CountDownTimer(秒数*1000).start()
```

横屏侧对应 `LandscapeOneStopAdModel.getForceTime()`。日志还出现 `startCountDown() called：不需要倒计时` 与 `服务端策略，非强制广告`——即广告分「强制观看」与「非强制」两类，前者必须等 `forceWatchTime` 到期。

---

## 六、广告逻辑与现有跳过方案的映射

| APK 内部事实 | 可观测外部信号 | 1.0.8 对应实现 | 状态 |
| --- | --- | --- | --- |
| 竖屏 TextView 显示「Ns」倒计时 | `text` 含倒计时文案 | 倒计时正则排除 | 已正确实现 |
| 竖屏 TextView 切换为「上滑继续观看短剧」 | 可读 `text` | `DETECT_SUCCESS` + 上滑 | 已正确实现 |
| 横屏 Lynx 渲染提示，节点树无文字 | 仅 `desc="广告"` 角标 | `LANDSCAPE_FALLBACK` | 已正确实现 |
| 横屏强制观看倒计时（`forceWatchTime`） | 读秒期间角标持续存在、读秒结束角标撤下 | 阶段感知 `WAIT_READY` → `AD_PHASE_CHANGE` → `AD_READY_SWIPE` | 方向正确，待真机验证 |
| `skipLandingPageIsFinished` 内部判定 | 暂无稳定外部信号 | 未使用 | 可作为后续补充信号方向 |
| `SeriesAdRuntimeDecision` 横屏外层抑制 | 横屏外层场景广告可能更少/更短 | 无 | 注意：并非所有横屏都出中插广告 |

### 6.1 为什么 1.0.6–1.0.7 会出问题（APK 视角复核）

- 1.0.6 的「提示节点消失重置去重」失效：APK 中提示 TextView 会随 Lynx/阅读器布局滚动改变位置（真机 19 个 y 值），但文本本身稳定——**用位置或节点存在性做去重都不可靠，只能按「窗口 + 阶段」计数**。
- 1.0.7 的配额锁死：APK 广告会话由 `OneStopAdModel` 生命周期管理，角标可能在同一次会话内反复闪现；把每次「从无到有」都当新广告必然误判——**必须以「角标从有到无 ≥5s」作为阶段切换**。
- 1.0.8 的读秒期打完配额：APK 强制观看由 `CountDownTimer` 驱动，读秒期间手势无效；1.0.8 的「第 1 次试探后保留次数」与这一机制匹配。

---

## 七、精准、不误触的跳过方案（面向 1.0.9+）

### 7.1 总体原则

1. **只依赖可观测信号**：APK 内部状态（`forceWatchTime`、`skipLandingPageIsFinished`）无法从外部读取，不假设能拿到。
2. **竖屏与横屏彻底分路**：竖屏走精确文本匹配，横屏走角标阶段感知，互不共享配额。
3. **广告证据优先，正片零手势**：任何手势派发前必须通过「白名单包名 + 广告角标命中 + 非正片判定」三重校验。
4. **阶段配额而非时间配额**：次数按「广告阶段」重置，不按固定间隔打完。

### 7.2 竖屏（正常观看）

| 条件 | 判定 |
| --- | --- |
| 包名 | `com.kylin.read`（保留 `com.phoenix.read` 兼容） |
| 广告命中 | `desc="广告"` 角标 或 广告关键词 |
| 触发文本 | 含「上滑」且命中默认提示词表；**排除** `\d+s后可`、`剩余\s*\d+`、`\d+:\d\d` 播放进度 |
| 正片排除 | 出现 `第X集`/`选集`/`倍速`/`mm:ss` 播放进度且无广告证据 → `CONTENT`，不出手 |
| 手势 | 第 1 次 `x50% y92%→20% 450ms`；第 2 次 `y70%→15% 600ms`；成功后结束会话 |

与 APK 的对应关系：提示 TextView 内容稳定、倒计时同 View 不同文本，因此文本规则足够，无需方向兜底。

### 7.3 横屏/全屏

| 阶段 | APK 内部状态 | 外部信号 | 工具动作 |
| --- | --- | --- | --- |
| 广告出现、无读秒 | `服务端策略，非强制广告` | `desc="广告"` 角标出现 | 第 1 次立即试探上滑 |
| 广告出现、有读秒 | `强制观看，开始倒计时` + `getForceTime()` | 角标持续存在 | 第 1 次试探后进入 `WAIT_READY`，保留剩余次数 |
| 读秒结束、可滑动 | `onCountDownFinish 可滑动` / `skipLandingPageIsFinished` | 角标从有到无且距上次手势 ≥5s | `AD_PHASE_CHANGE` 解锁 → `AD_READY_SWIPE` 补滑 |
| 15s 保底 | 服务端未下发或信号缺失 | 无任何变化 | 15s 后放行剩余次数 |
| 下一条广告 | 新 `OneStopAdModel` | 角标从无到有且间隔 ≥15s | 重置会话 |

防护参数：单阶段最多 2 次、单条广告会话最多 4 次、`SWIPE_GIVE_UP` 每 3s 最多 1 条。这套机制与 1.0.8 完全一致，逆向结果支持维持现状，只需真机验证。

### 7.4 建议新增的改进点（优先级排序）

1. **角标尺寸辅助判向**：竖屏 `desc="广告"` 约 `130x91`，横屏约 `92x46`（来自截图实测）。在节点树中读取 bounds，可在系统方向上报异常时二次确认方向，避免横竖屏策略串用。
2. **`GONE`→`VISIBLE` 的提示条状态**：竖屏提示 TextView 初始 `GONE`、广告阶段可见。若节点树中出现 `text="上滑继续观看短剧"` 且 `visible=true`，可提升判定置信度到 HIGH，降低对「广告角标」单一信号的依赖。
3. **避免用提示节点坐标去重**：APK 与真机均证明提示位置随布局滚动变化，坐标不可作为状态依据。
4. **横屏补充信号采集**：在真机日志中同时记录角标 bounds、广告正文首行文本、节点总数变化，为下一轮判断「读秒结束时是否一定角标撤下」提供数据；若发现其他稳定变化（如某个 Lynx 容器 id 出现），可补充为第二信号源。
5. **不要尝试 hook / 注入 APK 内部 API**：`getForceTime()`、`skipLandingPageIsFinished()` 属于应用私有实现，依赖它们会导致版本升级即失效，且超出无障碍工具的合规边界。

---

## 八、验证清单（真机测试一周后执行）

1. 竖屏：出现「上滑继续观看短剧」时是否稳定 `DETECT_SUCCESS`；倒计时文案是否 0 误触。
2. 横屏无读秒：广告角标出现后第 1 次上滑是否关闭广告。
3. 横屏有读秒：角标撤下时是否出现 `AD_PHASE_CHANGE` + `AD_READY_SWIPE` + `GESTURE_DISPATCHED`。
4. 横屏读秒期间：是否还有密集手势（应仅在试探与补滑时出现）。
5. `sessionTotal` 是否 ≤ 4；`SWIPE_GIVE_UP` 是否维持个位数。
6. 全屏观看正片：是否出现任何手势（应为 0）；`NOT_AD` / `CONTENT` 判定是否稳定。
7. 漫剧（`mannor_comics`）场景：中插广告是否走与短剧相同的竖屏/横屏链路，若不同需单独采集一轮日志。

---

## 九、合规与风险提示

- 本次分析为**本地静态逆向**，未对应用进行修补、注入、重签名，未访问服务端接口，未收集任何用户数据。
- 自动跳过广告**可能违反红果免费短剧用户协议**，存在账号受限风险；工具仅供个人学习与技术研究，风险自负。
- 逆向所得类名、混淆符号随版本变化可能失效；本文结论以字符串与行为模式为主，不依赖具体混淆类名。
- 分析产生的中间文件位于 `/tmp/redfruit_ad_analysis/`，含 APK 字符串索引与反汇编文本；其中可能包含应用内文案，分享前请自行检查。

---

## 附录：核心证据索引

| 证据 | 位置 |
| --- | --- |
| 竖屏提示 TextView | `classes24.dex` → `LGQ9G969/Q9G6.Q9G6()`，`const-string "上滑继续观看短剧"` |
| 竖屏倒计时文本 | `classes24.dex` → `LGQ9G969/Q9G6.Gq9Gg6Qg(J)`，`StringBuilder.append(J) + 's'` |
| 横屏 View | `classes26.dex` → `SeriesLandscapeAdOneStopView` / `NativeSeriesLandscapeAdOneStopView` |
| 横屏阶段日志 | `dump26.txt` → `onCountDownFinish 可滑动`、`强制观看，开始倒计时`、`skipLandingPageIsFinished` |
| 横屏决策枚举 | `classes26.dex` → `SeriesAdRuntimeDecision`（ALLOW_PORTRAIT / ALLOW_LANDSCAPE_NON_OUTER / SUPPRESS_LANDSCAPE_OUTER） |
| 广告插入状态日志 | `classes24.dex` → `1. 翻页触发: position=` 等系列字符串 |
| 漫剧广告 Presenter | `classes26.dex` → `CartoonOneStopAdPresenter`，`[漫画中插广告]` / `mannor_comics` |

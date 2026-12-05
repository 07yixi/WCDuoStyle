# WCDuoStyle 1.3.0 修复：聊天页顶部导航栏进页面时没有液态玻璃

针对的反馈（2026-12-05，Yi 的两张截图，同一联系人 iioy 的聊天页）：
- 图一（10:47，刚点进去）：顶部返回 `<`、搜索、 `...` 都是裸黑图标，没有任何液态玻璃胶囊；中间的备注名 `iioy` 也是裸文字。
- 图二（10:46，当前页向上滑了一下）：顶部返回变成玻璃圆、搜索 + `...` 变成一个玻璃胶囊；但中间的备注名 `iioy` 依然没有玻璃。
- 只出现在个别联系人聊天记录里；底部输入框的玻璃两张图里一直都在。

## v2 修正（2026-12-05 11:47，v1 装上后“跟没改之前一样”）

v1 发出去的 dylib 里补丁确实在（原版里 `BaseMsgContentViewController`、`scrollEdgeAppearance`、`MMBarItemCustomView` 这几个字符串是 0 个，v1 的是 2 个、2 个、2 个），但装上后顶部还是裸的。问题出在挂玻璃的那一步本身：

- **真正卡住 v1 的是 `WCDAttachFauxGlass` 开头的 `WCDContainsVisualEffectView` 检查**：iOS 26 的导航按钮 / 标题视图里**本来就含有一个原生玻璃容器**（`UIVisualEffectView`，effect 非空、alpha 1、没隐藏），只是在顶边时它渲染出来是透明的。原版代码一看到“已经有视觉效果视图”就直接返回 nil，什么都不挂。v1 的聊天页刷新、标题挂玻璃最后都走到同一个函数，全被这一步拦住了。
- 同一个毛病也让 v1 的去重检查（`WCDHasNativeNavPlatterInAncestors`）在顶边就误判“原生胶囊已激活”，把刚挂的兜底玻璃又拆掉。

v2 的改法：

1. 新增 `WCDAttachFauxGlassForced()`：跳过“已有视觉效果视图就返回 nil”那一步，聊天页的按钮和标题都走这个强制挂法。
2. 去重不再靠看视图：新增 `WCDChatTableView()` / `WCDChatIsAtTopEdge()`，直接读消息列表的 `contentOffset.y`（`getMsgTableView` 拿不到就找第一个 `UITableView`）。在顶边（≤ 8）就强制挂兜底玻璃；滑开以后（> 8）就拆掉，让微信自己的胶囊接管。`contentOffset` 是唯一能区分“透明容器”和“可见胶囊”的可靠信号。
3. 聊天页钩子新增 `scrollViewDidScroll:`（只在聊天页控制器确实实现了它时才装），滑动时也刷新一次，保证滑开后兜底玻璃及时拆掉；短记录聊天滑不动，兜底玻璃就一直留着，正好。
4. `WCDHasNativeNavPlatterInAncestors()` 收紧：只看按钮自己、它的子视图和兄弟视图，不再扫整条祖先链到导航栏，避免被导航栏整条的背景效果视图误触发。
5. 新增 `WCDViewBelongsToChatVC()`：全局扫视那条线（`WCDEnhanceBarItemView`）在聊天页上不再拆玻璃，聊天页的玻璃生死只由第 2 点的滚动位置决定。

注意：如果 `BaseMsgContentViewController` 在最新版微信里改名了，v2 也挂不上（和 v1 一样）。v2 装上后如果顶部还是裸的，基本就坐实是类名问题，下一步就得从最新版微信里确认真实类名。

## 根因（对照 1.3.0 源码 `Tweak.m`，已证实的部分；结论是两边分析合并后的最终版）

1. **顶部按钮：iOS 26 的 scrollEdgeAppearance 顶边透明态（主因，Gemini 的分析）**。iOS 26 的导航栏在消息列表处于顶边（未滚动）时用 `scrollEdgeAppearance`，这时是透明态，微信自己的玻璃胶囊不会出现。记录短的聊天一进来列表就在顶边，栏一直透明；向上滑一下才切到 `standardAppearance`，胶囊出现。这正好解释了为什么只在个别联系人出现：那个聊天只有 3 条消息（10 月 10 日、12 日），一屏都不到，列表永远在顶边；记录长的聊天一进来消息就顶到导航栏下面，条件已经满足，玻璃立刻就有了。图二里搜索 + `...` 合并在一个联合胶囊里，也是 iOS 26 原生 `UINavigationBar` 的行为。
2. **顶部按钮：进页面那一刻的判定会失败并主动拆掉玻璃（次因，我的第一版分析）**。`WCDEnhanceBarItemView` 开头要求 `WCDIsInsideNavigationButtonBar()` 为真，即祖先链里同时有 `_UIButtonBarStackView` 和 `UINavigationBar`。push 转场时按钮可能还没进 stack view，这个检查返回 NO，旧代码会把已挂的玻璃直接 `removeFromSuperview`。源码里也没有任何聊天页 `viewDidAppear`、导航栏级别的钩子或“进页面强制刷一次”的逻辑，全量扫视图只在启动 / 回到前台时跑。
3. **备注名从来不在处理范围内**：`WCDIsInsideNavigationButtonBar` 遇到 `TitleView` 直接返回 NO，`WCDHookGlassEffectFactory` 遇到 `TitleView`/`BadgeView` 内容直接原样返回，没有任何钩子给标题挂玻璃。所以备注名在图一、图二里都是裸的，不是时序问题，是根本没做。备注名是自定义 `navigationItem.titleView`（MMTitleView / TitleView），不是 `UIBarButtonItem`，iOS 26 也不会自动给它加玻璃胶囊。
4. 上面第 1、4 点里“短记录所以在顶边”的部分没有在真机上验证过，是从两张截图的布局推出来的；第 1–3 点是对着 1.3.0 源码确认的。

## 本补丁改了什么（`Tweak.m`，见 `FIX-262-chat-topbar.patch`）

最终版是两边方案的合并，各取所长：

1. **聊天页钩子（Gemini 的方案，核心）**：Hook `BaseMsgContentViewController` 的 `viewWillAppear:` / `viewDidAppear:` / `viewDidLayoutSubviews`，只在聊天页内生效，首页、设置页等其他页面不受影响。每次触发都跑 `WCDRefreshChatNavGlass`：
   - 把 `scrollEdgeAppearance` 同步成 `standardAppearance`，让短记录聊天进页面就不再是顶边透明态，原生胶囊立刻激活；
   - 扫一遍导航栏里的 `MMBarItemCustomView` / `NewMainFrameRightTopMenuBtn`，原生胶囊还没出现的地方挂兜底玻璃；
   - 只给聊天页的 `titleView` 挂自适应宽度的玻璃胶囊（见第 5 点）。
2. **兜底玻璃与原生胶囊去重（Gemini 的方案）**：新增 `WCDHasNativeNavPlatterInAncestors()`，检查祖先链里有没有原生 Platter / GlassEffect。一旦原生胶囊已激活，就把我们自己挂的兜底玻璃拆掉，避免滑动后出现双层玻璃。这个检查也合进了 `WCDEnhanceBarItemView()` 本身，所以全局扫视那条线也不会重复挂。
3. **放宽判定、不再误拆（我的第一版方案）**：新增 `WCDIsInsideNavigationBar()`（只要在任意 `UINavigationBar` 内就可挂玻璃，不硬要求 `_UIButtonBarStackView` 已就位）；`WCDEnhanceBarItemView()` 只有当按钮完全不在任何导航栏里时才拆玻璃，push 转场中检查暂时失败时不再拆。
4. **导航栏级扫视（我的第一版方案，保留作安全网）**：`UINavigationBar.layoutSubviews` 钩子装在跨版本段、iOS 26+ early return 之前，每次导航栏布局都重刷按钮玻璃。标题玻璃不在这条线做，只走聊天页钩子，避免给其他页面的标题乱加玻璃。
5. **备注名胶囊（Gemini 的尺寸 + 我的挂法）**：`WCDMountChatTitleGlass()` 按标题内全部子视图的并集定尺寸（高 = max(36, min(44, 内容高 + 12))，宽 = min(标题宽, max(64, 内容宽 + 28))），居中挂在标题容器背后，不会变成满宽的一整条玻璃；找不到子视图时用 `sizeThatFits` 兜底。`WCDFauxGlassView` 在 iOS 26+ 会自动用原生 `UIGlassEffect`，所以标题胶囊在原生线上也是原生效果。
6. `MMBarItemCustomView.didMoveToSuperview` 里保留一次 0.25 秒后的主线程重试：push 动画结束、层级稳定后再刷一次玻璃。

## 环境（Yi 2026-12-05 确认）

- iOS 最新测试版，微信最新版本，走**原生**液态玻璃（`UIGlassEffect`）。
- 本补丁的导航栏钩子和聊天页钩子都装在跨版本段、iOS 26+ early return 之前，所以原生线也生效，不用另写一条原生专用的路。
- 注意：仓库 README 写的开发基线是微信 8.0.81，最新版微信的内部类名如果有改（尤其是 `BaseMsgContentViewController`、`MMBarItemCustomView`），钩子可能挂不上个别类，测的时候以真机为准。

- 没碰底部输入框、搜索页、底栏、侧滑转场逻辑；兜底玻璃只在原生胶囊缺席时存在，出现后即拆，不会双层叠加。
- 标题玻璃的尺寸是按内容推的：如果某聊天页标题是双行（名字 + 状态）或自定义标题视图结构不同，胶囊可能偏大或偏小，需要在真机上看一眼再微调。
- 这个修复没有在真机上验证过：这台 Linux 机器没有 macOS / Xcode / Theos，编不出 iOS 的 dylib，也没有微信可跑。目前正在用 GitHub Actions 在云端 Mac 上构建（见仓库 `.github/workflows/build.yml`）。

## 怎么编、怎么测

在 macOS 上（仓库自带脚本）：

```sh
cd WCDuoStyle-fix
WCD_OBFUSCATE=0 ./scripts/build-local.sh rootless # 或 roothide / rootful，按你的越狱环境
```

装好后重启微信，按这个顺序测：

1. 打开之前出问题的那个联系人（iioy，记录短、有自定义背景）：刚点进去，顶部返回、搜索/`...`、中间备注名三处都应该立刻有玻璃胶囊，不用先滑动。
2. 再向上滑、再滑回来，玻璃不应消失、不应变双层。
3. 退出重进一次，换几个正常联系人、群聊、搜索页看一眼，确认没有多出奇怪的玻璃、标题没有被盖住。
4. 如果标题胶囊看着太大/太小，把 `WCDMountChatTitleGlass` 里 `+28` / `+12` / `36–44` 这几个数告诉我，我再调。
5. 如果进页面顶部还是裸的，把截图发我，接下来最可疑的就是最新版微信的类名变了（`BaseMsgContentViewController` 没挂上钩子）。
6. v2 之后如果出现“滑开后玻璃变两层”的情况，说明 `scrollViewDidScroll:` 没挂上（聊天页控制器没实现它），告诉我，我再换一种拆玻璃的方式。

## 文件

- `Tweak.m`：打好补丁的完整源码（基于 1.3.0，`970c2f3e9173ba92a9f1f4593b5714b4ca1761b7`）
- `FIX-262-chat-topbar.patch`：对原仓库 `Tweak.m` 的 diff
- `.github/workflows/build.yml`：GitHub Actions 构建配置（Theos + 云端 Mac）
- 其他文件（`README.md`、`Makefile`、`control`、`RuntimeHook.h`、`TopInsetMath.h`、`scripts/`）：原样照抄 1.3.0，未改动

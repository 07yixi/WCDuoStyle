# WCDuoStyle 1.3.0 修复：聊天页顶部导航栏进页面时没有液态玻璃

针对的反馈（2026-12-05，Yi 的两张截图，同一联系人 iioy 的聊天页）：
- 图一（10:47，刚点进去）：顶部返回 `<`、搜索、 `...` 都是裸黑图标，没有任何液态玻璃胶囊；中间的备注名 `iioy` 也是裸文字。
- 图二（10:46，当前页向上滑了一下）：顶部返回变成玻璃圆、搜索 + `...` 变成一个玻璃胶囊；但中间的备注名 `iioy` 依然没有玻璃。
- 只出现在个别联系人聊天记录里；底部输入框的玻璃两张图里一直都在。

## 根因（对照 1.3.0 源码 `Tweak.m`，已证实的部分）

1. **顶部按钮的玻璃只在两个时机挂**：`MMBarItemCustomView` 的 `layoutSubviews` / `didMoveToSuperview`（以及 `NewMainFrameRightTopMenuBtn` 同类钩子）触发 `WCDEnhanceBarItemView`。源码里没有任何 `scrollViewDidScroll`、聊天页 `viewDidAppear`、导航栏级别的钩子，也没有任何“进页面时强制刷一次”的逻辑。`WCDInstallAllHooks` 里的全量扫视图只在启动 / 回到前台时跑，不在 push 聊天页时跑。
2. **进页面那一刻的判定会失败并主动拆掉玻璃**：`WCDEnhanceBarItemView` 开头要求 `WCDIsInsideNavigationButtonBar()` 为真，即祖先链里同时有 `_UIButtonBarStackView` 和 `UINavigationBar`。push 转场时按钮可能还没进 stack view，这个检查返回 NO，旧代码会把已挂的玻璃直接 `removeFromSuperview`。等用户一滑动，微信重新布局导航栏，检查通过了，玻璃才出现——和截图完全一致。
3. **备注名从来不在处理范围内**：`WCDIsInsideNavigationButtonBar` 遇到 `TitleView` 直接返回 NO，`WCDHookGlassEffectFactory` 遇到 `TitleView`/`BadgeView` 内容直接原样返回，没有任何钩子给标题挂玻璃。所以备注名在图一、图二里都是裸的，不是时序问题，是根本没做。
4. 为什么只在个别联系人出现：这个联系人聊天记录很短（只有 3 条消息，10 月 10 日、12 日），又有全屏自定义背景图。刚点进去时消息列表顶部离导航栏很远，没有内容顶到导航栏下面，微信自身的滚动边缘外观也不会触发；记录长的聊天一进来消息就顶到导航栏下，条件已经满足，玻璃立刻就有了。这点没有在真机上验证，是从两张截图的布局推出来的。

## 本补丁改了什么（`Tweak.m`，见 `FIX-262-chat-topbar.patch`）

1. 新增 `WCDIsInsideNavigationBar()`：只要在任意 `UINavigationBar` 内（8 层祖先内，仍保留 `TitleView`/`TitleControl` 排除）就认为可以挂玻璃，不再硬要求 `_UIButtonBarStackView` 已经就位。
2. `WCDEnhanceBarItemView()`：只有当按钮完全不在任何导航栏里时才拆玻璃；push 转场中检查暂时失败时不再拆，只等下一次布局再精修。
3. `MMBarItemCustomView.didMoveToSuperview` 里加一次 0.25 秒后的主线程重试：push 动画结束、层级稳定后再刷一次玻璃。
4. 新增 `UINavigationBar.layoutSubviews` 钩子（装在跨版本段，iOS 26+ 的 early return 之前，所以两条系统线都生效），每次导航栏布局都扫一遍它的后代，重新给 `MMBarItemCustomView` / `NewMainFrameRightTopMenuBtn` 挂玻璃。导航栏布局在 push、外观变化、内容滑到栏下时都会触发。
5. 新增备注名/标题玻璃：`WCDEnhanceNavTitleView()` + 导航栏扫视里对 `TitleView` 和 `UINavigationItem.titleView` 的处理。玻璃按标题里文字 label 的并集来定尺寸（宽 = 文字宽 + 24， 高 = min(36, 文字高 + 10)），居中挂在标题容器背后，不会变成满宽的一整条玻璃。

## 环境（Yi 2026-12-05 确认）

- iOS 最新测试版，微信最新版本，走**原生**液态玻璃（`UIGlassEffect`）。
- 本补丁的导航栏钩子装在跨版本段、iOS 26+ early return 之前，所以原生线也生效；`WCDFauxGlassView` 在 iOS 26+ 会自动用原生 `UIGlassEffect`，标题和按钮的玻璃都是原生效果，不用另写一条原生专用的路。
- 注意：仓库 README 写的开发基线是微信 8.0.81，最新版微信的内部类名如果有改，钩子可能挂不上个别类，测的时候以真机为准。

- 没碰底部输入框、搜索页、底栏、侧滑转场逻辑；没碰 `WCDAttachFauxGlass` 里“宿主已有可视 UIVisualEffectView 就不重复挂”的保护，所以不会出现双层玻璃叠加。
- 标题玻璃的尺寸是按 label 推的：如果某聊天页标题是双行（名字 + 状态）或自定义标题视图结构不同，胶囊可能偏大或偏小，需要在真机上看一眼再微调。
- 这个修复没有在真机上验证过：这台 Linux 机器没有 macOS / Xcode / Theos，编不出 iOS 的 dylib，也没有微信可跑。

## 怎么编、怎么测

在 macOS 上（仓库自带脚本）：

```sh
cd WCDuoStyle-fix
WCD_OBFUSCATE=0./scripts/build-local.sh rootless # 或 roothide / rootful，按你的越狱环境
```

装好后重启微信，按这个顺序测：

1. 打开之前出问题的那个联系人（iioy，记录短、有自定义背景）：刚点进去，顶部返回、搜索/`...`、中间备注名三处都应该立刻有玻璃胶囊，不用先滑动。
2. 再向上滑、再滑回来，玻璃不应消失、不应变双层。
3. 退出重进一次，换几个正常联系人、群聊、搜索页看一眼，确认没有多出奇怪的玻璃、标题没有被盖住。
4. 如果标题胶囊看着太大/太小，把 `WCDEnhanceNavTitleView` 里 `+24` / `+10` / `36` 这几个数告诉我，我再调。

## 文件

- `Tweak.m`：打好补丁的完整源码（基于 1.3.0，`970c2f3e9173ba92a9f1f4593b5714b4ca1761b7`）
- `FIX-262-chat-topbar.patch`：对原仓库 `Tweak.m` 的 diff
- 其他文件（`README.md`、`Makefile`、`control`、`RuntimeHook.h`、`TopInsetMath.h`、`scripts/`）：原样照抄 1.3.0，未改动

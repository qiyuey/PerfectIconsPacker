# 架构

## 产品与数据流

应用的底部 Liquid Glass 悬浮栏包含“图标、设置”两个页面，无独立资源页。`ui → domain → data`：Compose/Miuix 页面与 ViewModel 调用上游快照合并和部署资源写入；数据层负责 JGit 与 root。

两个 Tab 共用 HorizontalPager 与 LiquidPagerNavigation，分别使用 MiuixIcons.Regular.GridView、Settings。IconResources 将当前快照、检查更新、清理缓存放在 HomeScreen 的“应用图标”下方；ResourcesViewModel 管理资源操作，操作完成后刷新图标状态，应用图标与缓存修改互斥。SettingsScreen 展示共享 RootViewModel 的权限状态、检测错误、重新检测及图标日志入口；Scaffold 统一检测并向图标页传入 rootGranted。

`IconRepository` 固定直连 `pzcn/Perfect-Icons-Completion-Project`。meta.git 浅拉取 commit/tree（blob:none），独立非浅 blobs.git 按 SHA 拉 blob；按选定图标主题筛选，只取静态0/1层、主题单张PNG、主题及common动态图标。保留重试、进度、快照锁和来源记录；临时物化完成后替换快照。

`ThemeAssembler` 只合并快照中的基础与主题图标，使用应用内置HyperOS4蒙版。不读取旧custom目录。`DeploymentResources` 生成独立default/icons、default/dynamicicons与miui_mod_icons/*.png。内层ZIP由ThemeZipWriter校验路径、保留图片字节。自定义存储、导入器、禁用/覆盖/附加逻辑、SAF Provider、Module/MTZ导出及其专用测试均已移除；不删除设备上的历史文件。

组装时跳过应用内置动态图标所覆盖的包名与桌面入口对应的上游静态、单张 PNG 和动态资源，向 `default/dynamicicons` 写入应用内置的动态图标。Telegram 使用 Android 13.2.2 默认自适应图标，纸飞机保持原朝向，沿直线滑入，蓝色圆盘泛起向外扩散的涟漪。企业微信沿用上游静态分层的外观，返回桌面时四色标记绕中心旋转一圈。富途牛牛使用去掉全球角标的原版图层，返回桌面时牛头从左下滑回原位，独立牛角跟随归位，最后眨眼一次。小红书使用红底白色 RED 字标，返回桌面时整组字标从左到右逐段点亮，右上角短暂弹出收藏书签。抖音沿用上游音符和底色，返回桌面时青红叠影向两侧错开再收拢。美团沿用上游黄色背景和字标，返回桌面时「美」「团」错峰压缩、回弹归位。拼多多的白色拼图心形的十二块外侧拼片从左右错峰合拢，中间的「拼」固定。X 使用 Android 原版黑底和白色 X 字标。返回桌面时，两道蓝紫色高光从相对笔尖出发，各自沿字标外轮廓扫过半圈，在笔画外侧形成加粗的光边。两道高光走过整圈后，完整描边停留约 100 ms，再用约 100 ms 淡回纯黑。原版字标和镂空全程保持固定。IT之家对话框内的输入提示点依次跳起，随后恢复 IT 字样。京东的 JOY 小狗身体固定，头部歪向一侧并归位，最后眨眼。滴滴出行把原有橙色标志用作掉头车道。虚线分段亮起，小车沿 U 形弯道驶入，在上方横梁驶出后恢复静止帧。小米扫一扫的蓝色扫描线下移，取景框四角短暂点亮。微信读书使用 APK 原版蓝白图标作为静止底图，书页从右往左翻过，气泡随书页轻轻上浮后归位。米家标志沿原有斜缝拆成上下两部分，折角和弧线相向扣合。小米相册的彩色花瓣转动展开，最后恢复原有轮廓。QQ 音乐沿用上游静止图层，音符按固定角度关键帧转动归位。高德地图直接使用上游动态图标。桌面批量适配新增电话、短信、设置、相机、Edge、计算器、GetApps、绿联云、Authenticator、酷安、九号出行、哔哩哔哩、Binance 和 GitHub，分别使用原标志的部件、轮廓或应用功能设计动效。电话仅覆盖拨号入口。应用商店沿用系统橙底素材，拉手两端固定，中段像布带一样下垂后回弹。日历保留实时日期和星期，返回桌面时六片白色百叶自上而下错峰翻开，露出实时日期和星期。升级后点击「应用图标」可用已有缓存重新生成部署资源，「重新应用」会复用上一次保存的资源。

绿联 NAS 延后第一块硬盘的跳动，让它在窗口收回、图标露出时先单独跳起。雪球以原版图标的冰蓝和浅金为参考重建渐变底板。返回桌面时，金光从右下方的金色笔尖出发，顺时针沿标志外沿走满一圈。底板的暖晕随金光移动，回到右下方后一同渐隐，在 692 ms 内恢复静止图。

FlClash RS（com.follow.clash.rs）使用该 APK 的粉紫渐变前景、柔光阴影与底板。返回桌面时两条色带按视觉面积配重，沿相反方向同步合拢；上条绕自身视觉中心摆转 28°，圆点固定作为锚点，在 620 ms 回到原图。共用进度曲线使位移相互抵消，离线逐帧前景重心漂移小于 1 个画布像素；静止前景尺寸和中心保持不变。静止前景与动画三层终态由同一素材合成，同时覆盖新包名与实际 com.follow.clash.MainActivity 入口。

NinebotDash 覆盖原版 `com.zyfzsi.ninebotdash` 和 `com.zyfzsi.ninebotdash.ui.MainActivity`。返回桌面时，深蓝表盘上的刻度从左向右依次扫亮至橙色区，底部投屏信号随后亮起，620 ms 内恢复静止图。

Gemini 的四角星展开后伴随三颗小星点归位。支付宝按横、竖、横撇、捺依次写出原版「支」字，最后一笔沿标志下方的飘带收笔。Google 的彩色 G 转入并轻弹归位，仅覆盖 `SearchActivity`，保留同包语音搜索等入口各自的图标。Play 商店的四色块从不同方向依次扣合为原三角标志，随后一道高光掠过三角形内部。

Google Maps 覆盖 `com.google.android.apps.maps` 和 `com.google.android.maps.MapsActivity`，使用原版白底和彩色定位针。返回桌面时定位针落位并轻弹，针尖下方的蓝色定位波纹向外扩散。落地后，原图渐变围绕针头中心顺时针旋转一圈，定位针轮廓保持固定，颜色旋转约 440 ms，680 ms 内恢复原始配色。

## Liquid Glass 导航

仅使用Miuix官方液态玻璃示例派生实现：LayerBackdrop、Lens/Vibrancy、CombinedBackdrop、按压/拖动透镜和高光。明暗模式固定跟随系统，旧theme_mode与材质偏好不再读取。

默认64dp面板、4dp内边距、56dp单项；Tab宽度按图标/标签度量并限制窄屏总宽，底部inset只处理一次。手势在Initial阶段持续观察；目标同步写入并以KernelSU同款UNDISPATCHED弹簧更新，继承当前速度，不逐事件snap或预先cancel；松手只吸附目标。Pager由LiquidPagerNavigation统一管理selectedPage和导航Job，程序切页时忽略途经页，手动横滑时同步选择；替换请求先转移Job所有权再取消旧任务。使用HorizontalPager与springAnimateToPage，预组合邻页，保留状态；显式列表overscroll关闭默认效果。版权见THIRD_PARTY_NOTICES.md，工作区设计skill仅维护这一种效果。

## 本机应用与Root

图标日志入口位于设置页，复用 Scaffold 持有的 HomeViewModel 与日志弹窗；无日志时禁用按钮，图标操作自动弹出实时日志。

设置页的 Root 就绪、检测中、未授权及错误状态复用图标资源状态的 StatusCard，统一标题、语义色、说明、页脚、卡片内边距与圆角；重新检测保留在下方独立操作卡。

首页只提供应用、重新应用、恢复系统图标。RootDeployer通过libsu运行自有assets/root/live-deploy.sh；Kotlin负责组装校验，shell仅承担权限、复制、挂载与系统命令。不运行参考项目脚本。

Application使用FLAG_MOUNT_MASTER；脚本确认UID0与PID1挂载namespace相同。资源复制到/data/adb/perfecticons-live/releases/<UUID>/theme、归属root并设置system_file标签；临时组装目录随后清理。已挂载的资源不自动删除。

tmpfs合并ROM原资源与上游资源后bind两个系统目录；保存boot和三个mount ID。其他工具挂载（包括子挂载）阻止应用；仅撤销记录中ID匹配且没有子挂载的自身挂载。普通卸载失败后再次核验ID与子挂载，再以lazy卸载分离旧资源；系统进程已打开的文件待引用释放后由内核回收，新访问使用恢复后的系统资源或新挂载。不强停其他应用、不force卸载、不删除仍可能被引用的release。恢复、替换和异常回滚共用该逻辑；失败保留未能撤销的状态。

离线挂载回归运行`python tools/test_live_deploy.py`（Windows使用`py -3`），以fake命令执行实际脚本中的卸载函数，覆盖正常卸载、占用回退、未知/叠加/子挂载拒绝、回退失败与挂载ID变化，不需要root或连接手机。

仅清com.miui.home缓存并重启桌面进程；不清布局、数据库、设置或全局缓存，不重启手机。重启后由用户重新取得临时root，再重新应用保存资源；不承诺自动开机挂载。

## 构建

JDK27编译工具链，Java/Kotlin目标均为JVM27（class major71）、Gradle9.9.1、AGP9.6.0-alpha03、Kotlin2.5.0-RC、SDK37.2 / target37、Build Tools37.0.0。Compose1.13.0-rc01、Miuix0.9.4；minSdk33。依赖解析沿用上游的 Gradle Plugin Portal、Google Maven 和 Maven Central，不再维护本地镜像及 CI 分支特例。

验证`assembleDebug`、`testDebugUnitTest`、`lintDebug`、`lintRelease`；发布收缩验证使用`assembleRelease`。lint警告视为错误，`tools/verify_build.py`核对实际class版本及两种构建的零问题报告，同时拒绝lint跳过新class的内部错误。lint的ASM读取器单独升级至9.11.1，不改变应用依赖。拖动轨迹回归使用fake时钟；视觉和性能验收单独记录。

本机性能验收可用`-PpersonalRelease=true :app:assembleRelease`：R8优化、不可调试，使用既有debug安装签名以覆盖本机旧包；不使用该参数时保留原发布签名流程。

三应用Tab样式统一：MiuixIcons.Regular库引用、24dp、footnote2、1dp图文间距；NavigationLayout与LiquidGlassNavigationBar共用相同实现（仅包名不同）。大字体动态增高，列表根据实际底栏占用+12dp避让；无独立顶部8dp留白。工作区 [design-hyperos-ui 的 Tab 视觉标准](../../.agents/skills/design-hyperos-ui/references/tab-standards.md)为统一标准入口。

页面布局使用共享PageDesign：12dp手机边距、800dp内容上限、12dp分组间距、16dp自由内容内边距；标题采用Miuix可折叠TopAppBar和主题实色，移除每页额外的模糊采样，仅底栏保留Liquid Glass。状态卡使用主题字体与普通Card，移除巨型溢出图标及自定义色块。标准见工作区 [design-hyperos-ui 的页面规范](../../.agents/skills/design-hyperos-ui/references/pages.md)。

## 已移除功能的残留清理

主题固定为 IconTheme.styles（HyperOS4），同步与组装使用同一常量；不再读取历史 icon_styles 偏好，移除主题选择器、偏好包装与未使用的上游主题列表 API。历史快照若不是 HyperOS4，提示重新同步。RootDetector只验证成功的UID0回复，并保留用户主动重检时的libsu结论/非root shell缓存刷新；不再探测Root品牌、版本或元模块。删除旧安装结果模型、无调用的设置刷新/错误消除入口及SAF混淆保留规则。

快照接口直接返回RepoSnapshot；同步固定使用默认仓库，保留4次重试、取消传播、快照锁和来源校验，不再构建多端点列表。同步进度仅保留当前显示的阶段和计数。ZIP保留真实文件/目录写入与路径校验，删除已无调用的字节写入和图标导入标识转换辅助。内存日志直接保存文本，删除从未使用的旧分级模型。

minSdk33使用原有自适应启动图标，删除不可命中的旧密度PNG并合并版本资源目录；启动图标图形保持不变。删除无使用的BuildConfig生成与网络状态权限。

## 功能范围

已移除证书与隐私功能的页面、ViewModel、部署逻辑、Root 脚本、包可见性声明、专用测试及文档。升级保留应用数据，不执行历史证书挂载或隐私设置的撤销，也不清理设备上的既有运行状态。

## TLS 与 lint

JGit 内置 `NoCheckX509TrustManager` 供 `http.sslVerify=false` 使用。[JGit 源码包](https://repo.maven.apache.org/maven2/org/eclipse/jgit/org.eclipse.jgit/7.8.1.202611041320-r/org.eclipse.jgit-7.8.1.202611041320-r-sources.jar) 的 `JDKHttpConnectionFactory.JdkConnectionSession` 显示其仅在关闭校验时替换信任管理器。所有同步与检查更新的 HTTP 传输统一安装 `VerifiedHttpsConnectionFactory`：仅接受 HTTPS（包括后续连接），session 明确拒绝 `sslVerify=false`，正常连接沿用平台的证书及主机名校验。回归测试不发网络请求，覆盖关闭校验、明文 HTTP 和正常 HTTPS 默认配置。

`app/lint.xml` 仅排除 JGit JAR 内上述可选分支的两条 `TrustAllX509TrustManager` 告警，应用源码和其他依赖仍由同一检查器扫描；不使用 lint baseline 或全局禁用。备份策略沿用禁止备份，并通过 dataExtractionRules 明确排除云端与设备迁移数据；单色启动图标复用原图形路径。

清理删除没有调用者的导航占用高度辅助函数、contentGap 常量及 Miuix preference 直接依赖；README 下载入口改为个人 fork。保留实际使用的资源同步、快照元数据、日志、root 探测、部署互斥、ZIP 路径防护与液态导航交互，不删除设备上的图标资源或运行状态。

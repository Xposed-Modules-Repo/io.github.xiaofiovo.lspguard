# LSP Guard

全局防闪退的 LSPosed / Xposed 模块。包名：`io.github.xiaofiovo.lspguard`。

## 功能

- 启动阶段兜底：Application.attach、onCreate 与 ContentProvider 初始化异常
- 主线程嵌套 Looper 兜底，运行期 Throwable 不退出
- 所有线程未捕获异常只记录，不杀进程
- 拦截 System.exit、Runtime.halt、Process.killProcess、sendSignal、Looper.quit
- 拦截根 Activity 的 finish、finishAffinity、finishAndRemoveTask、moveTaskToBack
- SQLite 拦截记录、完整堆栈、复制
- 作用域页显示实际加载过模块的应用，支持单应用开关
- 拦截通知
- 更新检测
- Material 3 风格 UI，支持深色模式与全面屏安全区

## 安装

1. 下载 Release 中的 `LSPGuard.apk`。
2. 在 LSPosed 中启用 **LSP Guard**。
3. 勾选需要防护的应用。
4. 重启目标应用。

修改设置后需要重启目标应用；模块不会热更新已加载的进程。

## 限制

- LSP Guard 是容错工具，不是崩溃修复工具。吞异常可能掩盖真正的问题。
- `Error` 默认也会被吞；可在设置中关闭“拦截所有 Throwable”。
- 应用被拦截后可能进入半初始化、黑屏、白屏或 ANR 状态，请按应用关闭防护。
- Native 崩溃恢复为实验性功能，默认关闭；`siglongjmp` 在 ART 主线程上可能死锁。
- 部分 LSPosed / Vector / Kitsune 组合可能在加载模块时崩溃；出问题请先在 LSPosed 取消勾选。

## 链接

- 官网：https://lspguard.xiaofiovo.com
- 源码：https://github.com/XiaoFiOvO/LSPGuard
- 问题反馈：https://github.com/XiaoFiOvO/LSPGuard/issues
- 完整更新记录：https://github.com/XiaoFiOvO/LSPGuard/releases

本仓库仅用于模块分发，不包含源码。

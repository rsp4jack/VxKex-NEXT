# ConPTY（pty）支持实现计划

> 项目：VxKex-NEXT  
> 目标平台：Windows 7 SP1 / 8 / 8.1（x86 & x64）  
> 后端：winpty 0.4.3（预编译，MIT）  
> 状态：设计已确认，待实现

---

## 1. 目标与已确认决策

### 1.1 目标

在 Win7/8/8.1 上提供 Windows 10 的 ConPTY API 子集，使依赖伪控制台的新程序可以在 VxKex 下运行：

- `CreatePseudoConsole`
- `ResizePseudoConsole`
- `ClosePseudoConsole`
- `PROC_THREAD_ATTRIBUTE_PSEUDOCONSOLE`（配合 `STARTUPINFOEX` + `CreateProcessW/A`）
- `GetProcAddress(..., "CreatePseudoConsole")` 动态探测

内部使用 winpty 的“隐藏控制台 + 屏幕抓取 + ANSI/UTF-8 流”实现，不修改系统文件。

### 1.2 已确认决策

| 编号 | 决策 | 结论 |
|---|---|---|
| 1 | 目标是 ConPTY API，不是直接暴露 winpty API | 确认 |
| 2 | winpty 使用预编译二进制 | 确认，使用官方 `winpty-0.4.3-msvc2015.zip` |
| 3 | 接受 winpty 抓屏方案的固有限制 | 确认 |
| 4 | 允许对 `winpty-agent.exe` 做版本伪装特判 | 确认 |

### 1.3 首版范围

**包含：**

- 单 pty 实例的创建、spawn、resize、关闭
- 输入/输出双向 pump
- `CreateProcessW/A` 拦截
- `UpdateProcThreadAttribute` / `DeleteProcThreadAttributeList` 拦截
- `GetProcAddress` 回退
- x86/x64、Win7/8/8.1
- 安装包与卸载

**不包含（后续阶段）：**

- `PSEUDOCONSOLE_WIN32_INPUT_MODE` 的完整 INPUT_RECORD → VT 转换
- `PSEUDOCONSOLE_PASSTHROUGH_MODE`
- 一个 `HPCON` 多次 spawn
- `CREATE_SUSPENDED`、`DEBUG_PROCESS`、`bInheritHandles=TRUE` 的完整语义
- `PROC_THREAD_ATTRIBUTE_JOB_LIST` / `HANDLE_LIST` 的完整支持（可作为 Phase 4）
- 自研/源码构建 winpty-agent

---

## 2. 可行性结论（已核查）

### 2.1 winpty 0.4.3 预编译二进制

官方 `winpty-0.4.3-msvc2015.zip` 已核查：

- MIT 许可，支持 Windows XP～10
- `winpty.dll` / `winpty-agent.exe` 只依赖：
  - `KERNEL32.dll`
  - `ADVAPI32.dll`
  - `USER32.dll`
  - `SHELL32.dll`（agent）
- **不依赖** MSVC/UCRT/MinGW 运行时 DLL
- x86/x64 都有
- PE Subsystem 6.0，可在 Win7 加载
- `winpty-agent.exe` 必须与 `winpty.dll` 同目录（winpty 通过 `GetModuleFileName(winpty.dll)` 定位）
- 输出为 UTF-8 + ANSI escape sequences（`Terminal.cc`）
- 输入按 UTF-8 + VT 序列解析，转成 `WriteConsoleInputW`
- 提供：
  - `winpty_config_new/free/set_initial_size/set_mouse_mode`
  - `winpty_open`
  - `winpty_conin_name` / `winpty_conout_name`
  - `winpty_spawn_config_new/free`
  - `winpty_spawn`
  - `winpty_set_size`
  - `winpty_free`
  - `winpty_error_*`

### 2.2 固定版本与哈希

下载来源：`https://github.com/rprichard/winpty/releases/download/0.4.3/winpty-0.4.3-msvc2015.zip`

| 文件 | SHA256 |
|---|---|
| `winpty-0.4.3-msvc2015.zip` | `35A48ECE2FF4ACDCBC8299D4920DE53EB86B1FB41E64D2FE5AE7898931BCEE89` |
| `ia32/bin/winpty.dll` | `16DF8E023CE3FC64D7244B1D202001AEB952F597E2355A24BCB6F781B140DE10` |
| `ia32/bin/winpty-agent.exe` | `EE44E845E0A673BEC76F977A86FE03792A086FCC2E07A4F91B97813A9A7F7703` |
| `x64/bin/winpty.dll` | `936F611C2129600D35AB7AAD45546A837F4F3A9CA7F673E5D66B48C313B9CD75` |
| `x64/bin/winpty-agent.exe` | `9ADD1A61155EC47CF6F347FAF776B746EEBBDE1DC9360D81B8A909DA34650642` |

实现时在仓库内记录来源、版本、哈希，避免未来来源不明。

### 2.3 现有代码中可利用的点

- `KexDll/redirects.h` 已把 `kernel32`、`kernelbase`、`api-ms-win-core-console` 重定向到 `kxbase`。
- `KxBase/conansi.c` 已实现 VT 输出模拟，并在 `Ext_SetConsoleMode` 中通过 `ENABLE_VIRTUAL_TERMINAL_PROCESSING` 启用。
- 子进程默认会被 VxKex 传播注入（`KexDll/propagte.c`），因此：
  - 子进程的 VT 输出可以被 KxBase 解释成真实控制台操作；
  - `winpty-agent.exe` 会被注入 KexDll，`CreateProcessInternalW` 的 subsystem 版本检查会被 patch，现代 subsystem 子进程可启动。
- `KexDll/dllrewrt.c` 的 `KexIsRewriteExemptedDll` 可用来豁免 `winpty.dll`。
- `01-Development Utilities/7zSfx/makesfx.bat` + `KexSetup/perform.c` 的 `Kex32\*` / `Kex64\*` 复制逻辑可以直接带走 winpty 文件。

### 2.4 必须处理的关键问题

1. `Ext_UpdateProcThreadAttribute` 目前对不支持的属性“假装成功”；必须显式拦截 pty 属性。
2. `Stub_GetProcAddress` 不会回退到 KxBase 导出；ConPTY 客户端普遍动态探测。
3. `winpty.dll` 若被改写导入，`GetVersionEx` 会被版本伪装，影响 winpty 的 Win8/Win10 控制台判断；必须豁免。
4. `winpty-agent.exe` 会被传播注入；既要保留 subsystem patch，又要避免版本伪装；必须特判。

---

## 3. 总体架构

```
App（VxKex 注入）
│
├─ CreatePseudoConsole(size, hInput, hOutput, flags, &hPC)
│    └─ KxBase / conpty.c
│         ├─ 懒加载 KexDir\Kex32|Kex64\winpty.dll
│         ├─ winpty_open() -> 启动 winpty-agent.exe（隐藏 Win7 控制台）
│         ├─ 打开 winpty conin/conout 命名管道
│         ├─ 输入线程: ReadFile(hInput)  -> WriteFile(conin)
│         └─ 输出线程: ReadFile(conout)  -> WriteFile(hOutput)
│
├─ UpdateProcThreadAttribute(PROC_THREAD_ATTRIBUTE_PSEUDOCONSOLE, hPC)
│    └─ KxBase / process.c
│         └─ 存入 attribute side table（不调用真实 API）
│
├─ CreateProcessW(..., STARTUPINFOEX + 上述属性表)
│    └─ KxBase / Ext_CreateProcessW
│         └─ winpty_spawn() -> agent 在隐藏控制台里 CreateProcessW(子进程)
│
├─ ResizePseudoConsole(hPC, size)
│    └─ winpty_set_size()
│
└─ ClosePseudoConsole(hPC)
     └─ 停 pump -> winpty_free() -> 隐藏控制台关闭，子进程被终止
```

进程关系：

```
App (VxKex)
 └─ winpty-agent.exe (隐藏控制台；被传播注入 KexDll)
     └─ 子进程（在隐藏控制台里；被传播注入 KexDll）
```

---

## 4. 详细设计

### 4.1 公共头：`00-Common Headers/KxBase.h`

新增（带保护，避免新 SDK 冲突）：

```c
#ifndef PSEUDOCONSOLE_INHERIT_CURSOR
typedef HANDLE HPCON;

#define PSEUDOCONSOLE_INHERIT_CURSOR      0x00000001
#define PSEUDOCONSOLE_RESIZE_QUIRK        0x00000002
#define PSEUDOCONSOLE_WIN32_INPUT_MODE    0x00000004
#define PSEUDOCONSOLE_PASSTHROUGH_MODE    0x00000008

#define PROC_THREAD_ATTRIBUTE_PSEUDOCONSOLE \
    ProcThreadAttributeValue(22, FALSE, TRUE, FALSE)  // 0x00020016
#endif
```

`ProcThreadAttributeValue` 在 Win7 SDK 的 `winbase.h` 中已存在；如担心兼容性可直接定义为 `0x00020016`。

API 原型（按真实 ConPTY 约定）：

```c
HRESULT WINAPI Ext_CreatePseudoConsole(
    COORD Size,
    HANDLE hInput,
    HANDLE hOutput,
    DWORD Flags,
    HPCON *phPC);

HRESULT WINAPI Ext_ResizePseudoConsole(
    HPCON hPC,
    COORD Size);

VOID WINAPI Ext_ClosePseudoConsole(
    HPCON hPC);
```

注意：真实导出使用 `WINAPI`（x86 上是 stdcall），`.def` 导出别名会自动处理名字修饰。

### 4.2 新文件：`01-Extended DLLs/KxBase/conpty.c`

建议同时增加私有头 `conpty.h`（或直接放 `kxbasep.h`），声明内部函数。

#### 4.2.1 数据结构

```c
#define KEX_PTY_MAGIC 'PtyX'

typedef struct _KEX_PTY {
    ULONG               Magic;
    winpty_t           *Winpty;

    HANDLE              Conin;        // 打开 winpty conin（写）
    HANDLE              Conout;       // 打开 winpty conout（读）

    HANDLE              AppInput;     // hInput 的 duplicate（读）
    HANDLE              AppOutput;    // hOutput 的 duplicate（写）

    HANDLE              StopEvent;
    HANDLE              InputThread;
    HANDLE              OutputThread;

    CRITICAL_SECTION    Lock;
    volatile LONG       Closing;
    COORD               Size;
} KEX_PTY;
```

HDC 句柄直接使用 `KEX_PTY *` 强转成 `HPCON`。不要依赖内存地址长期有效；关闭后从全局 live 列表移除。

#### 4.2.2 winpty 动态加载

不能静态链接，否则 `winpty.dll` 缺失会导致 KxBase 整个加载失败。

```c
typedef struct _WINPTY_API_TABLE {
    HMODULE Module;

    winpty_config_t *(*config_new)(UINT64, winpty_error_ptr_t *);
    void (*config_free)(winpty_config_t *);
    void (*config_set_initial_size)(winpty_config_t *, int, int);
    void (*config_set_mouse_mode)(winpty_config_t *, int);
    winpty_t *(*open)(const winpty_config_t *, winpty_error_ptr_t *);
    LPCWSTR (*conin_name)(winpty_t *);
    LPCWSTR (*conout_name)(winpty_t *);
    winpty_spawn_config_t *(*spawn_config_new)(UINT64, LPCWSTR, LPCWSTR, LPCWSTR, LPCWSTR, winpty_error_ptr_t *);
    void (*spawn_config_free)(winpty_spawn_config_t *);
    BOOL (*spawn)(winpty_t *, const winpty_spawn_config_t *, HANDLE *, HANDLE *, DWORD *, winpty_error_ptr_t *);
    BOOL (*set_size)(winpty_t *, int, int, winpty_error_ptr_t *);
    void (*free)(winpty_t *);
    winpty_result_t (*error_code)(winpty_error_ptr_t);
    LPCWSTR (*error_msg)(winpty_error_ptr_t);
    void (*error_free)(winpty_error_ptr_t);
} WINPTY_API_TABLE;
```

初始化：

- 拼路径：`KexData->Kex3264DirPath + L"\\winpty.dll"`；
- `LoadLibraryW`（全路径）；
- `GetProcAddress` 逐个解析；
- 任一失败则 `FreeLibrary` 并返回失败；
- 用 `CRITICAL_SECTION` 或 `SRWLOCK` 保护首次初始化；
- 在 `DllMain` 中不要加载（避免 loader lock），第一次调用时懒加载。

找不到时：

- `Ext_CreatePseudoConsole` 返回 `HRESULT_FROM_WIN32(ERROR_MOD_NOT_FOUND)` / `ERROR_DLL_NOT_FOUND`；
- 记录一次警告日志，避免每次调用刷屏。

#### 4.2.3 `Ext_CreatePseudoConsole`

伪代码：

```c
HRESULT WINAPI Ext_CreatePseudoConsole(
    COORD Size, HANDLE hInput, HANDLE hOutput, DWORD Flags, HPCON *phPC)
{
    if (!phPC) return E_INVALIDARG;
    *phPC = NULL;

    if (Size.X <= 0 || Size.Y <= 0) return E_INVALIDARG;
    if (!hInput || !hOutput) return E_INVALIDARG;

    if (!KexConPtyLoadWinpty()) {
        return HRESULT_FROM_WIN32(ERROR_MOD_NOT_FOUND);
    }

    KEX_PTY *Pty = KexConPtyAlloc();
    if (!Pty) return E_OUTOFMEMORY;

    winpty_error_ptr_t Err = NULL;

    winpty_config_t *Cfg = WinPty.config_new(WINPTY_FLAG_COLOR_ESCAPES, &Err);
    if (!Cfg) goto Fail;

    WinPty.config_set_initial_size(Cfg, Size.X, Size.Y);
    WinPty.config_set_mouse_mode(Cfg, WINPTY_MOUSE_MODE_AUTO);
    WinPty.config_set_agent_timeout(Cfg, 10000); // 可选

    Pty->Winpty = WinPty.open(Cfg, &Err);
    WinPty.config_free(Cfg);
    if (!Pty->Winpty) goto Fail;

    Pty->Conin  = KexConPtyOpenPipe(WinPty.conin_name(Pty->Winpty),  GENERIC_WRITE);
    Pty->Conout = KexConPtyOpenPipe(WinPty.conout_name(Pty->Winpty), GENERIC_READ);
    if (!Pty->Conin || !Pty->Conout) goto Fail;

    if (!DuplicateHandle(GetCurrentProcess(), hInput,
                         GetCurrentProcess(), &Pty->AppInput,
                         0, FALSE, DUPLICATE_SAME_ACCESS)) goto Fail;

    if (!DuplicateHandle(GetCurrentProcess(), hOutput,
                         GetCurrentProcess(), &Pty->AppOutput,
                         0, FALSE, DUPLICATE_SAME_ACCESS)) goto Fail;

    Pty->StopEvent = CreateEventW(NULL, TRUE, FALSE, NULL);
    if (!Pty->StopEvent) goto Fail;

    Pty->Size = Size;

    if (!KexConPtyStartPumps(Pty)) goto Fail;

    if (!KexConPtyAddLive(Pty)) goto Fail;

    *phPC = (HPCON) Pty;
    return S_OK;

Fail:
    KexConPtyDestroy(Pty);
    return HRESULT_FROM_WIN32(GetLastError() ? GetLastError() : ERROR_GEN_FAILURE);
}
```

细节：

- `Flags`：
  - `PSEUDOCONSOLE_INHERIT_CURSOR`：首版忽略，记录一次 debug 日志；
  - `PSEUDOCONSOLE_WIN32_INPUT_MODE` / `PSEUDOCONSOLE_PASSTHROUGH_MODE`：首版忽略或返回 `E_NOTIMPL`（建议忽略并记录日志，避免客户端直接失败）；
  - 未知 flag：忽略。
- `CreateFileW` 打开 conin/conout：
  - conin：`GENERIC_WRITE`，`OPEN_EXISTING`；
  - conout：`GENERIC_READ`，`OPEN_EXISTING`；
  - 不共享（0），同步 I/O 即可。
- 如果 `DuplicateHandle` 或线程创建失败，保证 `winpty_free` 与所有已创建 handle 都被清理。

#### 4.2.4 输入/输出 pump

两个线程，入口 `KexConPtyInputThread` / `KexConPtyOutputThread`。

输入线程：

```c
for (;;) {
    if (WaitForSingleObject(Pty->StopEvent, 0) == WAIT_OBJECT_0) break;

    if (!ReadFile(Pty->AppInput, Buffer, sizeof(Buffer), &Read, NULL)) {
        if (GetLastError() == ERROR_BROKEN_PIPE) {
            // 应用关闭输入写端 -> 通知 agent 输入结束
            CloseHandle(Pty->Conin);
            Pty->Conin = NULL;
        }
        break;
    }

    if (Read == 0) {
        CloseHandle(Pty->Conin);
        Pty->Conin = NULL;
        break;
    }

    if (!WriteFile(Pty->Conin, Buffer, Read, &Written, NULL)) {
        break;
    }
}
```

输出线程：

```c
for (;;) {
    if (WaitForSingleObject(Pty->StopEvent, 0) == WAIT_OBJECT_0) break;

    if (!ReadFile(Pty->Conout, Buffer, sizeof(Buffer), &Read, NULL)) {
        break; // EOF / broken pipe
    }

    if (Read == 0) break;

    if (!WriteFile(Pty->AppOutput, Buffer, Read, &Written, NULL)) {
        break; // 应用已关闭输出读端
    }
}
```

取消策略（二选一，推荐 A）：

- **A. `CancelSynchronousIo`**
  - 保存两个线程的 `HANDLE`（`CreateThread` 返回）；
  - `ClosePseudoConsole` 中 `SetEvent(StopEvent)`，然后对两个线程调用 `CancelSynchronousIo`；
  - `WaitForSingleObject(thread, timeout)`，再 `CloseHandle`。
- B. overlapped I/O
  - 把 `AppInput`/`AppOutput`/`Conin`/`Conout` 以 `FILE_FLAG_OVERLAPPED` 打开（对于已有 handle 不能改变，需要重新 `CreateFile`/`ReOpenFile`）；
  - 使用 `OVERLAPPED` + `WaitForMultipleObjects(StopEvent, I/O event)`；
  - 代码量更大，首版不推荐。

注意：

- 输入线程关闭 `Conin` 后要把指针置 NULL，避免 close 线程重复关闭。
- 输出线程退出时只关闭 `AppOutput` **副本**，不关闭应用原始 `hOutput`。
- 应用关闭自己的 `hOutput` 写端后，输出线程 `WriteFile` 会失败并退出；符合预期。
- 不要在 pump 线程里调用 `winpty_free`；统一由 `ClosePseudoConsole` 负责。

#### 4.2.5 `Ext_ResizePseudoConsole`

```c
HRESULT WINAPI Ext_ResizePseudoConsole(HPCON hPC, COORD Size)
{
    KEX_PTY *Pty = KexConPtyValidate(hPC);
    if (!Pty) return E_INVALIDARG;
    if (Size.X <= 0 || Size.Y <= 0) return E_INVALIDARG;

    EnterCriticalSection(&Pty->Lock);
    BOOL ok = WinPty.set_size(Pty->Winpty, Size.X, Size.Y, NULL);
    if (ok) Pty->Size = Size;
    LeaveCriticalSection(&Pty->Lock);

    return ok ? S_OK : HRESULT_FROM_WIN32(ERROR_GEN_FAILURE);
}
```

- winpty 文档说明 `winpty_t` 是线程安全的；仍建议用锁保护 `Closing` 与 `Winpty` 生命周期。
- 连续 resize 可以不做合并；winpty agent 会按顺序处理。

#### 4.2.6 `Ext_ClosePseudoConsole`

```c
VOID WINAPI Ext_ClosePseudoConsole(HPCON hPC)
{
    KEX_PTY *Pty = KexConPtyValidate(hPC);
    if (!Pty) return;

    KexConPtyRemoveLive(Pty);  // 先从 live 列表移除，阻止并发 API 使用

    EnterCriticalSection(&Pty->Lock);
    InterlockedExchange(&Pty->Closing, TRUE);
    LeaveCriticalSection(&Pty->Lock);

    SetEvent(Pty->StopEvent);

    if (Pty->InputThread) {
        CancelSynchronousIo(Pty->InputThread);
        WaitForSingleObject(Pty->InputThread, 5000);
    }

    if (Pty->OutputThread) {
        CancelSynchronousIo(Pty->OutputThread);
        WaitForSingleObject(Pty->OutputThread, 5000);
    }

    if (Pty->Conin)  { CloseHandle(Pty->Conin);  Pty->Conin = NULL; }
    if (Pty->Conout) { CloseHandle(Pty->Conout); Pty->Conout = NULL; }
    if (Pty->AppInput)  { CloseHandle(Pty->AppInput);  Pty->AppInput = NULL; }
    if (Pty->AppOutput) { CloseHandle(Pty->AppOutput); Pty->AppOutput = NULL; }

    if (Pty->Winpty) {
        WinPty.free(Pty->Winpty); // 隐藏控制台关闭，子进程被终止
        Pty->Winpty = NULL;
    }

    if (Pty->StopEvent) CloseHandle(Pty->StopEvent);
    if (Pty->InputThread) CloseHandle(Pty->InputThread);
    if (Pty->OutputThread) CloseHandle(Pty->OutputThread);

    DeleteCriticalSection(&Pty->Lock);
    SafeFree(Pty);
}
```

注意：

- `winpty_free` 必须在所有 pump 线程退出后调用（winpty 文档：其他线程使用 `winpty_t` 时调用是未定义行为）。
- 如果 `WaitForSingleObject` 超时，仍然继续关闭，但记录警告；不要无限等待导致应用挂起。
- 关闭后 `HPCON` 地址可能被复用；`KexConPtyValidate` 必须先查 live 列表，再检查 magic。

#### 4.2.7 live 列表 / handle 校验

全局：

```c
static CRITICAL_SECTION g_PtyListLock;
static KEX_PTY *g_PtyList; // 简单链表或动态数组
```

- `KexConPtyAddLive` / `KexConPtyRemoveLive`；
- `KexConPtyValidate(HPCON)`：
  1. 在锁内遍历 live 列表，指针相等；
  2. 检查 `Magic == KEX_PTY_MAGIC`；
  3. 检查 `Closing == FALSE`；
  4. 返回指针（锁外使用需要额外生命周期保证；首版可以持有锁执行 API，注意不要跨阻塞调用持锁太久）。

> 目标：应用传入任意垃圾 `HPCON` 时不能崩溃。

#### 4.2.8 `BasePtySpawnProcess`（供 `Ext_CreateProcessW/A` 调用）

```c
BOOL BasePtySpawnProcess(
    KEX_PTY *Pty,
    LPCWSTR ApplicationName,
    LPWSTR CommandLine,
    LPCWSTR CurrentDirectory,
    LPVOID Environment,
    DWORD CreationFlags,
    LPPROCESS_INFORMATION ProcessInformation,
    DWORD *Win32Error)
```

流程：

1. 拼接/转换环境块：
   - 如果 `CreationFlags & CREATE_UNICODE_ENVIRONMENT`：`Environment` 直接作为 `LPCWSTR` 块；
   - 否则：用 `MultiByteToWideChar(CP_ACP, ...)` 把 ANSI 环境块转换成宽字符块（注意双 NUL 结尾）；
   - `Environment == NULL` 时传 `NULL`（agent 继承自身环境，等价于 CreateProcess 语义）。
2. `winpty_spawn_config_new`：
   - `flags = WINPTY_SPAWN_FLAG_AUTO_SHUTDOWN | WINPTY_SPAWN_FLAG_EXIT_AFTER_SHUTDOWN`
   - `appname = ApplicationName`
   - `cmdline = CommandLine`
   - `cwd = CurrentDirectory`
   - `env = 宽字符环境块`
3. `winpty_spawn(Pty->Winpty, cfg, &hProcess, &hThread, &createError, &err)`；
4. 成功：填 `ProcessInformation->hProcess/hThread/dwProcessId/dwThreadId`；
   - PID/TID 可以通过 `GetProcessId` / `GetThreadId` 获取（Win7 有 `GetThreadId`，Vista+）。
5. 失败：`*Win32Error = createError ? createError : ERROR_GEN_FAILURE`；
6. `winpty_spawn_config_free`，释放临时环境块。

不支持但需要处理的创建标志：

| 标志 | 首版行为 |
|---|---|
| `CREATE_SUSPENDED` | 忽略并记录日志；或 spawn 后 `NtSuspendProcess`（有竞态，不建议首版） |
| `DEBUG_PROCESS` / `DEBUG_ONLY_THIS_PROCESS` | 忽略并记录 |
| `CREATE_NEW_CONSOLE` / `CREATE_NO_WINDOW` | 忽略（子进程使用 agent 的隐藏控制台） |
| `CREATE_NEW_PROCESS_GROUP` | 忽略 |
| `CREATE_BREAKAWAY_FROM_JOB` | 忽略（winpty agent 决定） |
| `EXTENDED_STARTUPINFO_PRESENT` | 必须；仅用于识别 `STARTUPINFOEX` |
| `CREATE_UNICODE_ENVIRONMENT` | 支持（环境块转换） |
| 其他 | 透传不了，记录日志 |

> 注意：`winpty_spawn` 一个 `winpty_t` 只能成功调用一次。失败后应用若重试，可能直接失败；文档里注明“失败后应 ClosePseudoConsole”。

#### 4.2.9 与 KxBase 现有 ANSI 支持的关系

- 子进程会被 VxKex 传播注入，因此子进程的 `SetConsoleMode(ENABLE_VIRTUAL_TERMINAL_PROCESSING)` / `WriteConsoleW` / `WriteFile` 会走 KxBase 的 `conansi.c`；
- 子进程的 VT 输出会被解释成真实控制台操作，winpty 抓屏时看到的是正确屏幕状态；
- 这样比裸 winpty 的保真度更高；
- 不需要在 conpty.c 里额外做 VT 转义解析。

---

### 4.3 `01-Extended DLLs/KxBase/process.c`

#### 4.3.1 `Ext_UpdateProcThreadAttribute`

在现有函数开头增加 pty 分支：

```c
if (Attribute == PROC_THREAD_ATTRIBUTE_PSEUDOCONSOLE) {
    HPCON Pc = (HPCON) Value; // 真实 ConPTY：Value 就是 hPC，Size = sizeof(HPCON)

    if (!KexConPtyAddAttribute(AttributeList, Pc)) {
        SetLastError(ERROR_NOT_ENOUGH_MEMORY);
        return FALSE;
    }

    return TRUE;
}
```

要点：

- 真实 API 的调用方式是 `UpdateProcThreadAttribute(list, 0, PROC_THREAD_ATTRIBUTE_PSEUDOCONSOLE, hPC, sizeof(HPCON), NULL, NULL)`；`Value` 是 handle 本身，不是 `&hPC`。
- **不要**先调用真实 `UpdateProcThreadAttribute`，否则 Win7 会返回 `ERROR_NOT_SUPPORTED`，还会污染 last error。
- `AttributeList` 可能是 `NULL` 或无效；校验后返回 `ERROR_INVALID_PARAMETER`。

#### 4.3.2 `Ext_DeleteProcThreadAttributeList`

新增：

```c
KXBASEAPI VOID WINAPI Ext_DeleteProcThreadAttributeList(
    IN PPROC_THREAD_ATTRIBUTE_LIST AttributeList)
{
    KexConPtyRemoveAttribute(AttributeList);
    DeleteProcThreadAttributeList(AttributeList);
}
```

即使应用不调用 Delete，CreateProcess 消费时也会移除条目。

#### 4.3.3 attribute side table

```c
typedef struct _KEX_PTY_ATTRIBUTE {
    PPROC_THREAD_ATTRIBUTE_LIST List;
    HPCON Pc;
    struct _KEX_PTY_ATTRIBUTE *Next;
} KEX_PTY_ATTRIBUTE;
```

- 全局链表 + 锁；
- `KexConPtyAddAttribute`：如果已有同 `List` 条目，覆盖；
- `KexConPtyLookupAttribute`：校验 `Pc` 仍在 live 列表；
  - 如果 `Pc` 已失效（应用提前 Close），返回“存在但无效”，让 CreateProcess 失败并 `SetLastError(ERROR_INVALID_HANDLE)`，而不是静默创建普通进程；
- `KexConPtyRemoveAttribute`：删除条目；
- 容量保护：异常情况下链表过长时清理失效条目。

#### 4.3.4 `Ext_CreateProcessW`

```c
KXBASEAPI BOOL WINAPI Ext_CreateProcessW(
    LPCWSTR lpApplicationName,
    LPWSTR lpCommandLine,
    LPSECURITY_ATTRIBUTES lpProcessAttributes,
    LPSECURITY_ATTRIBUTES lpThreadAttributes,
    BOOL bInheritHandles,
    DWORD dwCreationFlags,
    LPVOID lpEnvironment,
    LPCWSTR lpCurrentDirectory,
    LPSTARTUPINFOW lpStartupInfo,
    LPPROCESS_INFORMATION lpProcessInformation)
{
    KEX_PTY *Pty = NULL;

    if ((dwCreationFlags & EXTENDED_STARTUPINFO_PRESENT) &&
        lpStartupInfo != NULL &&
        lpStartupInfo->cb >= sizeof(STARTUPINFOEXW)) {

        PSTARTUPINFOEXW SiEx = (PSTARTUPINFOEXW) lpStartupInfo;
        Pty = KexConPtyLookupAttribute(SiEx->lpAttributeList);
    }

    if (!Pty) {
        return CreateProcessW(
            lpApplicationName, lpCommandLine,
            lpProcessAttributes, lpThreadAttributes,
            bInheritHandles, dwCreationFlags,
            lpEnvironment, lpCurrentDirectory,
            lpStartupInfo, lpProcessInformation);
    }

    KexConPtyRemoveAttribute(((PSTARTUPINFOEXW) lpStartupInfo)->lpAttributeList);

    DWORD Win32Error = ERROR_SUCCESS;
    BOOL Success = BasePtySpawnProcess(
        Pty,
        lpApplicationName,
        lpCommandLine,
        lpCurrentDirectory,
        lpEnvironment,
        dwCreationFlags,
        lpProcessInformation,
        &Win32Error);

    if (!Success) {
        SetLastError(Win32Error);
    }

    return Success;
}
```

要点：

- 只有 `EXTENDED_STARTUPINFO_PRESENT` + `cb` 足够 + side table 命中才走 pty；
- 否则完全透传，保证普通进程创建零回归；
- `lpProcessInformation` 为 NULL 时按真实 API 失败处理（`ERROR_INVALID_PARAMETER`）；
- `bInheritHandles == TRUE` 时记录日志（winpty 不支持完整语义）。

#### 4.3.5 `Ext_CreateProcessA`

- 参数转换为宽字符后调用 `Ext_CreateProcessW`；
- 如果 side table 未命中，也可以直接调用真实 `CreateProcessA`，避免无谓转换；
- 转换点：
  - `lpApplicationName`、`lpCommandLine`、`lpCurrentDirectory`：`MultiByteToWideChar(CP_ACP, ...)`；
  - `lpEnvironment`：如果 `CREATE_UNICODE_ENVIRONMENT` 未设置，`BasePtySpawnProcess` 内部会转换；A 版本可直接把 ANSI 环境块传给 W 版本（因为 W 版本会按 flag 判断）。
- 注意释放临时字符串。

#### 4.3.6 `CreateProcessInternalW`

- 首版不拦截。
- ConPTY 客户端通常使用 `CreateProcessW`；`CreateProcessInternalW` 的直接调用者极少。
- 文档注明：如果以后需要支持，按同样方式增加 `Ext_CreateProcessInternalW`。

---

### 4.4 `01-Extended DLLs/KxBase/stubs.c`

`Stub_GetProcAddress` 增加回退：

```c
KXBASEAPI FARPROC WINAPI Stub_GetProcAddress(
    HMODULE ModuleHandle,
    PCSTR ProcedureName)
{
    FARPROC Result = GetProcAddress(ModuleHandle, ProcedureName);

    if (!Result && ProcedureName && KexConPtyIsKernelModule(ModuleHandle)) {
        Result = KexConPtyLookupExport(ProcedureName);
    }

    return Result;
}
```

`KexConPtyLookupExport` 的实现方式：

- 取 KxBase 自身模块句柄：
  ```c
  static HMODULE KxBaseModule;
  GetModuleHandleExW(
      GET_MODULE_HANDLE_EX_FLAG_FROM_ADDRESS |
      GET_MODULE_HANDLE_EX_FLAG_UNCHANGED_REFCOUNT,
      (LPCWSTR) &Stub_GetProcAddress,
      &KxBaseModule);
  ```
- 调真实 `GetProcAddress(KxBaseModule, ProcedureName)`；
- 先只对以下名字回退：
  - `CreatePseudoConsole`
  - `ResizePseudoConsole`
  - `ClosePseudoConsole`

`KexConPtyIsKernelModule`：

- `ModuleHandle == KexData->BaseDllBase`（kernel32）或名称为 `kernelbase.dll` / `api-ms-win-core-console-*`；
- 也可以简单判断 `ModuleHandle != NULL`，但为了不改变其他探测行为，建议先限定模块名。

后续可以把回退扩展到所有 KxBase 扩展导出，但那是独立改动，不在本次范围。

---

### 4.5 `kxbase.def` / `forwards.c`

#### 4.5.1 `kxbase.def`

新增：

```def
;; conpty.c
CreatePseudoConsole                 = Ext_CreatePseudoConsole
ResizePseudoConsole                 = Ext_ResizePseudoConsole
ClosePseudoConsole                  = Ext_ClosePseudoConsole

;; process.c
CreateProcessA                      = Ext_CreateProcessA
CreateProcessW                      = Ext_CreateProcessW
DeleteProcThreadAttributeList       = Ext_DeleteProcThreadAttributeList
```

#### 4.5.2 `forwards.c`

删除/注释：

```c
//#pragma comment(linker, "/EXPORT:CreateProcessA=kernel32.CreateProcessA")
//#pragma comment(linker, "/EXPORT:CreateProcessW=kernel32.CreateProcessW")
//#pragma comment(linker, "/EXPORT:DeleteProcThreadAttributeList=kernel32.DeleteProcThreadAttributeList")
```

保留：

- `CreateProcessAsUserW`（advapi32 路径，首版不拦截）
- `CreateProcessInternalA/W`（首版不拦截）
- `InitializeProcThreadAttributeList`
- `GetProcAddress` 已经是 `Stub_*`
- `UpdateProcThreadAttribute` 已经是 `Ext_*`

#### 4.5.3 工程文件

`KxBase.vcxproj` / `.filters` 增加：

- `conpty.c`
- （可选）`conpty.h`

---

### 4.6 KexDll 修改

#### 4.6.1 豁免 `winpty.dll`

在 `KexDll/dllrewrt.c` 的 `KexIsRewriteExemptedDll` 中增加：

```c
RtlInitConstantUnicodeString(&TargetDllName, L"winpty.dll");
if (RtlEqualUnicodeString(BaseDllName, &TargetDllName, TRUE)) {
    return TRUE;
}
```

原因：

- winpty.dll 的 `GetVersionEx` 用于判断 Win8/Win10 控制台行为；
- 版本伪装会让它在 Win7 上走 Win10 分支，抓屏逻辑可能错误；
- 同时避免其 `CreateProcessW` 走 `Ext_CreateProcessW`（agent 创建不需要 pty 拦截，减少风险）。

#### 4.6.2 `winpty-agent.exe` 版本伪装特判

在 `KexDll/propagte.c` 的 `KexInitializePropagation` 中，继承参数处理之后、`KexpCleanupPropagationRemains` 之前：

```c
if (KexRtlUnicodeStringEndsWith(&KexData->ImageBaseName, L"winpty-agent.exe", TRUE)) {
    KexLogDebugEvent(L"Disabling version spoof for winpty-agent.exe");
    KexData->IfeoParameters.WinVerSpoof = WinVerSpoofNone;
    KexData->IfeoParameters.StrongVersionSpoof = 0;
    KexData->IfeoParameters.DisableAppSpecific = 1;
}
```

说明：

- agent 必须被传播注入，否则它的 `CreateProcessInternalW` subsystem 检查不会 patch，现代 subsystem 子进程无法启动；
- 但不能让 agent 继承版本伪装，否则 winpty 的 `GetVersionEx` 会误判；
- 清空 `IfeoParameters.WinVerSpoof` 后，KxBase 的 `Ext_GetVersionExW` 也不会再伪装；
- 建议同时在 `KexApplyVersionSpoof` 入口加一道防御性检查，避免未来调用顺序变化。

#### 4.6.3 可选：单独函数

建议在 `KexDll` 中增加：

```c
BOOLEAN KexIsWinptyAgentProcess(VOID);
```

便于日志、测试和后续维护。

---

### 4.7 构建与安装

#### 4.7.1 目录布局

新增：

```
02-Prebuilt DLLs/
  winpty/
    x86/
      winpty.dll
      winpty-agent.exe
    x64/
      winpty.dll
      winpty-agent.exe
    LICENSE
    README.txt   (版本、来源、SHA256)
```

也可以直接放 `02-Prebuilt DLLs/x86` / `x64`，但独立目录更清晰，且能避免 `*.dll` 通配复制把 license 之类带进去。

#### 4.7.2 `01-Development Utilities/7zSfx/makesfx.bat`

在 32-bit Extension 和 64-bit Extension 段增加：

```bat
copy "..\..\02-Prebuilt DLLs\winpty\x86\winpty.dll" Archive\Kex32\ >nul
copy "..\..\02-Prebuilt DLLs\winpty\x86\winpty-agent.exe" Archive\Kex32\ >nul

copy "..\..\02-Prebuilt DLLs\winpty\x64\winpty.dll" Archive\Kex64\ >nul
copy "..\..\02-Prebuilt DLLs\winpty\x64\winpty-agent.exe" Archive\Kex64\ >nul
```

并把 license 放到 `Archive\Core\`（或 KexDir 下），例如：

```bat
copy "..\..\02-Prebuilt DLLs\winpty\LICENSE" Archive\Core\winpty-LICENSE.txt >nul
```

不要复制 `winpty-debugserver.exe`。

#### 4.7.3 KexSetup

无需改代码：

- `KexSetup/perform.c` 会把 `Core\*` 放到 KexDir；
- `Kex32\*` / `Kex64\*` 整目录复制；
- 卸载删除 KexDir 及子目录。

#### 4.7.4 构建工具链

- 不引入 winpty 源码编译；
- 主工程继续支持 v100 / Win7 SDK；
- winpty 二进制作为预编译资产，与现有 `02-Prebuilt DLLs` 做法一致。

#### 4.7.5 发布检查

- `winpty.dll` / `winpty-agent.exe` 的 SHA256 与记录一致；
- x86/x64 架构正确；
- 安装后 `Kex32\winpty.dll`、`Kex32\winpty-agent.exe`、`Kex64\...` 存在；
- 卸载后无残留。

---

### 4.8 日志与文档

- 关键事件使用 `KexLogInformationEvent` / `KexLogDebugEvent`：
  - winpty 加载成功/失败；
  - pty 创建/关闭；
  - spawn 成功/失败 + Win32 error；
  - 不支持的 flag/创建标志；
  - resize 失败。
- 不要记录输入/输出内容（避免泄露）。
- `00-Documentation/Changelog.txt` 增加条目。
- 在 README 或 Application Compatibility List 中注明：
  - 需要安装 winpty 文件；
  - 已知限制（抓屏、单次 spawn、创建标志限制）。

---

## 5. API 映射表

| ConPTY API / 行为 | 实现 |
|---|---|
| `CreatePseudoConsole(size, hIn, hOut, flags, &hPC)` | `winpty_open` + 打开 conin/conout + 两个 pump 线程 |
| `ResizePseudoConsole(hPC, size)` | `winpty_set_size` |
| `ClosePseudoConsole(hPC)` | 停 pump + `winpty_free` |
| `PROC_THREAD_ATTRIBUTE_PSEUDOCONSOLE` | side table 记录 `HPCON`，不传给真实 API |
| `CreateProcessW` + pty 属性 | `winpty_spawn` |
| `CreateProcessA` + pty 属性 | 转宽字符后同上 |
| `GetProcAddress(kernel32, "CreatePseudoConsole")` | `Stub_GetProcAddress` 回退 KxBase 导出 |
| `PSEUDOCONSOLE_INHERIT_CURSOR` | 首版忽略，记录日志 |
| `PSEUDOCONSOLE_RESIZE_QUIRK` | 忽略（winpty 直接 set_size） |
| `PSEUDOCONSOLE_WIN32_INPUT_MODE` | 首版忽略/记录日志；Phase 4 实现 INPUT_RECORD → VT |
| `PSEUDOCONSOLE_PASSTHROUGH_MODE` | 无法真正透传；忽略 |
| 输出 EOF | agent `AUTO_SHUTDOWN` + 输出线程关闭 `AppOutput` 副本 |
| 输入 EOF | 应用关闭 hInput 写端 → 输入线程关闭 `Conin` |
| 子进程退出 | agent `EXIT_AFTER_SHUTDOWN` + `winpty_free` 终止残留进程 |

---

## 6. 关键风险与限制

### 6.1 winpty 方案固有限制

1. **抓屏延迟/丢行**：高频输出可能丢行或出现重绘；这是 winpty 的固有特性。
2. **颜色/光标/alt-screen 近似**：winpty 生成的是 ANSI 流，不是真正的 conhost 输出。
3. **VT 输出依赖子进程的 KxBase**：如果子进程未被 VxKex 传播（例如用户关闭传播），VT 序列可能以字面字符进入控制台。
4. **`winpty-agent.exe` 是独立控制台进程**：父进程不是调用者，进程树/Job 语义与真实 ConPTY 不同。
5. **一个 HPCON 只能 spawn 一次**：winpty 限制。
6. **不支持完整 `WIN32_INPUT_MODE` / passthrough**。

### 6.2 进程创建语义差异

- `CREATE_SUSPENDED` / `DEBUG_PROCESS` / `CREATE_NEW_CONSOLE` / `CREATE_NEW_PROCESS_GROUP` / `bInheritHandles=TRUE` 无法完整透传；
- `PROC_THREAD_ATTRIBUTE_JOB_LIST` / `HANDLE_LIST` 需要在 Phase 4 额外处理；
- 如果需要 job 语义，首版建议在 `CreateProcess` 返回后由应用自己 `AssignProcessToJobObject`（对大多数客户端可行）。

### 6.3 沙箱/Job

- Electron/Chromium 的 sandbox job 可能限制 `winpty-agent` 创建子进程；
- 如果目标应用有沙箱，需实际测试；
- 必要时研究 `CREATE_BREAKAWAY_FROM_JOB` 或让 agent 脱离 job（需要改 winpty 或自研 agent，Phase 4）。

### 6.4 版本伪装

- 必须处理 `winpty.dll` 豁免和 `winpty-agent.exe` 特判；
- 否则 winpty 会在 Win7 上误判为 Win8/Win10，导致控制台抓屏行为异常。

### 6.5 安全

- winpty 是第三方未签名二进制；
- 固定版本 + SHA256 + MIT 许可证；
- 安装到 Program Files，依赖目录 ACL 保护。

### 6.6 兼容性

- Win7 无 KB2533623 / KB2670838 时，部分现代应用本身就无法运行；pty 功能也会受影响。
- Win8/8.1 上同样使用 winpty；测试矩阵需覆盖。

---

## 7. 测试计划

### 7.1 PoC（独立于 VxKex）

1. 写一个独立小程序直接调用 winpty：
   - spawn `cmd.exe`；
   - 读输出、写输入；
   - resize；
   - close。
2. 用微软 ConPTY sample 验证 API 形状：
   - `CreatePseudoConsole` + `UpdateProcThreadAttribute` + `CreateProcessW`；
   - 读输出、写输入、resize、close。
3. 记录 winpty 输出格式、EOF 行为、agent 退出行为。

### 7.2 功能测试

- 命令：
  - `cmd.exe /c echo hello`
  - 交互式 `cmd.exe`
  - `powershell.exe`
- 输入：
  - 普通字符、中文、宽字符
  - 方向键、Home/End、Delete
  - Ctrl+C、Ctrl+D / EOF
  - 粘贴
- 输出：
  - 颜色（`color`、ANSI）
  - 清屏、光标移动
  - 大量输出（`dir /s`、`type` 大文件）
  - Unicode / 中文
- pty 生命周期：
  - `ResizePseudoConsole` 连续调用
  - 子进程正常退出
  - `TerminateProcess`
  - `ClosePseudoConsole` 强制结束
  - 应用提前关闭 hOutput / hInput
- 压力：
  - 100 / 1000 次 create-close
  - resize 风暴
  - 并发多个 pty

### 7.3 兼容性回归

- 普通控制台程序（不使用 pty）
- 使用 `InitializeProcThreadAttributeList` 的普通 `CreateProcess`：
  - mitigation policy
  - handle list
  - job list
- Chromium / Electron / Firefox / Qt 应用启动
- 目标应用（见待确认项）

### 7.4 平台矩阵

| 平台 | 架构 | 配置 |
|---|---|---|
| Win7 SP1 | x86 | Debug / Release |
| Win7 SP1 | x64 | Debug / Release |
| Win8.1 | x86 | Debug / Release |
| Win8.1 | x64 | Debug / Release |

### 7.5 验收标准

- 微软 ConPTY sample 在 Win7 + VxKex 下：
  - `CreatePseudoConsole` 成功；
  - `CreateProcessW` 成功；
  - 输出/输入正常；
  - resize 正常；
  - close 后子进程终止；
  - 无窗口闪烁。
- 目标应用的终端功能可用。
- 普通 `CreateProcess` 无回归。
- 安装/卸载后 winpty 文件正确部署/移除。
- 无新增崩溃、挂起、句柄泄漏。
- 日志中无未处理异常。

---

## 8. 分阶段任务清单

### Phase 0：可行性验证（0.5–1 天）

- [ ] 下载并校验 `winpty-0.4.3-msvc2015.zip`
- [ ] 独立 PoC：winpty spawn `cmd.exe`、读写、resize、close
- [ ] 独立 PoC：ConPTY sample 在本机（Win10）跑通，记录 API 行为
- [ ] 确认 winpty 输出/EOF/agent 退出行为
- [ ] 记录问题清单

### Phase 1：KxBase 核心实现（2–3 天）

- [ ] `KxBase.h` 增加 HPCON/flags/原型
- [ ] `conpty.c`：
  - [ ] winpty 动态加载
  - [ ] `Ext_CreatePseudoConsole`
  - [ ] 输入/输出 pump
  - [ ] `Ext_ResizePseudoConsole`
  - [ ] `Ext_ClosePseudoConsole`
  - [ ] live 列表/handle 校验
  - [ ] `BasePtySpawnProcess`
- [ ] `KxBase.vcxproj` / `.filters` 增加文件
- [ ] 最小验证：直接调用 KxBase 的 pty 函数（不经过 ConPTY 客户端）

### Phase 2：API 拦截与回退（2–3 天）

- [ ] `process.c`：`Ext_UpdateProcThreadAttribute` pty 分支
- [ ] `process.c`：attribute side table
- [ ] `process.c`：`Ext_DeleteProcThreadAttributeList`
- [ ] `process.c`：`Ext_CreateProcessW` / `Ext_CreateProcessA`
- [ ] `stubs.c`：`GetProcAddress` 回退
- [ ] `kxbase.def` / `forwards.c` 调整
- [ ] ConPTY sample 端到端跑通

### Phase 3：KexDll / 构建 / 安装（1–2 天）

- [ ] `KexIsRewriteExemptedDll` 豁免 `winpty.dll`
- [ ] `winpty-agent.exe` 版本伪装特判
- [ ] `02-Prebuilt DLLs/winpty/` 资产
- [ ] `makesfx.bat` 复制逻辑
- [ ] 安装/卸载验证
- [ ] 许可证/文档

### Phase 4：增强（按目标应用）

- [ ] `PROC_THREAD_ATTRIBUTE_JOB_LIST` / `HANDLE_LIST`
- [ ] `CREATE_SUSPENDED` 支持
- [ ] `WIN32_INPUT_MODE`
- [ ] 沙箱/Job 场景
- [ ] 如需更高保真度：自研/修改 winpty-agent（创建标志、版本检测、输出模式）

---

## 9. 待确认/后续决策

1. **目标应用**：主要想支持哪个程序？
   - VS Code 终端
   - JetBrains IDE 终端
   - 某个 Electron/Node 应用
   - 自研程序
   这决定 Phase 4 的优先级和测试重点。
2. 是否需要在首版就支持 `PROC_THREAD_ATTRIBUTE_JOB_LIST`（部分 Electron/Chromium 客户端可能使用）。
3. 是否需要为 pty 功能增加 KexCfg 开关；首版建议“调用即启用”，不加配置项。
4. 是否需要在文档中明确“winpty-agent 会被 VxKex 注入”的副作用。

---

## 10. 附录：参考代码位置

- `KexDll/redirects.h`：kernel32/kernelbase/api-ms-win-core-console 重定向
- `KxBase/process.c:283`：`Ext_UpdateProcThreadAttribute`
- `KxBase/stubs.c:49`：`Stub_GetProcAddress`
- `KxBase/console.c` / `conansi.c`：现有 VT/ANSI 支持
- `KxBase/file.c:315`：`Ext_WriteFile` 控制台 ANSI 路由
- `KexDll/dllrewrt.c:480`：`KexIsRewriteExemptedDll`
- `KexDll/propagte.c:394`：`KexInitializePropagation`
- `KexDll/propagte.c:724`：`Ext_NtCreateUserProcess`
- `KexDll/verspoof.c:193`：`KexApplyVersionSpoof`
- `KexSetup/perform.c:842`：`Kex32` / `Kex64` 安装
- `01-Development Utilities/7zSfx/makesfx.bat:104`：预编译 DLL 复制
- winpty 源码参考：
  - `src/libwinpty/winpty.cc`
  - `src/libwinpty/AgentLocation.cc`
  - `src/agent/Agent.cc`
  - `src/agent/Terminal.cc`
  - `src/agent/ConsoleInput.cc`

---

## 11. 附录：winpty 0.4.3 关键 API

```c
winpty_config_t *winpty_config_new(UINT64 agentFlags, winpty_error_ptr_t *err);
void winpty_config_free(winpty_config_t *cfg);
void winpty_config_set_initial_size(winpty_config_t *cfg, int cols, int rows);
void winpty_config_set_mouse_mode(winpty_config_t *cfg, int mouseMode);
void winpty_config_set_agent_timeout(winpty_config_t *cfg, DWORD timeoutMs);

winpty_t *winpty_open(const winpty_config_t *cfg, winpty_error_ptr_t *err);
HANDLE winpty_agent_process(winpty_t *wp);
LPCWSTR winpty_conin_name(winpty_t *wp);
LPCWSTR winpty_conout_name(winpty_t *wp);

winpty_spawn_config_t *winpty_spawn_config_new(
    UINT64 spawnFlags,
    LPCWSTR appname,
    LPCWSTR cmdline,
    LPCWSTR cwd,
    LPCWSTR env,
    winpty_error_ptr_t *err);

void winpty_spawn_config_free(winpty_spawn_config_t *cfg);

BOOL winpty_spawn(
    winpty_t *wp,
    const winpty_spawn_config_t *cfg,
    HANDLE *process_handle,
    HANDLE *thread_handle,
    DWORD *create_process_error,
    winpty_error_ptr_t *err);

BOOL winpty_set_size(winpty_t *wp, int cols, int rows, winpty_error_ptr_t *err);
void winpty_free(winpty_t *wp);

winpty_result_t winpty_error_code(winpty_error_ptr_t err);
LPCWSTR winpty_error_msg(winpty_error_ptr_t err);
void winpty_error_free(winpty_error_ptr_t err);
```

关键常量：

```c
#define WINPTY_FLAG_CONERR              0x1
#define WINPTY_FLAG_PLAIN_OUTPUT        0x2
#define WINPTY_FLAG_COLOR_ESCAPES       0x4
#define WINPTY_FLAG_ALLOW_CURPROC_DESKTOP_CREATION 0x8

#define WINPTY_MOUSE_MODE_NONE          0
#define WINPTY_MOUSE_MODE_AUTO          1
#define WINPTY_MOUSE_MODE_FORCE         2

#define WINPTY_SPAWN_FLAG_AUTO_SHUTDOWN      1
#define WINPTY_SPAWN_FLAG_EXIT_AFTER_SHUTDOWN 2
```

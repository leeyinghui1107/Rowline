# 游戏结束流程与自动重新开始重构方案（复核修订版 v3）

> 范围：Rowline（Rust 重实现）游戏结束、进榜、总榜确认、自动开始新局，以及直接关联的记录分、模态输入、姓名输入/渲染、存档与验证方式。
>
> 状态：**已完成 / Done（v0.1.1）**。
>
> 本版已按两轮复核意见收敛设计：不新增平行状态字段，统一使用 `Overlay` 作为唯一模态状态源；固定所有关闭/确认分支，删除备选方案；明确记录分与比例尺基数的分工；固定 IME 组合态下的物理键/点击守卫；统一输入/长度/渲染策略；集中存档清洗与保存触发点；固定验收命令，并补充真实结束入口、组合态和文档同步的精确边界。

---

## 0. 复核意见处理摘要

| 复核点 | 本版处理 |
|---|---|
| `end_flow` 与可写 `overlay` 双状态源、与 DoD 自相矛盾 | 不引入 `end_flow`；删除 `game_over` / `game_over_ack`；给现有 `Overlay` 增加 `GameOverNotice` 与 `EndScoreboard`，姓名框复用 `NameEntry`；`overlay` 改私有；`is_game_over()` 由 `overlay` 是否属于三个结束变体派生。 |
| 交互分支存在 A/B、保留/移除、F4 冲突 | 2.2 给出唯一状态转换矩阵：Notice 仅 OK/X/Enter/Space 确认；NameEntry 确认写榜，Esc/X 放弃并直接新局（IME 组合期 Esc 仅取消组合）；EndScoreboard 所有关闭/确认路径直接新局，Clear 停留；输入优先级固定。 |
| 记录分语义：`best_score`/`king_record` 必须分离 | 唯一口径：HUD 记录分与持久化记录 = 清洗后榜单最高分；`king_score()` 直接返回 `best_score()`。`king_record` 仅作人物比例尺基数，只在 `start_new_game`/`load_save`/`clear_scores` 同步为 `best_score()`；`accept_name` 不重算 `king_record`，保留新局 `ScaleReset`。同步修正文档 03 第 250 行与文档 11 第 427 行。 |
| 公开辅助方法契约/兼容面被高估 | 明确 `offer_name_entry`、`ack_game_over`、`set_game_over`、`accept_name`、`dismiss_overlay` 的行为与前置条件；`dismiss_overlay` 降私有仅处理普通 overlay；重复 `accept_name` 被 overlay 检查阻止；`set_game_over(false)` 只委托 `start_new_game()`，不再手工改写 `overlay`/`phase`。 |
| 解码层校验与 `load_save` 清洗职责冲突 | 解码器只校验语法与版本 1..=`SAVE_VERSION`（保留版本 1 往返与换行转义测试）；所有数据清洗集中在 `Game::load_save`，清洗后空表恢复默认表；对传入字符串的纯插入/宽度判断助手由物理键、IME 与 `load_save` 共用。 |
| 保存触发点/原子写/`resumed` 过度设计 | 单一 `scores_dirty` 脏标记，`about_to_wait` 检测落盘 + 正常退出最终保存；不在 `Resized`/`Moved` 写盘；不改 `FileSystem` trait、不做原子重命名；`resumed` 以 `window.is_some()` 提前返回。 |
| ASCII/IME/repeat 输入方案会写坏输入 | 保留“物理键负责 ASCII/编辑，`TextInput` 负责 IME 提交”的现有契约与 `TextInput` 外层三分支结构；抽取作用于目标字符串的纯插入/宽度判断助手；组合态屏蔽除 Esc 外的全部物理键及点击 OK，Esc 只清组合、X 放弃并新局；`ime_start` 提交包含 ASCII 且先回退到 UTF-8 边界；`key_char` 接 modifiers（Ctrl/Alt/Logo 不产字符）；repeat 字段提前到 Step 1。 |
| 裁剪与宽度估算不符合渲染实现 | 姓名框不做滚动/二次裁剪，输入端以固定 320px 预算硬限制；估算固定按 16px（GPU 字图集实际字号）；删除 28 字节方案；总榜行先预扣省略号宽度再裁前缀，分数按实际宽度右对齐。 |
| 测试绕过主根因、命令不唯一、截图基线不存在 | 增加直接走 `apply_move_result` 真实结束分支的测试；完整流程一律走 `handle_event`；几何只保留 `game_over_rects`；DoD 固定 MSVC 环境 + 三条 cargo 命令；截图改离线冒烟，不提交被 `.gitignore` 忽略的 `build/`。 |
| 文档同步会把重实现行为写进原作观察 | 文档 11 第 109-176 行只保留原作截图/静态分析事实（可加一句说明 X/Esc 属于重实现扩展）；具体 X/Esc/Enter 规则只写入实现段（361-370、402、417、421 行）；文档 03 第 91 行同时修改“允许动作”和“离开条件”。 |

---

## 1. 问题清单（按优先级）

### P0-1 未进榜 / 0 分结束后不自动开始新局（主根因）

- 位置：`rust/crates/app/src/game.rs`
  - `Game::apply_move_result`（约 924-967 行，结束判定在 959-962 行）
  - `Game::handle_event`（约 549-562 行）
  - `Game::ack_game_over`（约 1003-1010 行）
  - `Game::frame`（约 1208-1225 行）
- 现象：
  1. `!engine.has_legal_move()` 后置 `game_over = true; game_over_ack = false`。
  2. 玩家按任意键或鼠标左键确认结束弹窗，`ack_game_over()` 将 `game_over_ack` 置 `true`。
  3. 若分数不进榜，`ack_game_over()` 不打开任何 overlay，`overlay` 保持 `None`。
  4. 弹窗消失但 `game_over` 仍为 `true`，棋盘已满且没有任何新局入口，只能手动 F4/菜单“新游戏”。
- 触发条件：分数为 0，或 16 行已满且分数不严格大于末行（`core/src/scoreboard.rs:113-115`）。

### P0-2 进榜流程中除“总榜 OK”按钮外的所有关闭路径都不自动重开

- 位置：`game.rs` 的 `overlay_click`（1102-1132）、`name_key`（831-858）、`menu_key`（786-828）、`dismiss_overlay`（1042-1045）。
- 现状分支：

  | 路径 | 当前行为 | 结果 |
  |---|---|---|
  | 总榜点击“确定” | `dismiss_overlay(); if game_over { start_new_game(); }` | 唯一正常路径 |
  | 总榜点击关闭 X | 仅 `dismiss_overlay()` | 卡死 |
  | 总榜按 Esc | `menu_key` 调 `dismiss_overlay()` | 卡死 |
  | 总榜按 Enter | 无 overlay Enter 处理 | 键盘无法确认 |
  | 总榜点击“清除” | `clear_scores()` | 停留；后续可能带出旧记录分（P0-4） |
  | 姓名框 Enter / 点击 OK | `accept_name()` → 总榜 | 进入总榜路径 |
  | 姓名框 Esc / 点击 X | 仅 `dismiss_overlay()` | 不记分且卡死 |

### P0-3 结束状态仍可交互棋盘

- 位置：`Game::click_at`（864-921）、`Game::update_hover`（974-991）、`hover_commands`（1372-1379）。
- 现状：`click_at`/`update_hover` 未检查结束状态；`hover_commands` 仅隐藏未确认弹窗的悬停环。卡死后点击棋盘仍会改变 `selected`/`phase`，悬停环重新出现。

### P0-4 记录分与榜单/比例尺基数语义混用

- 位置：`game.rs:238-251`（`best_score`/`king_score`）、`317-324`（`update_figure_targets`）、`515-527`（`load_save`）、`1023-1095`（`accept_name`/`clear_scores`/`start_new_game`）、`3901-3944`（ScaleReset 测试）、`tools/src/bin/rowline-shot.rs:134-146`（AfterRecord 场景）。
- 现象：
  1. `start_new_game()` 仅凭当前 `engine.score() > king_record` 直接提升 `king_record`，不写 `scores`；F4 中断对局、取消姓名后 F4、清榜后确认都会产生榜单中不存在、重启丢失的“幽灵纪录”。
  2. `king_score()` 取 `best_score().max(king_record)`；`best_score()` 取 `scores.first()`，依赖未强制保证的排序；`load_save` 却用 `max()`。
  3. `clear_scores()` 不重置 `king_record` 与 `reset_anim`。
  4. 分数直接 `as u32`，与 `update_figure_targets` 的 `.max(0)` 不一致。
- 关键约束：`best_score()`（HUD/持久化记录）与 `king_record`（人物比例尺基数）是**两个不同概念**。`accept_name` 写榜后 HUD 立即显示新纪录，但 `king_record` 必须留到 `start_new_game` 再切换，才能触发 450+550 ms 的 `ScaleReset`（见 `game.rs:1060-1062` 注释、`docs/03_FEATURE_SPEC.md:155-159`、`docs/11_SCREENSHOT_OBSERVATIONS.md:433-434`）。方案不能把二者合并到 `accept_name` 里立即更新。

### P1-5 状态来源分散、`Phase::GameOver` 未使用

- `game.rs:86-91` 的 `game_over`/`game_over_ack` 与公开可写 `overlay` 自由组合，出现不可达/非法组合；`Phase::GameOver` 已定义但从未使用；`dismiss_overlay` 不区分普通查看榜与结束流程中的榜。

### P1-6 模态优先级错误，菜单/快捷键/退出键穿透

- 位置：`game.rs:549-620`、`786-828`、`1102-1132`、`frame`（1208-1225）；`main.rs:532-553`（F11 全屏在 `handle_event` 外独立执行）。
- 现象：
  - 仅 `NameEntry` 在 `handle_event` 开头拦截按键；其他 overlay 打开时 `menu_key` 与 `Command::from_key` 仍执行。
  - F10/Alt+F 在 overlay 下打开不可见菜单，Esc 先关隐藏菜单；H/F1/F5/F4 可切换/重开。
  - Alt+F9 全局退出现在位于后续 match 分支中，若模态先返回会被吞掉；F11 则不受 Game 是否消费影响，仍会切全屏。
  - 键盘快捷键执行命令后菜单不关闭；`start_new_game` 不关闭菜单。

### P1-7 游戏结束弹窗按钮无命中逻辑，任意键/点击都确认

- 位置：`game.rs:549-562`、`game_over_dialog`（1922-1990）、`dialog_chrome`（1728-1785）。
- 现状：弹窗画了 120×36“确定”按钮和标题栏 X，但无对应几何 helper；任意键/任意左键确认；点击标题、空白、X 全部等同确定。文案“查看高分榜，或开始新游戏”（1964-1969）与行为不符。F11 等全局键同时带来混合副作用。

### P2-8 姓名输入、IME、repeat 与文本布局问题

- 位置：`game.rs:564-575`、`621-686`、`831-858`、`1477-1519`、`3558-3585`；`core/src/input.rs:13-125`；`main.rs:607-676`。
- 现象：
  - `key_char` 仅小写字母/数字/空格；不接收 `modifiers`；不支持大写、数字上档符号；无标点键（`Key` HID 枚举本身无 `-_.` 变体）。
  - 无 repeat 过滤：长按 Enter 可连续越过结束弹窗、姓名框和总榜；长按 F4 连续重开；长按字符重复输入。
  - 组合态（`ime_start` 非空）按 Esc 直接退出/丢弃姓名框，误伤中文输入法取消候选；`dismiss_overlay`/`offer_name_entry`/`accept_name` 不清理 `ime_start`，下次打开可能按旧字节索引截断；`accept_name` 重复调用可能二次写榜。
  - 现有 `game.rs:568-574` 已在组合态屏蔽全部物理键（仅 Esc 走 `dismiss_overlay`），这一守卫是正确的，重构必须保留：组合态下 Enter/Backspace/字母键及点击 OK 都不能绕过组合直接提交；否则会删改已输入姓名或提前把未提交的拼音写入榜单。
  - 姓名按 24 `char` 截断但无宽度限制，24 个汉字超出 360px 输入框；`estimate_text_width` 用 14px（Body）估算而 GPU 文本实际按 16px 字图集绘制，低估约 12%；`RenderCmd::Text` 无裁剪矩形；总榜分数硬编码 8px/字符、长名字可能与分数重叠，且按 `at.x` 写的测试无法检测溢出。

### P2-9 存档、加载与持久化问题

- 位置：`storage/src/lib.rs:54-147, 205-214, 265-345`；`core/src/save.rs:52, 117-137`；`game.rs:515-527`；`main.rs:72-80, 119-158, 270-309, 678-686`、headless 760 行；`platform/src/lib.rs:76-85`。
- 现象：
  - 仅在正常退出时保存，崩溃丢失榜单；在 `Resized`/`Moved` 直接写盘又会造成拖拽 I/O 抖动（本方案不采用）。
  - `resumed` 每次都会重新 `load_save` 并重新创建窗口/渲染器，不仅仅是重复加载。
  - `TextFormat::decode` 不校验版本；若在解码层拒绝 17 行/超长名字，会让 `load_save` 整体失败并连带丢弃合法榜单与窗口设置；现有测试要求版本 1 可往返、换行转义可还原、legacy 导入含 16 行空名 0 分占位行。
  - `FileSystem` trait 只有 `app_dir`/`read`/`write`/`exists`，无 rename；本期不做原子写改造。

### P2-10 `start_new_game` 清理不完整

- 位置：`game.rs:1057-1095`。
- 现状：未清 `name_input`/`name_select_all`、`menu` 未关闭、`effects` 粒子残留；直接调用的现成 API 为 `effects.clear()`（`core/src/effects.rs:69`）与 `menu.close()`（`core/src/menu.rs:109`）。`Engine::new_game` 不重置 `step`（仅 replay 工具用，低风险）。

### P3-11 测试与验证盲区

- `game.rs:3364-3402` 仅测总榜 OK 重开；`3437-3488` 未覆盖 Esc/X/Enter；`3838-3844` 只断言 losing score 时 `overlay == None`，反向固化了卡死行为。
- 主根因在私有 `apply_move_result` 的 959 行；只用 `set_game_over(true)` 驱动测试会在漏改真实入口时仍全绿。
- 旧测试直接调用 `overlay_click`/`name_key`，绕过模态键盘/点击路由。
- 验证命令写法不统一；`tools/win/verify.ps1:258-269` 的 Rust 门禁实际为 `cargo build --release --workspace --all-features` 与 `cargo test --release --workspace --all-features`。
- `.gitignore:21` 忽略 `build/`，仓库没有受控截图基线；`build/` 下产物不应作为提交目标。

---

## 2. 唯一行为规范（无备选分支）

### 2.1 状态来源：只以 `Overlay` 为模态真相源

- 删除 `Game.game_over` 与 `Game.game_over_ack`。
- `Overlay` 变体：

```rust
pub enum Overlay {
    None,
    GameOverNotice, // 结束提示弹窗（原 game_over && !ack）
    NameEntry,      // 仅作为结束流程中的姓名输入
    EndScoreboard,  // 结束流程中的总榜
    Scoreboard,     // 普通查看总榜（菜单 H / 命令）
    About,
    Help,
    Statistics,
}
```

- `Game.overlay` 改为私有；模块外不得直接读写，测试不得直接赋值，统一通过 `set_game_over`/`offer_name_entry`/`handle_event`/查询方法驱动（如需供测试/工具读取，可提供 `pub fn overlay(&self) -> Overlay`）。
- `pub fn is_game_over(&self) -> bool`：`matches!(self.overlay, Overlay::GameOverNotice | Overlay::NameEntry | Overlay::EndScoreboard)`。
- 不变量：
  1. `is_game_over() == true` ⇔ `overlay` 必为上述三个结束变体之一；不可能出现结束态却无任何可见模态。
  2. `phase == Phase::GameOver` 只在三个结束变体中成立；普通 `Scoreboard`/`About`/`Help`/`Statistics` 不改变 `phase`。
  3. 结束流程只通过 `start_new_game()` 回到 `Overlay::None`/`Phase::Ready`；不存在 `dismiss_overlay()` 之类的旁路出口。
  4. 任何未写入 `scores` 的当前局分数不得成为持久化记录分。

### 2.2 状态转换矩阵

| 当前状态 | 输入 | 动作 / 下一状态 |
|---|---|---|
| 对局中（`overlay == None`） | 落子完成且棋盘满（`!has_legal_move()`） | `enter_game_over_notice()` → `Overlay::GameOverNotice`，`phase = Phase::GameOver` |
| `GameOverNotice` | 点击 120×36 OK、点击标题栏 X（`close_rect`）、Enter、Space | `confirm_end_notice()`：分数进榜 → `Overlay::NameEntry`；否则 → `start_new_game()` |
| `GameOverNotice` | 其他按键（含 Esc/F4/F10/F11/Alt+F/O）或其他点击 | 忽略并消费，不改变状态 |
| `NameEntry` | `ime_start` 为空时点击 OK 或按 Enter | `accept_name()` 写榜一次 → `Overlay::EndScoreboard` |
| `NameEntry` | Esc（`ime_start` 为空）或点击关闭 X | 放弃本次上榜，不修改 `scores`，直接 `start_new_game()` |
| `NameEntry` | `ime_start` 非空（IME 组合中）按 Esc | 仅清 `ime_start` 并消费，不退出姓名框 |
| `NameEntry` | `ime_start` 非空时按其他物理键（含 Enter/Backspace/字母等） | 全部忽略并消费：不调用 `name_key`/`accept_name`，不修改 `name_input`，等待 IME 提交 |
| `NameEntry` | `ime_start` 非空时点击 OK | 仅消费，不提交；待组合提交后再确认 |
| `NameEntry` | 点击输入框区域（`field` 内） | 仅将 `name_select_all` 置 `false` 并消费（与现有一致） |
| `NameEntry` | `ime_start` 为空时的其他编辑键/可打印字符（含 H） | 按第 3.3 节编辑姓名；H 写入字符，不触发普通总榜/菜单 |
| `NameEntry` | IME `Preedit`/`TextInput` | 按第 3.3 节处理；提交可上屏 |
| `NameEntry` | 点击空白/标题（除 X、输入框、OK 外）/其他位置 | 消费，不改变状态 |
| `EndScoreboard` | 点击 OK、Enter、Esc、点击关闭 X | 直接 `start_new_game()` |
| `EndScoreboard` | 点击 Clear | `clear_scores()` 并停留在 `EndScoreboard` |
| `EndScoreboard` | 其他点击/按键 | 消费，不改变状态（Enter 除外） |
| `Scoreboard`（普通） | 点击 OK、Enter、Esc、点击关闭 X | `dismiss_overlay()` 仅关闭，不重开、不改对局 |
| `Scoreboard`（普通） | 点击 Clear | `clear_scores()`，停留 |
| `About`/`Help`/`Statistics` | Esc、点击 X/按钮（About/Help/Stats 还支持点击面板外） | `dismiss_overlay()`；Enter 忽略 |
| 任意非 `None` overlay | Alt+F9 | **先于模态处理**：`quit = true` |
| 任意非 `None` overlay | F4/F5/F1/F10、Alt+F/O 等非该模态功能键 | 忽略并消费（普通 overlay 也不触发菜单/快捷键/棋盘）；`NameEntry` 下可打印字符仍按 3.3 输入，`Scoreboard`/`EndScoreboard` 的 H/Esc/Enter 等按对应模态规则处理 |
| 任意状态（`overlay == None`） | F4 / 菜单“新游戏” | `start_new_game()` |
| 任意状态 | F11 | Game 层始终忽略；`main.rs` 独立切换全屏，不触发确认/关闭 |

固定键盘处理顺序（`handle_event`）：

1. 处理 `InputEvent::QuitRequested` 与 `KeyPressed { key: F9, modifiers.alt: true }` 全局退出（在一切模态判断之前）。
2. 若 `KeyPressed { repeat: true, .. }`，直接消费并 return（不重复确认、开新局、输入或触发快捷键）。
3. `overlay != None`：进入模态键盘分支，处理该模态允许的键后**始终 return**。其中 `NameEntry` 先判断 `ime_start`：
   - `ime_start.is_some()`：仅 Esc 清 `ime_start` 并消费；其余所有物理键（含 Enter/Backspace/字母）直接消费返回，不调用 `name_key`/`accept_name`，也不改 `name_input`。
   - `ime_start.is_none()`：才按 3.3 分派编辑键/Enter/Esc。
4. `menu_key`（其中已不再有不可达的浮层 Esc 分支）。
5. Alt+F / Alt+O 菜单快捷键。
6. `Command::from_key`。
7. 普通棋盘输入。

鼠标处理顺序：左键按下 → `overlay_click`（所有 overlay 内点击均消费并 return）→ `menu_click` → `click_at`。`click_at` 与 `update_hover` 额外以 `overlay != None` 作为防御式前置检查。

菜单关闭：仅在 `run_command` 入口与 `start_new_game` 中关闭（`toggle_overlay` 只由 `run_command` 调用，不重复加逻辑）。

### 2.3 `frame` 绘制统一

- 删除独立的 `if game.game_over && !game.game_over_ack` 绘制块。
- 统一为：`if overlay != None` 画一次 scrim，然后按 `overlay` 匹配一次：
  - `GameOverNotice` → `game_over_dialog`
  - `NameEntry` → `name_entry_overlay`
  - `EndScoreboard` / `Scoreboard` → `scoreboard_overlay`
  - `About` / `Help` / `Statistics` 对应绘制。
- `hover_commands` 与 `update_hover` 沿用现有“`overlay != None` 即隐藏/清空”的判断。

---

## 3. 详细设计

### 3.1 状态、入口与公开方法契约

#### 3.1.1 进入与重置

- `enter_game_over_notice()`（私有）：
  - `overlay = Overlay::GameOverNotice`；
  - `phase = Phase::GameOver`；
  - `menu.close()`；
  - 清选中、路径、悬停、移动/选中动画（`selected=None`、`path.clear()`、`hovered=None`、`move_anim=None`、`select_anim=None`、`name_select_all=false`、`ime_start=None`）。
- `apply_move_result` 中 `!self.engine.has_legal_move()` 时调用 `enter_game_over_notice()`（替换原布尔设置）。
- `confirm_end_notice()`（私有）：仅当 `overlay == GameOverNotice`：
  - `score = current_score_u32()`（`score.max(0)` 保护）；
  - 若 `Scoreboard::new(self.scores.clone()).qualifies(score)` → `offer_name_entry()`；
  - 否则 → `start_new_game()`。
- `start_new_game()` 完整重置（所有结束出口和 F4 共用）：
  - `engine.new_game()`；
  - `overlay = Overlay::None`、`phase = Phase::Ready`；
  - `name_input = default_player_name().to_string()`、`name_select_all = false`、`ime_start = None`；
  - `menu.close()`、`effects.clear()`；
  - 清空选中/路径/悬停/所有动画（`clear_anim`、`win_anim`、`move_anim`、`select_anim`、`record_anim`、`reset_anim` 等，按比例尺流程重新设置）；
  - 执行 3.2 节的比例尺切换与 `update_figure_targets()`。
- `set_game_over(bool)`（公开测试/截图辅助）：
  - `true`：等价进入 `GameOverNotice`（同步 `phase = GameOver`、清选中/路径/悬停/菜单及相关动画）；
  - `false`：**直接调用 `start_new_game()`**，不得手工只改 `overlay`/`phase`；这样不会造出“非结束态 + Ready + 棋盘仍满”的伪状态，也不变量 3 无旁路。现有调用点全部传 `true`，签名不变。
- `offer_name_entry()`（公开）：
  - 直接进入结束流程姓名态：`overlay = Overlay::NameEntry`、`phase = Phase::GameOver`；
  - 重置 `name_input = default_player_name()`、`name_select_all = true`、`ime_start = None`；
  - `confirm_end_notice` 进榜时内部也调用它。
- `ack_game_over()`（公开兼容）：
  - 仅当 `overlay == Overlay::GameOverNotice` 时转调 `confirm_end_notice()`；其他状态直接返回，不做任何事。
- `accept_name()`（公开）：
  - 开头检查 `overlay == Overlay::NameEntry`，否则直接返回；
  - 规范化姓名（trim、空则默认名）；若 `score > 0` 追加 `ScoreRecord`、按分数降序排序、截断 16 行，并置 `scores_dirty = true`；
  - 完成后 `overlay = Overlay::EndScoreboard`，清 `ime_start`、`name_select_all`；
  - 因上一行改变 `overlay`，重复调用 `accept_name()` 会在检查处返回，不会二次写榜。
- `dismiss_overlay()`：保留原名但改为**私有**，仅用于普通 `Scoreboard`/`About`/`Help`/`Statistics`：`overlay = None`、`name_select_all = false`、`ime_start = None`。结束流程的任何出口都不得调用它。

#### 3.1.2 按钮几何（单一实现）

- 新增 `game_over_rects(layout) -> (panel: Rect, ok: Rect)`，ok 为 120×36；标题栏 X 始终使用现有 `close_rect(panel)`。
- `game_over_dialog` 与 `GameOverNotice` 的点击命中都只调用 `game_over_rects` 与 `close_rect`；删除“或复用 `dialog_button_rect`”的备选。
- `GameOverNotice` 行为：命中 OK 或 X → `confirm_end_notice()`；其他点击消费忽略。X 保留绘制并在代码注释中明确“X 等同于确定并继续流程”。
- `name_key` 与 `overlay_click` 的纯按钮/编辑局部行为保留单元测试；完整流程测试统一走 `handle_event`。

### 3.2 记录分、比例尺与榜单

唯一口径：

- **HUD 左框 / 持久化记录分** = 清洗后 `scores` 的降序首项（`best_score()`）。
- **`king_record`** = 人物高度比例尺的当前基数，仅用于 `score_to_height`/`update_figure_targets`，不等于 HUD 记录分。
- `best_score()`：`self.scores.first().map(|r| r.score).unwrap_or(0)`；必须保证 `scores` 在所有修改点都保持“降序、≤16 行、正分、名字已清洗”。
- `king_score()`：直接返回 `best_score()`，不再与 `king_record` 取 `max()`。
- `update_figure_targets()`：`king_rise_target = score_to_height(self.king_record, self.king_record)`（比例尺基数）；挑战者仍按 `engine.score().max(0)` 相对 `king_record` 计算。

同步点：

| 操作 | 对 `scores` | 对 `king_record` | 动画/其他 |
|---|---|---|---|
| `accept_name()` | 追加正分、降序、截断 16、置脏 | **不改** | HUD 经 `best_score()` 已显示新纪录；比例尺等待新局切换 |
| `start_new_game()` | 不改 | 切换前判断 `best_score() > old king_record`；`record_from = king_score()`、保存 `king_from`/`challenger_from`；然后 `king_record = best_score()` | 重置引擎/交互；仅记录变大时创建 `ScaleReset`（450+550 ms）；否则 `reset_anim=None`，更新目标 |
| `clear_scores()` | `scores = default_table()`（含国王 100）；置脏 | `king_record = best_score()` | `reset_anim = None`，`finish_figure_animation()` 贴齐高度 |
| `load_save()` | 清洗/排序/截断（见 3.4）；空则 `default_table()` | `king_record = best_score()` | `reset_anim = None`，`finish_figure_animation()`；清脏标记 |
| 对局中 F4 | 不改 | `start_new_game` 中 `best_score() == 旧 king_record`，不产生新纪录 | 无 `ScaleReset`，不写榜 |
| `NameEntry` Esc/X | 不改 | 经 `start_new_game()`，与榜单一致，不产生幽灵纪录 | 直接新局 |

- 所有 `engine.score()` 转 `u32` 使用 `score.max(0) as u32`（或 `u32::try_from(...).unwrap_or(0)`）。
- 同步修正：
  - `docs/03_FEATURE_SPEC.md:250` 将“榜单里 `国王` 那条记录的分数”改为“榜单最高分”；
  - `docs/11_SCREENSHOT_OBSERVATIONS.md:427` 删除“或本局已超越时取本局分”旧口径，改为“左侧=榜单最高分；破纪录过程中保持不变；新局按新纪录重算”，与同文件 433-434 及文档 03 第 155-159 行一致。
- 测试/工具调整：
  - `a_new_record_drops_both_figures_then_raises_the_king`（`game.rs:3901-3944`）前置条件改为唯一顺序：先给引擎设 160 分并在旧比例尺（`king_record` 仍为 100）下完成/贴齐人物高度，再调用 `offer_name_entry()`→`accept_name()` 写入榜单（二者不重置引擎分数也不改 `king_record`），紧接着 `start_new_game()`；后续断言保持。**不得用 `load_save` 预置**：它会立即同步 `king_record = 160` 并贴齐高度，导致 `start_new_game` 判不出新纪录、无 `ScaleReset`，且“挑战者 150 > 国王 100”的旧尺度断言不成立。
  - `tools/src/bin/rowline-shot.rs` 的 `Scenario::AfterRecord` 改为 `set_score(160)` 后先走公开 `offer_name_entry()`→`accept_name()` 写入榜单，再 `start_new_game()`（不要求新增公开字段访问）。

### 3.3 输入、IME、repeat 与姓名编辑

- **契约不变**：物理按键负责 ASCII 字母/数字/空格与编辑键；`TextInput` 仅用于 IME 提交。不切换到 winit 文本事件，不改变 `TextInput` 语义：
  - 保留 `game.rs:640-685` 三个分支分工：`ime_start` 存在时的提交替换拼音；无组合态的非 ASCII 提交清理尾部拼音后写入；无组合态（`ime_start` 为空）的独立 ASCII `TextInput` 继续忽略（现有测试 `ime_text_is_appended_to_the_name_entry` 继续成立）。
  - 将三处重复的逐字入队循环抽成一个私有纯助手（如 `append_name_char(target: &mut String, ch: char)`，配套宽度判断也只读取传入的目标字符串），同时执行字符数与显示宽度双重限制（见 3.5）。助手不读写 `self.name_input`：物理键/`TextInput` 传入 `&mut self.name_input`，`load_save` 对每条记录构造局部 `String` 使用。
- **组合态**：
  - 保留并明确现有 `game.rs:568-574` 的物理键守卫：`ime_start.is_some()` 时仅 Esc 特判；其余所有物理键（Enter/Backspace/字母/数字/H 等）一律消费返回，不进入 `name_key`、不调用 `accept_name`、不修改 `name_input`、不切换 overlay。鼠标侧同步：`ime_start` 非空时点击 OK 仅消费不提交；点击关闭 X 仍按既定规则放弃上榜并 `start_new_game()`；点击 `field` 仍只清 `name_select_all`。
  - 组合态收到物理 Esc：只清 `ime_start` 并消费该键，不退出姓名框；之后 `ime_start == None` 时 Esc 才执行“放弃上榜并直接 `start_new_game()`”。
  - `ime_start` 提交（`TextInput` 组合分支）：先 `ime_start.take()` 并清空；将截断位置回退到合法 UTF-8 字符边界后再截断；写入提交文本中全部非控制字符（**包含 ASCII**）。**组合态提交分支内部本来就不额外丢弃 ASCII，无需删除任何分支**；`TextInput` 外层三分支结构保持不变，特别是 `ime_start` 为空时的纯 ASCII 分支继续忽略。
  - 所有打开/关闭/接受/新局路径（`offer_name_entry`、`dismiss_overlay`、`accept_name`、`start_new_game`、`set_game_over`）统一清理 `ime_start`。
  - 平台时序差异（部分平台先发空 preedit 再发 Esc）记录为风险，不引入复杂状态机。
- **`key_char(key, modifiers)`**：
  - 若 `modifiers.control || modifiers.alt || modifiers.logo` 任一为真 → `None`（避免 Ctrl+V 输入 `v`）；
  - 支持 `A-Z/a-z`（按 `modifiers.shift` 区分大小写）、`0-9`，Shift 时数字键输出美式上档符号 `!@#$%^&*()`，空格；
  - 不扩展 `core/src/input.rs` 的 HID `Key` 枚举去支持 `-_.` 等无键位变体；剪贴板粘贴不在本期范围。
- **repeat**：
  - 在 Step 1 给 `core::input::InputEvent::KeyPressed` 增加 `repeat: bool`；
  - `main.rs` 构造 `KeyPressed` 时传 winit `event.repeat`；
  - `game.rs` 中所有 `KeyPressed { key, modifiers, .. }` 模式补 `..`，测试构造点补 `repeat: false`；
  - `handle_event` 在完成全局退出处理之后、其余路由之前：若为 `KeyPressed { repeat: true, .. }` 直接消费 return（不重复开新局、不重复输入、不重复触发确认）。
- **NumpadEnter**：`main.rs:translate_key` 将 `KeyCode::NumpadEnter` 映射为 `Key::Enter`。
- `name_key` 增加 `modifiers` 参数（传入 `handle_event` 的 `modifiers`），同步直接调用它的测试（传 `Modifiers::default()`）。

### 3.4 存档解码、清洗与保存

**职责分层（无冲突）**：

1. `storage::TextFormat::decode`（只校验语法与版本）：
   - 允许版本 `1..=SAVE_VERSION`（含两端，保留现有版本 1 编码/解码往返测试）；
   - 拒绝版本 0、高于 `SAVE_VERSION`、缺 `rowline-save` 头、坏转义、坏数字、未知记录；
   - **不在解码层**限制行数、名字长度或拒绝换行转义（`quote`/`parse_score` 继续支持 `\n`/`\r`/`\t` 往返）；legacy 导入的 16 行空名 0 分占位保持可解析。
2. `Game::load_save(save)`（唯一数据清洗点，函数签名不变）：
   - 对每条 `ScoreRecord`：剔除名字中全部控制字符（与 `TextInput` 的过滤一致）并 `trim()`；
   - 处理正分行：名字为空则替换为 `scoreboard::default_player_name()`（`挑战者`）；
   - 丢弃 `score == 0` 的行（空槽由 `Scoreboard::new` 补齐）；
   - 对名字做 UTF-8 安全截断，使其满足第 3.5 节 320px 固定宽度预算：对每条记录从空 `String` 开始，用同一纯插入助手逐字投喂清洗后的字符（不触碰 `self.name_input`，按字符边界接受/拒绝）；
   - 按分数降序排序，截断到 `scoreboard::ROWS`（16）；
   - 若清洗后为空 → 恢复 `default_table()`；
   - 令 `king_record = best_score()`，`reset_anim = None`，调用 `finish_figure_animation()`；
   - 清 `scores_dirty`；设置/清理 `settings` 保持原逻辑。
3. `save` 脏标记与触发：
   - `Game` 增加私有 `scores_dirty: bool` 与 `pub fn take_score_dirty(&mut self) -> bool`（返回原值并清零）。
   - `accept_name` 实际写入行时置 `true`；`clear_scores` 置 `true`；`load_save` 置 `false`；`start_new_game` 不改脏标记。
   - 保存点固定为两处：
     1. `main.rs::about_to_wait` 每轮检查 `game.take_score_dirty()`，为真调用现有 `store_save(&mut self.fs, &game.to_save())`；
     2. GPU `run()`（678-686）与 headless（760）正常退出时的最终 `store_save`，继续保存几何位置等。
   - 明确取舍：不在 `Resized`/`Moved` 写盘、不加周期定时器或回调；崩溃保护覆盖已入榜分数，窗口位置仍以正常退出保存为准。
   - 本期不修改 `FileSystem` trait、不做原子重命名；沿用 `store_save` 的错误日志/不 panic 行为。
4. `resumed`：
   - 函数第一行检查 `if self.window.is_some() { return; }`；
   - 首次初始化失败时 `window` 仍为 `None`，允许重试；重复 `resumed` 既不重复加载存档也不重建窗口/GPU 资源。

### 3.5 姓名长度与文本渲染

- **输入端硬上限，姓名框不滚动、不做二次裁剪**：
  - 固定常量 `NAME_WIDTH_BUDGET = 320.0`（逻辑 px，不依赖 `Layout`）。
  - 最小客户区宽为 444（`core/src/layout.rs` 布局测试锁定）；`name_entry_rects` 面板宽在最小宽度下仍为 400，输入框宽 `400 - 40 = 360`，320 预算留左右余量。
  - 宽度估算复用现有 `estimate_text_width`，但统一传入固定字号 `16.0`，与 `main.rs` 中 `set_font(..., FONT_SIZE=16.0, ...)` 及 GPU 后端忽略 `RenderCmd::Text.size`、统一使用 16px 字图集的事实一致（不要用 `TextRole::Body` 的 14.0，否则低估汉字宽度约 12%）。
  - 共享的纯插入/宽度判断助手对**物理键与 IME 提交**都执行：对传入的目标字符串，检查 `target.chars().count() < 24` 且“追加该字符后的 `estimate_text_width(candidate, 16.0) <= 320.0`”；不满足则拒绝该字符。助手不读写 `self.name_input`；`load_save` 对每条记录使用局部 `String` 调用同一助手逐字截断，因此不会污染当前游戏姓名。
  - 删除“按 legacy 28 字节截断”的方案，避免切断 UTF-8 且与 24 字符冲突。
- **总榜行显示截断**：
  - 每行先按 `estimate_text_width(&score_str, 16.0)` 计算实际分数宽度，右对齐起点为 `rect.x + rect.width - 20.0 - score_w`（替换硬编码 `8.0 * 字符数`）。
  - 名字/名次列从 `rect.x + 16.0` 开始，可用宽度 `W = score_x - 12.0 - name_x`（12px 最小间距）；整串 `format!("{}. {}", rank, name)` 的 16px 估算不超过 `W` 时原样绘制。
  - 超长时**先预算省略号**：从 `W` 中减去 `estimate_text_width("…", 16.0)` 得前缀预算，再按 16px 估算逐字截取能放进前缀预算的 UTF-8 前缀，最后拼接 `…`，保证最终整串宽度 `<= W`（不截半个字符）。
  - 不修改 `RenderCmd::Text` 增加裁剪矩形，也不改渲染后端。
- **测试方式**：断言渲染命令的**文本内容**与宽度估算，不靠 `at.x` 判断溢出：
  - 姓名框文本的 16px 估算宽度 `<= 320`；
  - 总榜名字文本（含末尾 `…`）的 16px 估算宽度 `+ 12 <= score_x - name_x`；
  - 覆盖纯中文、中英混排、超长名字出现 `…` 三种情况；总榜分数宽度按实际分数字符串估算校验右对齐。

### 3.6 文档同步清单

- `docs/03_FEATURE_SPEC.md`
  - 状态表（83-94）第 91 行同时更新两列，不能只改离开条件：
    - “允许动作”：结束提示的确定按钮/Enter/Space，以及全局退出与全屏；注明模态期间屏蔽菜单和 F4。
    - “离开条件”：保留“开始新局”，注明确认结束提示并走完进榜/总榜流程后**自动开始新局**（含未进榜）。
  - 第 250 行：左侧记录分改为“榜单最高分”（删除“`国王` 那条”）。
  - 第 155-159 行规格保留：`king_record` 仅作比例尺基数、新局切换。
- `docs/11_SCREENSHOT_OBSERVATIONS.md`
  - **第 109-176 行是对原作截图/静态分析的事实观察，保持原文不改**（原作结束弹窗只有 OK、姓名框只有确定）。如需消除歧义，只可在该段末尾加一句“标题栏 X、Esc 放弃上榜等属于本重实现自绘弹窗扩展，不是原作按钮/行为”，不得把重设计写进观察表或与“只有 OK”冲突。
  - 重实现行为只写入“交互动画与对话框”实现段（361-370 行）：补充结束弹窗 X 等同确定、`NameEntry` 组合态守卫与 Esc/X 行为；第 369 行改为所有结束路径（未进榜、进榜、X/Esc/Enter）确认/关闭后自动新局。
  - 第 402 行（修改清单第 11 项）：补充“进榜确定 → 总榜 → 确认/关闭后自动新局（未进榜则确认后直接新局）”。
  - 第 417 行（第 23 项，名字输入）与第 421 行（第 27 项，排行榜确定）：按新规则同步；明确标明这些是重实现扩展行为。
  - 第 427 行：同步为“左侧=榜单最高分；破纪录过程中不变；新局按新纪录重算”，与 433-434 一致。
- `docs/temp/WINDOWS_DEV_CHECKLIST.md`：BB-G14/G15 补充结束后的自动新局与进榜确认规则。
- 代码注释：`ack_game_over`、`offer_name_entry`、`set_game_over`、`dismiss_overlay`、`overlay_click`、`game_over_dialog` 文案/注释。

---

## 4. 分步编码方案

> 每步保持可编译并更新对应测试；不改规则/计分/RNG。涉及公共 API 的步骤须全局搜索所有 crate（含 `tools` benchers 与测试目标）。

### Step 1：状态与输入骨架（含 repeat，一次到位）

文件：`core/src/input.rs`、`app/src/main.rs`、`app/src/game.rs`

1. `InputEvent::KeyPressed` 增加 `repeat: bool`；`main.rs` 传 `event.repeat`；全局更新模式匹配与测试构造点（默认 `false`）。
2. `main.rs::translate_key` 增加 `KeyCode::NumpadEnter => Key::Enter`。
3. `game.rs`：
   - `Overlay` 增加 `GameOverNotice`、`EndScoreboard`；`overlay` 字段改私有；删除 `game_over`、`game_over_ack` 字段；增加 `scores_dirty` 与 `take_score_dirty`；
   - `is_game_over()` 由 `overlay` 派生；
   - 实现 `enter_game_over_notice()`、`confirm_end_notice()`；`apply_move_result` 的 959 行分支改调 `enter_game_over_notice()`；
   - `start_new_game()` 完整清理（`menu.close()`、`effects.clear()`、名字/IME/动画/选中/悬停等）；
   - 重写 `handle_event` 按键顺序：全局退出 → `repeat` 过滤 → 非空 overlay 分支 → 菜单 → 加速键 → 命令 → 棋盘；`NameEntry` 分支先做组合态守卫（`ime_start` 非空时仅 Esc 清组合，其余物理键消费返回；为空时才分派 Enter/Esc/编辑键）；
   - 重写 `overlay_click` 处理新变体、普通 `Scoreboard` 与 `EndScoreboard`、`NameEntry` 分支；`NameEntry` 在 `ime_start` 非空时点击 OK 仅消费，X 仍放弃并新局，`field` 点击只清选择态；
   - `dismiss_overlay` 改私有仅处理普通 overlay；删除 `menu_key` 中不再可达的 overlay Esc 分支；
   - `run_command` 入口与 `start_new_game` 关闭菜单；
   - `offer_name_entry`/`ack_game_over`/`accept_name`/`set_game_over` 按 3.1 契约实现，其中 `set_game_over(false)` 直接转调 `start_new_game()`；
   - `frame` 合并为单次 scrim + 按 `overlay` 匹配；`hover_commands`/`update_hover` 使用 `overlay != None`；`click_at` 加 `overlay != None` 防御检查。
4. 新增 `game_over_rects(layout)`，`game_over_dialog` 与命中共用；更新文案（提示即将开始新一局/与行为一致）。

### Step 2：记录分、比例尺与现有测试语义

文件：`app/src/game.rs`、`tools/src/bin/rowline-shot.rs`

1. `best_score()` 基于已保证降序的 `scores` 取首项；`king_score()` 直接返回 `best_score()`。
2. `start_new_game()` 按 3.2 的固定顺序先判断/记录 `record_from` 再同步 `king_record = best_score()`；仅记录增大时设置 `ScaleReset`。
3. `accept_name()` 不重算 `king_record`，写行成功置 `scores_dirty`；重复调用由 overlay 检查拦截。
4. `clear_scores()` 重置默认表、同步 `king_record`、清 `reset_anim`、`finish_figure_animation()`、置脏。
5. 分数转换加 `max(0)`/`try_from` 保护。
6. 更新测试：
   - `a_losing_score...` → 通过 `handle_event` 确认后断言自动新局全部状态；
   - `acknowledging_the_leaderboard_starts_a_new_round`、`the_score_is_only_inserted_when_the_game_is_over`、`the_name_entry_starts_with_the_originals_default_name` 改为走 `handle_event`/新 API，姓名接受后期望 `Overlay::EndScoreboard`；
   - `a_new_record_drops_both_figures_then_raises_the_king` 先设 160 分并在旧比例尺贴齐高度，再经 `offer_name_entry`→`accept_name` 写榜，最后 `start_new_game`；不得用 `load_save` 预置。
7. `rowline-shot::Scenario::AfterRecord` 先写榜再 `start_new_game`；`Scenario::GameOver` 仍可用 `set_game_over(true)`。

### Step 3：输入、IME 与文本布局

文件：`app/src/game.rs`（必要时 `theme` 仅作常量引用，不改渲染后端）

1. 抽取作用于传入目标字符串的纯插入/宽度判断助手（如 `append_name_char(&mut String, char)` + 预算判断），改造 `name_key`（增加 `modifiers` 参数）、`TextInput` 组合/编辑分支；`load_save` 对每条记录用局部 `String` 调用同一助手，不触碰 `self.name_input`。
2. `key_char(key, modifiers)` 按 3.3 实现；不扩展 `Key` 枚举，不做剪贴板。
3. 组合态守卫：`ime_start` 非空时仅 Esc 清 `ime_start`，其余物理键与点击 OK 不提交/不编辑；`ime_start` 提交先回退 UTF-8 边界再截断，保留全部非控制字符（含 ASCII）；保留 `TextInput` 外层三分支（无组合态独立 ASCII 仍忽略）。
4. 所有路径清理 `ime_start`；`name_key` 直接测试补 `Modifiers::default()`。
5. 总榜分数宽度改为 16px 估算；名字列超长时先从可用宽度扣除 `…` 宽度，再裁前缀并拼接，保证最终整串不超宽；姓名框文本保证 ≤320px。

### Step 4：存档/加载/保存/`resumed`

文件：`storage/src/lib.rs`、`app/src/game.rs`、`app/src/main.rs`

1. `TextFormat::decode` 仅校验语法与版本 1..=`SAVE_VERSION`，不加行数/名字/换行限制；保留现有版本 1 往返与转义测试，新增版本 0/未来版本拒绝测试。
2. `Game::load_save` 按 3.4 清洗、排序、截断（每条记录用局部 `String` 与共享纯助手截断，不修改 `self.name_input`）、默认名替换、丢弃 0 分行、空表回默认、同步 `king_record` 与人物高度、清脏标记。
3. `about_to_wait` 检查 `take_score_dirty()` 后调用现有 `store_save`；保留 GPU/headless 正常退出保存；不碰 `Resized`/`Moved`；不改 `FileSystem` trait/原子写。
4. `resumed` 首行增加 `if self.window.is_some() { return; }`。

### Step 5：文档、测试与验证

1. 按 3.6 更新文档与注释。
2. 补齐第 5 节全部测试。
3. 在具备 MSVC 链接器的环境中按第 6 节固定命令验证。
4. 离线渲染冒烟（非提交基线）：运行 `rowline-shot` 生成 `gameover`、`nameentry`、`scoreboard`、`afterrecord` 四个场景 PNG 到临时目录/`build/`，确认生成成功并人工核对无文字重叠；不要求提交 `build/`（`.gitignore:21`）。

---

## 5. 测试清单（验收用例）

> 完整流程测试统一经 `handle_event` 发送真实 `KeyPressed`/`MousePressed`；`name_key`/`overlay_click` 只保留局部纯单测。测试中不直接给 `overlay` 字段赋值（模块外不可见，模块内也不得依赖该写法）。

1. **主根因真实入口**：
   - 在测试模块内将棋盘 81 格全部置非零，构造 `MoveResult { status: Some(MoveStatus::Moved), group: vec![], .. }` 直接调用 `apply_move_result`；
   - 断言 `overlay == Overlay::GameOverNotice`、`is_game_over()`、`phase == Phase::GameOver`、`frame` 输出含结束弹窗标题/按钮文本。
2. **非进榜自动新局（0 分 / 榜满低于末行）**：
   - 分别用 `GameOverNotice` 的 OK 点击、标题栏 X 点击、Enter、Space 四种确认方式（各自独立实例）；
   - 断言返回：`overlay == None`、`!is_game_over()`、`phase == Phase::Ready`、棋盘恰好 5 颗球、`engine.score() == 0`、选中/悬停/路径为空、`ime_start` 为空、`menu.is_closed()`、`name_input == "挑战者"`；六个 `Option` 动画字段 `clear_anim` / `win_anim` / `move_anim` / `select_anim` / `record_anim` / `reset_anim` **均为 `None`**（不要断言 `is_animating()` 为假：非新纪录新局仍会平滑回落上一局人物高度）。
   - 另：对 `set_game_over(true)` 状态调用 `set_game_over(false)`，同样断言 5 颗新球、分数归零、非结束态（验证不变量 3 无旁路）。
3. **进榜完整矩阵**：
   - 构造可进榜分数，真实走完 `GameOverNotice` → `NameEntry`：
     - `ime_start` 为空时 Enter 与点击 OK：写榜一次进入 `EndScoreboard`，`accept_name` 再次调用不新增行；
     - Esc（`ime_start` 为空）与点击 X：`scores` 不变，直接新局；
     - `ime_start` 非空时 Esc：仍在 `NameEntry`，仅清 `ime_start`；
   - `EndScoreboard` 分别用 OK、Enter、Esc、X 关闭 → 均自动新局；Clear 点击 → 停留 `EndScoreboard` 且榜单回到 `default_table`、`king_record`/HUD 同步、无 `reset_anim`，再 OK 自动新局。
4. **普通总榜/其他模态隔离**：
   - 对局中经菜单/H 打开普通 `Scoreboard`：OK、Enter、Esc、X 只关闭，`engine`/`phase`/棋盘不变；Clear 仅清榜。
   - About/Help/Statistics：Esc/按钮/外部点击关闭；Enter 忽略。
   - 在 `GameOverNotice` / 普通 `Scoreboard` / `EndScoreboard` / About / Help / Statistics 下：F4/F5/F1/F10/Alt+F/O 被消费且不改变底层状态/菜单不可见；H 也被忽略且不打开普通 `Scoreboard`、不改引擎状态；Alt+F9 仍立即 `quit_requested() == true`。
   - 在 `NameEntry` 且 `ime_start` 为空（非组合态）下：可打印字符 H 只按文本输入写入 `name_input`，不改变 `overlay`、棋盘或引擎，也不打开总榜；F4/F5/F1/F10/Alt+F/O 忽略并消费；Alt+F9 仍立即退出。组合态下 H 被吞的断言见第 7 条。
5. **结束态点击/悬停隔离与不变量**：
   - `GameOverNotice` 点击标题/空白/棋盘/菜单栏不确认不穿透；仅 `game_over_rects().ok` 与 X 命中。
   - 任何结束态点击棋盘不改变 `selected`/`phase`，`frame` 无悬停环。
   - 断言不变量：`is_game_over()` 为真时 `overlay` 必须为 `GameOverNotice | NameEntry | EndScoreboard`。
6. **记录分/比例尺一致性**：
   - F4 中断对局（本局分 > 记录）：`scores` 不变、`king_score()` 不变、`reset_anim.is_none()`。
   - 进榜接受姓名后：`king_score()` 已为新最高分；`king_record` 仍为旧值，直到 `start_new_game` 才切换并存在 `ScaleReset`（3901 测试按“设 160 分并在旧尺度贴齐 → 写榜 → 开新局”更新，不使用 `load_save` 预置）。
   - 清榜：`scores == default_table()`、`king_score() == king_record == 100`、高度贴齐、无 `reset_anim`。
   - 取消姓名后 F4：不产生幽灵记录。
7. **输入/IME/repeat/宽度**：
   - 纯键盘：Notice Enter → NameEntry Enter（输入后）→ EndScoreboard Enter → 自动新局；NumpadEnter 同 Enter。
   - Shift 字母大写与数字上档符号输入；Ctrl/Alt/Logo 组合不产生字符。
   - 长按 repeat：`KeyPressed { repeat: true }` 不触发开新局/确认/重复字符。
   - **组合态守卫**：在 `NameEntry` 先发送非空 `ImePreedit`，再经 `handle_event` 依次发送 Enter、Backspace、字母键并点击 OK；每步后断言仍在 `NameEntry`、`scores` 未变、`name_input` 未被删改、未进入 `EndScoreboard`。随后发送中文 `TextInput` 提交，断言正确上屏且 `ime_start` 清空；再按 Enter 才正常入榜一次并进入 `EndScoreboard`。另测组合态 Esc 只清 `ime_start`（第二次 Esc 才放弃新局），组合态点击 X 放弃并新局。
   - `ime_start` 提交包含 ASCII 的混合文本不丢字符；无组合态独立 ASCII `TextInput` 仍被忽略（保留现有 `ime_text_is_appended_to_the_name_entry` 断言）；取消组合后重开姓名框无残留截断；各关闭路径清 `ime_start`。
   - 长度限制：汉字/英数/混排在 24 字符与 320px 双重上限内；`load_save` 超长中文名截断至 ≤320px 且 UTF-8 完整。
   - 渲染断言：姓名框 `RenderCmd::Text` 文本 16px 估算 ≤320；总榜名字文本（含末尾 `…`）16px 估算 + 12 ≤ 分数 `at.x` - 名字 `at.x`；覆盖纯中文、混排、超长名出现 `…`（验证省略号宽度已预扣、最终整串不超宽）、分数按实际宽度右对齐。
8. **存档**：
   - 解码器：版本 1 往返成功；版本 0 与 `SAVE_VERSION + 1` 被拒；缺头/坏转义/坏数字被拒；含换行转义的名字往返保留（解码层不清洗）。
   - `load_save`：输入 20 行乱序、含 0 分空行、超长中文名、带控制字符/空名的正分行；断言行数 ≤16、降序、正分保留、0 分剔除、空名替换默认名、控制字符剔除、名字宽度受限、空输入恢复默认表；清洗后 `king_record == best_score()`、人物高度贴齐、`scores_dirty == false`，且加载前后 `self.name_input` 未被污染（验证记录截断使用局部 `String`/纯助手）。
   - 脏标记：`accept_name` 写行后 `take_score_dirty()` 首次 true、再次 false；`clear_scores` 置 true；`load_save` 清 false。
9. **工具与回归**：
   - `rowline-shot` 能编译并通过四场景渲染冒烟（见第 6 节）。
   - 规则、RNG、计分、布局、存储既有测试全部保持通过（除本方案明确调整的界面/记录语义测试）。

---

## 6. 验证命令与完成定义（DoD）

### 6.1 固定验证环境与命令

在已加载 MSVC 构建环境（确保 MSVC `link.exe` 位于 PATH 首位，避免解析到 Git/MSYS 的 GNU `link.exe`）的 PowerShell 中，进入 `rust/` 目录，依次执行：

```powershell
cargo fmt --all -- --check
cargo check --workspace --all-targets
cargo test --release --workspace --all-features
```

- `cargo test --release --workspace --all-features` 与 `tools/win/verify.ps1:258-269` 的 Rust 门禁一致；`--all-targets` 覆盖默认测试不编译的工具二进制。
- 如另跑 `verify.ps1` 全套（包含 C/Python 差分与黑盒检查），其 Rust 部分以上述命令为准；不再使用含糊的“PowerShell 自检/9 项”作为本任务唯一验收。

### 6.2 截图/渲染冒烟

- 运行 `rowline-shot` 输出 `gameover`、`nameentry`、`scoreboard`、`afterrecord` 四个场景 PNG（输出到临时目录或 `build/`），确认命令成功、文件生成、人工核对无文字重叠。
- 不在版本库中提交/更新 `build/` 下的图片基线（仓库无受控截图基线，`.gitignore:21` 忽略 `build/`）。

### 6.3 DoD

- [x] 不引入第二个平行结束状态源；仅以私有 `Overlay` 表达模态；`is_game_over()` 与三个结束变体严格对应。
- [x] 所有结束分支（未进榜、进榜姓名框/总榜的 OK/Enter/Esc/X/Clear、鼠标/键盘、`set_game_over(false)`）行为符合 2.2 矩阵，自动新局且不产生幽灵记录。
- [x] `best_score`/`king_record` 按 3.2 分离并保持比例尺动画；`clear_scores`/`load_save`/`start_new_game` 同步正确。
- [x] 模态期间快捷键/菜单/棋盘不穿透；Alt+F9 全局退出在先；F11 与 Game 确认解耦。
- [x] 输入/IME/repeat/组合态守卫/宽度与渲染按要求实现：组合态仅 Esc 清组合、其余物理键与点击 OK 不提交；物理键、IME 提交、`load_save` 共用同一作用于传入目标字符串的纯插入/宽度助手（`load_save` 使用局部 `String`，不污染 `self.name_input`）；总榜省略号先预扣宽度再裁前缀。
- [x] 解码器仅做语法/版本校验；`load_save` 集中清洗；脏标记仅在 `about_to_wait` 与正常退出触发保存；`resumed` 提前返回。
- [x] 第 5 节新增/调整测试全部通过；第 6.1 节三条命令全绿；第 6.2 节四场景渲染成功。
- [x] 第 3.6 节文档与注释同步完成。

---

## 7. 风险与注意事项

1. **公开方法语义**：`offer_name_entry` 现在会进入结束流程（`phase = GameOver`、`is_game_over() == true`）；`accept_name` 仅允许在 `NameEntry` 下执行一次。所有旧测试与工具调用须按新契约更新，不能保留“独立姓名框可绕过结束态写榜”的后门。
2. **记录分测试/文档旧口径**：`king_record` 不再是 HUD 记录分；旧测试 3901 与 `rowline-shot::AfterRecord` 必须改为“先设分并在旧尺度贴齐 → 写榜 → 开新局”，不可用 `load_save` 预置新纪录；同时修正文档 03 第 91、250 行与文档 11 第 427 行。文档 11 第 109-176 行的原作观察保持不动，重实现行为只写入 361-370、402、417、421 行，避免篡改原作证据或自相矛盾。
3. **IME 组合态与平台时序**：`NameEntry` 必须在所有路由前保留物理键守卫：`ime_start` 非空时只有 Esc 清组合，Enter/Backspace/字母/点击 OK 一律不提交、不编辑；否则会提前写榜或丢字。另 Windows/部分 Linux 输入法在取消组合时可能先派空 preedit 再派 Esc，导致清空 `ime_start` 后 Esc 被当作放弃姓名框。方案接受这一平台差异并记录风险，不额外引入复杂 IME 状态机；测试覆盖“组合中 Enter/Backspace/字母/OK 被吞”“组合 Esc 只取消组合”“X 放弃新局”和“正常提交后再 Enter 入榜”。
4. **键盘字符上限**：不扩展 `Key` 枚举意味着 `-_.` 等符号无法输入；这是输入事件的表达范围限制，不是本次重构缺陷。若后续需要，应统一在 `InputEvent` 增加逻辑文本/字符并重审 IME 去重。
5. **保存取舍**：只在入榜/清榜后下一帧与正常退出保存，未解决进程崩溃前的窗口几何/未落盘瞬间丢失；原子写留待单独改造 `FileSystem` 时处理。
6. **主循环 `resumed`**：以 `window.is_some()` 提前返回依赖 `self.window` 仅在成功创建后赋值；首次失败重试路径需保持该赋值顺序。
7. **存档版本**：保留版本 1..=`SAVE_VERSION`（当前 3）可读；若未来增加字段需升版本并保持旧版可读，不在本期改动。
8. **测试环境**：当前环境可能因 PATH 中链接器顺序导致 `cargo test` 链接失败；验收必须在 MSVC 环境执行，不应以链接失败判定测试通过。

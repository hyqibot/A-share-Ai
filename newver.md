版本更新日志 - 2026-12-18,版本:v2.11
1、买卖信息改为只显示本轮：
    # 买卖信息（只显示本轮：按成交时间 >= 本轮起始时刻过滤 trade_history）
        cutoff_at = getattr(self, '_round_start_at', None)
        cutoff = cutoff_at.isoformat() if isinstance(cutoff_at, datetime) else ''

2、腾讯元器停止运营，修改腾讯-幻银bot为通用模型，指向deepseek格式
    #"yuanqi": "/agent/chat/completions"
    "yuanqi": "/chat/completions"

    elif self.model_type == "yuanqi":
        #return await self._call_yuanqi(prompt, system_prompt)
        return await self._call_deepseek(prompt, system_prompt) #腾讯元器关停，改为deepseek格式

版本更新日志 - 2026-11-08,版本:v2.10

1、_execute_signal 的 SELL 以及execute_direct_trade 里 SELL 分支里添加 ：模型账持仓扣除当天买入冻结（T+1 不可卖）

        if signal.action == "SELL":
            # 模型账持仓扣除当天买入冻结（T+1 不可卖），只对可卖部分计算意图 V
            today_frozen = self.today_buy_frozen.get(self._normalize_stock_code(signal.symbol) or signal.symbol, 0)
            sellable_position = max(0, current_position - today_frozen)
            amount = self.risk_manager.calculate_sell_amount(sellable_position) 
            #amount = self.risk_manager.calculate_sell_amount(current_position)

2、只点停止不点X关闭窗口重启，会导致上一轮的用户交互等待循环daemon进程残留，造成两个用户交互进程同时运行。解决方法：每次重启都关闭窗口再重新启动，或改下面代码：

    #解决：点停止后重启接续，旧daemon 线程阻塞在 interaction_event.wait(timeout=remaining_time)循环持续，会用旧循环的start_time导致额外新增轮次交易，两个 daemon 线程并行继续。
        ev = getattr(self, '_current_interaction_event', None)   # ← 新增
        if ev:                                                    # ← 新增
            ev.set()                                              # ← 新增
			
版本更新日志 - 2026-10-08,版本:v2.03

# 策略自进化修复

> 范围：仅 `D:\alphahyqi\ai_trading_engine.py` 一个文件；数据库表结构未改动、`logs/trades.db` 未触碰；纯本地修改，未上传任何仓库/云端。
> 行号均为 **2026-10-07 23:00 修改完成后的当前版本** 行号，后续再改代码会漂移，以函数名为准。

## 目录

1. 背景 / 问题概述
2. 修复清单
   - 2.1 第 1 步：胜率 / 盈亏统计
   - 2.2 第 2 步：策略回顾 JSON 契约收紧 + 校验
   - 2.3 第 4 步：学习结论注入两条主决策路径
   - 2.4 收尾 ①：develop_investment_philosophy 合并写入
   - 2.5 收尾 ②：哲学阶段不再把原则写进 style_evolution.reason
   - 2.6 收尾 ③：learning_insight 持久化并回灌
   - 2.7 第 3 步（已跳过）：清洗 persona_data 历史脏值
3. 持久化说明
4. 回滚 / 备份
5. 生效方式与验证
6. 未完成 / 已知局限

版本更新日志 - 2026-09-17，版本: v1.23-v2.02
1、1.23版：新增日级收益图
2、1.26版：新增历史收益接续
3、2.00版：新增启停全接续
4、2.01版：新增模型调用失败转备用模型
5、2.02版：启动时读持仓并缓存，模型卖出校对真实持仓再委托；模型卖出按模型意愿V记账，S扣减缓存；出现「股票余额不足，不允许卖空」时，会按意图 V 销模型账，可卖缓存按 S 扣减，避免下一轮再拿S去卖空

版本更新日志 - 2026-07-12，版本: v1.22
1. 热加载 user_config.json
每次 call_model() 前：检查 user_config.json 的 mtime，有变更则重载
每轮交易开始时：_sync_runtime_config_from_file() 同步模型配置和 TRADING_CONFIG
修改 api_key、model、base_url 等后无需重启，下一轮或下一次调用即生效
2. 超时自动切换备用模型
触发条件：TimeoutError、连接超时、连接错误等
失败时：本轮剩余调用临时切到 「幻银超i」，并立即重试当前请求
下一轮交易开始：ModelFallbackManager.on_trading_cycle_start() 自动恢复原模型
修改的文件
文件	改动
config_manager.py
reload_config_if_changed()、get_model_config_by_name()
model_client.py
ModelFallbackManager、热重载、call_model 备用切换
ai_trading_engine.py
注册客户端、每轮重置 fallback、同步配置

举例：运行时你会看到的日志

♻️ 检测到 user_config.json 变更，已热重载配置
⚠️ 模型 Doubao 本轮交易将临时切换为备用模型 幻银超i
🔁 模型 Doubao 调用失败，立即使用备用模型 幻银超i 重试
♻️ 第 N 轮交易开始，恢复模型: Doubao


版本更新日志 - 2026-06-18，版本: v1.21
1、卖出应全仓清仓（与回测一致），修正为卖出全部持仓，不再按手数向下取整。
问题 ：SELL 被「调整交易金额」导致卖不出
结论：是的，卖出不应走「可用现金×单轮上限」逻辑。

根因链路：

calculate_capital_per_trade() 对 BUY/SELL 一视同仁，把金额压到 available_cash × 0.5
你的日志：128951.99 → 7315.97，再除以 225.82 并取整到 200 股一手 → 0 股
卖出本来不需要占用现金，却被当成「买入资金」去封顶
已改：

新增 risk_manager.calculate_sell_amount()：按当前持仓全部卖出（与回测一致）
ai_trading_engine.py 两处执行路径（模型信号 + 手动交易）均已分支：BUY 走资金风控，SELL 走持仓
下次同类 SELL 日志会变成类似：

📤 Doubao 卖出 603186: 持仓 xxx 股，卖出 xxx 股
而不会再出现 调整交易金额以避免过度使用资金。

2：钉钉入站无响应，出站仍正常
入站 Stream（WebSocket）与出站 REST 是两条通道，Stream 断线后之前没有可靠重连。

出站通知：send_message() + access token → HTTP，所以交易通知一直正常
入站指令：Stream 长连接；connect() 若异常退出，_running 仍为 True，但已无 listener → 收不到消息、也没有 Received message 日志

已改：

文件	改动
dingtalk/client.py
外层重连循环；断开时关闭 websocket；日志 Stream 已断开，10s 后重连...
dingtalk/channel.py
_maintain_stream() 监督任务
trading_ui.py
每 30s 检查 Stream 任务，意外退出则重启
README.md
补充 Stream 重连说明 + 买卖执行规则

重启程序后，若再断线，日志里应能看到重连提示，无需整程序重启。
重启后私聊发 /status；若曾复现「收不到消息」，观察是否出现 Stream 已断开...重连 并恢复收消息



版本更新日志 - 2026-03-10，版本: v1.20

1、周六日暂停后周一交易需要等待timeout_seconds，解决方法：
if self.trading_cycle > 0 and datetime.now().time() >= time(9, 26)::  # 不是第一轮才需要处理用户交互，添加条件and datetime.now().time() > time(9, 26)让周一9：25分直接自动进入交易而不卡在self._get_user_interaction中等待超时，timeout_seconds = self.trading_config.get('ui_interaction_timeout', getattr(self, 'ui_interaction_timeout', 300))  # 用户可配置的超时（默认5分钟）

2、周六周日直接休眠到周一早上9点
if enable_trading_hours_check and not (is_weekday and (in_morning or in_afternoon)):
    # 控制日志输出频率：每天只输出一次非交易时段日志
    today = now.strftime('%Y-%m-%d')
    if not hasattr(self, '_last_non_trading_log_date') or self._last_non_trading_log_date != today:
        logger.info("🕒 非交易时段（工作日 9:25-11:30, 13:00-15:00），仅刷新数据，不执行交易")
        self._last_non_trading_log_date = today    

    # 在非交易时段，仅刷新性能摘要，然后跳过交易执行
    perf_summary = self.get_performance_summary()   
    
    # 判断是否为周末（周六或周日）
    weekday = now.weekday()  # Monday=0, Sunday=6
    is_weekend = weekday >= 5  # 5=周六, 6=周日

    if is_weekend:
        # 计算到下周一9点的秒数
        from datetime import datetime, timedelta
        
        # 计算距离下周一的天数
        days_until_monday = (7 - weekday) % 7
        if days_until_monday == 0:  # 如果是周日，weekday=6，7-6=1天到周一
            days_until_monday = 1
        elif days_until_monday == 2:  # 如果是周六，weekday=5，7-5=2天到周一
            days_until_monday = 2
            
        # 获取下周一早上9点的时间
        next_monday = now + timedelta(days=days_until_monday)
        next_target = datetime(next_monday.year, next_monday.month, next_monday.day, 9, 0, 0)
        
        # 计算需要休眠的秒数
        sleep_seconds = (next_target - now).total_seconds()
            
        logger.info(f"周末非交易时段，将休眠到下周一9点（{next_target.strftime('%Y-%m-%d %H:%M')}），共 {sleep_seconds/3600:.2f} 小时")
        time.sleep(sleep_seconds)
    else:
        # 工作日非交易时段，使用正常的交易间隔
        sleep_time = self.trading_config.get('trading_interval', 119)
        time.sleep(sleep_time)
                    
    continue  # 跳过后续的交易执行逻辑
    
3、A股交易开始时间统一为每天的9：25分，因为开盘价和现价9：25分才能获取

4、接入钉钉频道，通过钉钉同时指挥四大ai，一句话让ai帮你毫秒完成股票买卖
 **智能聊天（多模型）**：发送 `@模型名 你的问题`，机器人会调用对应大模型回复（只聊天不下单）。
  - 示例：`@幻银超i 今天市场怎么看？`、`@deepseek 解释一下市盈率`
- **AI 解析交易**：发送 `@iClaw 你的自然语言交易意图`，机器人会调用你文本中提到的模型瞬间完成交易
  - 示例：`@iClaw 用幻银超i模型买入002961 1000股，价格26.9`

5、接入远程桌面程序执行能力
- **远程启动本地应用**：发送 `/runapp <应用别名或内置名称>`，由主程序在本机尝试启动白名单中的桌面应用。
   - 别名通过 `user_config.json` 的 `APP_LAUNCH_CONFIG.aliases` 配置，例如 `"mytrader": "C:\\Users\\you\\Desktop\\MyTrader\\MyTrader.exe"`
   - 对于 `notepad`、`calc` 等规范化程序，可直接 `/runapp notepad` 使用（也可通过 `builtin_allow` 扩展）

6、预留skills接口，可接入更多能力
   至此，本项目已经完全具备openclaw的全方位干活能力，特别在交易能力方面，独树一帜。

7、将法定节假日做成json列表，添加到交易时段检查中进行排除，并重置本更新中第二部的逻辑“休眠到周一早上”为“休眠到重新开市日早上9：25分”



版本更新日志 - 2026-01-18，版本: v1.10

整整一个周末，团队都在加班优化我们的Alpha-HYQi，大家加油。

1、修改两个数据文件的优先读取目录
   实时行情数据代码文件 stock_codes.conf 优先从exe运行目录读取，便于随时更新，如读取失败从原路径读取。
   财务数据文件financial_data.json也是优先从exe运行目录下的stock_data读取，便于更新，如读取失败从exe解压的临时目录下的stock_data读取。
2、修正实时运行中stock_codes.conf读取偶发失败的问题，不再每次引用时读取，改为初始化时全局设置。
3、收益率和资产重置
   之前版本每次重启交易后，不读取历史性能数据（只有持仓审视读取了历史持仓数据），导致重启后资产和收益率都会重置为初始值，现修改每次重启后读取数据库中的历史性能数据，以维持资产和收益率的连续性（web页面和UI页面的性能数据曲线，暂不显示历史收益率，只从重启时点显示，但会显示“连续化”后的数据，之前版本显示的是完全重置后的新数据）。如需完全重置，可删除log文件夹下的所有文件。
4、UI页面部分按钮重命名，比如“生成股票池”改成“下载股票列表”，下载并生成全市场的股票名单。
5、exe文件减少体积，程序初始化时需要加载大量数据，启动时需要数十秒时间，减重以适当提速。


版本更新日志 - 2025-12-28，版本: v1.09

1、可实时变更自定义票池
    用法：可将通达信预警或其他方式生成的通达信票池（比如用代码生成的量化票池或舆情热点）  实时喂给ai
    # 检测通达信源文件的修改时间，而不是生成的JSON文件
    current_mtime = os.path.getmtime(block_file_path)
    last_mtime = self.trading_config.get('_custom_stock_pool_mtime', None)
    # 转换为可读时间（UTC）
    cdt = datetime.fromtimestamp(current_mtime)
    ldt = datetime.fromtimestamp(last_mtime) if last_mtime is not None else 'None'

    if last_mtime is None or current_mtime > last_mtime:
        file_updated = True
        logger.info(f"📁 检测到通达信自选股文件已更新，将重新生成自定义股票池 (修改时间: {ldt} -> {cdt})")

2、修复bug，用户交互超时自动进入下一轮跨到非交易日，导致周六调用ai
   每轮交易结束，接受用户交互结束后重新检查交易时段
    if enable_trading_hours_check and not (is_weekday and (in_morning or in_afternoon)):
        logger.info(f"📅 用户交互结束后检测到非交易时段，跳过交易: {now.strftime('%Y-%m-%d %H:%M:%S')} 星期{now.weekday()+1}")
        perf_summary = self.get_performance_summary()
        #time.sleep(self.trading_config.get('trading_interval', 119))
        continue  # 跳过后续的交易执行逻辑

3、软件服务商 编码重置，早前的所有版本失效，如需继续参加内测，请发邮件索取新版


版本更新日志 - 2025-12-18，版本: v1.0821

1、Web页面收益曲线不随股价变化的根本原因
在 ai_trading_engine.py 的 get_performance_summary() 方法中，收益率计算错误：
'收益率%': round((perf.total_profit / perf.initial_capital) * 100, 2)
这里使用的是 perf.total_profit，这是历史交易累计利润，只在每次实际买卖交易时更新，不会随着股价实时波动而变化。
正确的计算方式：
# 计算实时总资产 = 可用现金 + 实时持仓市值（持仓管理已实现，只是web页面没有同步）
total_assets = self.portfolio_manager.calculate_total_assets(perf.available_cash, holdings_value)

# 计算实时收益率 = (当前总资产 - 初始资金) / 初始资金 * 100%
real_time_profit = total_assets - perf.initial_capital
real_time_return_pct = round((real_time_profit / perf.initial_capital) * 100, 2)

2、注释掉#logger.info("🕒 非交易时段（工作日 9:25-11:30, 13:00-15:00），仅刷新数据，不执行交易")
避免非交易时段频繁过度输出

3、取消胜率指标的计算及显示，因为胜率容易误导，大师一般是低胜率高收益，韭菜才喜欢高胜率

4、除了web页面实时显示收益曲线外，每交易日的10:00和14:00输出一次实时估值日志          
            now = datetime.now()
            is_trading_day = now.weekday() < 5  # 周一到周五
            is_key_time = now.hour in [10, 14] and now.minute == 0

            if is_trading_day and is_key_time:
                if not hasattr(self, f'_valuation_logged_{model_name}') or time.time() - getattr(self, f'_valuation_logged_{model_name}', 0) > 3600:  # 1小时间隔
                    logger.info(f"💰 {model_name} 实时估值 - 总资产:{total_assets:.2f}, 持仓市值:{holdings_value:.2f}, 可用现金:{perf.available_cash:.2f}, 实时收益率:{real_time_return_pct:.2f}%, 持仓品种数:{len(positions_detail)}")
                    setattr(self, f'_valuation_logged_{model_name}', time.time())

5、完善持仓审视逻辑
    新的持仓审视数据逻辑 (第2206-2235行)：
    收集所有买入交易：遍历完整交易历史，收集每只股票的所有买入记录
    第一次买入时间：按时间戳排序，取最早的买入时间
    加权平均买入价格：(每笔买入价格 × 买入数量) / 总买入数量
    准确的时间记录：反映真实的首次建仓时间，用于T+1规则判断

    现在当AI进行持仓审视时，会收到明确的T+1规则提醒：
    双重保障：除了代码层面的T+1过滤（当天买入的股票不会进入审视列表），AI在提示词层面也会收到明确提醒
    规则强化：确保AI即使在决策过程中也会考虑交易规则的约束
    合规性：进一步降低违反交易规则的风险

6、允许日内多次交易、高频交易
    可以缩短每轮间隔的时间，实现日内多次交易、高频交易。
	
7、修复UI页面生成股票池时tdqm找不到输出流的问题（exe版本短期内无需使用生成股票池功能，全市场股票池文件已经打包在rar中）


# 版本更新日志 - 2025-11-27，**版本**: v1.081  

1、直接交易功能
已添加到 ai_trading_engine.py（execute_direct_trade 方法）
功能：
绕过 AI 分析和信号筛选
直接执行买卖指令
支持指定数量或使用默认仓位比例
支持指定价格或使用当前市价
自动应用涨跌停限制和滑点调整
自动记录到交易历史和数据库
实时显示执行结果
友好的错误提示
所有功能已集成到UI中，可在"直接交易"标签页使用。

2. 批量直接交易 (execute_batch_direct_trades)
位置：ai_trading_engine.py
功能：一次提交多个交易指令
特性：
批量执行多个交易
自动延迟（每笔交易间隔0.1秒）
返回每笔交易的执行结果

3. 条件交易 (execute_conditional_trade)
位置：ai_trading_engine.py
功能：支持价格和时间条件
价格条件：
高于指定价格
低于指定价格
价格区间
时间条件：
指定开始/结束时间
指定工作日（周一到周五）

4. UI集成
新标签页："直接交易"
包含三个功能区域：
单笔直接交易
选择模型、输入股票代码
选择买入/卖出
可选填写数量和价格
一键执行
批量直接交易
多行文本输入框
格式：模型名,股票代码,动作,数量(可选),价格(可选)
示例：DeepSeek,000001,BUY,100
条件交易
设置价格条件（无/高于/低于/区间）
设置时间条件（开始时间/结束时间/工作日）
自动检测条件，满足后执行
5. 使用示例
批量交易输入格式：
DeepSeek,000001,BUY,100Doubao,600000,SELL,200,10.50qwen,000002,BUY
条件交易示例：
价格条件：当000001价格高于10.00时买入
时间条件：仅在交易时间（9:15-15:00）执行
工作日：仅周一到周五



# 版本更新日志 - 2025-11-24，**版本**: v1.08（首次稳定版）

温馨提示：

1、启动方法很简单：傻瓜式，无需python基础 下载Releases安装包，解压，将user_config.json.example重命名为user_config.json，填写参数 需要用到的参数有几类：1）真实交易账户的安装路径、账号，可接入专业交易api（另询官邮），兼容各大券商的QMT和同花顺交易；2）自选股票池通达信本地路径；3）deepseek等大模型api-key；4）licence：hyqibot 填好参数保存，右键以管理员身份运行解压好的exe文件，图形界面上点击启动交易即可。

2\使用前请先下载所有A股的3年1期财务数据（使用exe程序的UI界面），下载所有a股的通达信历史日线数据（使用你本地的通达信），实时行情数据实时加载无需下载。

3\如您设置的交易端参数是同花顺，并且使用的是远程服务器的话，断开远程桌面连接必须使用软件包中的bat文件，否则会影响下单。

4\**输入多条反馈命令的方法：**

如果需要在交互控制的输入命令框中输入多条反馈命令，可以分次输入，每输入完一条命令后按回车键提交。例如：

```
feedback deepseek 加油，我看好你
[按回车键提交]
feedback 幻银超i 不要选上一轮选择过的品种，不允许再选000559
[按回车键提交]
```

系统会依次处理每条命令。

结束输入后，用户可以输入"continue"或直接按回车来明确表示继续下一轮交易。

- `pause [分钟数]` - 暂停指定分钟数再继续
- `exit` - 退出交易系统

----------------------------------------------------------------

## 📋 V1.02版更新概览

本次更新主要包含五个方面的改进：
1. **财务数据下载稳定性优化** - 修复批量下载卡住和提前结束的问题
2. **AI风格进化持久化方案** - 实现风格进化数据的数据库持久化存储
3. **超时控制机制增强** - 添加任务级别的超时控制，防止程序卡死
4. **持仓记录恢复功能** - 系统重启后自动从数据库恢复持仓和资金状态
5. **投资风格系统完善** - 新增投资风格定义模块，支持30种投资风格类型

---

## 🔧 详细更新内容

### 1. 财务数据下载稳定性优化

#### 1.1 修复循环提前退出问题

**文件**: `tools/generate_financial_data.py`

**问题描述**:
- `as_completed` 循环设置了 `timeout=120` 参数
- 在处理5450只股票时，如果120秒内没有新任务完成，循环会提前退出
- 导致只处理了200只股票就结束，剩余5250只股票未处理

**解决方案**:
- 移除了 `as_completed(future_to_code, timeout=120)` 中的超时参数
- 改为 `as_completed(future_to_code)` 等待所有任务完成
- 确保所有股票都能被处理完成

**代码变更**:
```python
# 修改前
for future in as_completed(future_to_code, timeout=120):

# 修改后
for future in as_completed(future_to_code):
```

---

#### 1.2 添加任务级超时控制

**文件**: `tools/generate_financial_data.py`

**问题描述**:
- `download_and_process_stock` 函数中的超时检查是在函数执行后进行的
- 如果 `_get_financial_indicators_cached` 内部调用东方财富接口时网络请求卡住（没有设置超时），函数会一直阻塞
- `as_completed` 循环会一直等待所有任务完成，导致程序卡住不动

**解决方案**:
- 在 `as_completed` 循环中对 `future.result(timeout=180)` 添加超时参数
- 真正实现超时控制：即使任务卡住，也会在180秒后超时并跳过
- 捕获 `FuturesTimeoutError`，记录超时并继续处理下一个任务

**代码变更**:
```python
# 新增导入
from concurrent.futures import TimeoutError as FuturesTimeoutError

# 修改循环处理逻辑
task_timeout = 180  # 每个任务最多180秒
for future in as_completed(future_to_code):
    completed_count += 1
    code = future_to_code.get(future, '未知')
    try:
        # 对future.result()添加超时，真正实现超时控制
        code, simplified_data = future.result(timeout=task_timeout)
        # ... 处理逻辑
    except FuturesTimeoutError:
        print(f"⏱️ {code} 处理超时（>{task_timeout}秒），跳过")
        failed_count += 1
        future.cancel()  # 尝试取消任务
```

**效果**:
- 即使某些股票的数据获取卡住，程序也会在180秒后跳过并继续处理
- 确保循环能正常结束，输出最终统计信息
- 避免程序无限期等待

---

### 2. AI风格进化持久化方案

#### 2.1 数据库表结构扩展

**文件**: `data_persistence.py`

**新增表结构**:

1. **风格进化历史表** (`style_evolution`):
```sql
CREATE TABLE IF NOT EXISTS style_evolution (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp TEXT NOT NULL,
    model_name TEXT NOT NULL,
    trading_cycle INTEGER NOT NULL,
    from_style TEXT NOT NULL,
    to_style TEXT NOT NULL,
    reason TEXT,
    created_at TEXT NOT NULL
)
```

2. **AI人格数据表** (`persona_data`):
```sql
CREATE TABLE IF NOT EXISTS persona_data (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    model_name TEXT NOT NULL UNIQUE,
    current_style TEXT NOT NULL,
    style_confidence REAL DEFAULT 0.0,
    risk_tolerance TEXT DEFAULT 'medium',
    performance_by_style TEXT,
    strategy_preferences TEXT,
    market_views TEXT,
    updated_at TEXT NOT NULL
)
```

**新增索引**:
- `idx_style_timestamp` - 优化按时间查询
- `idx_style_model` - 优化按模型查询
- `idx_style_cycle` - 优化按交易周期查询

---

#### 2.2 新增保存方法

**文件**: `data_persistence.py`

**方法1**: `save_style_evolution()`
- 保存风格进化记录到数据库
- 参数：`model_name`, `trading_cycle`, `from_style`, `to_style`, `reason`
- 自动记录时间戳和进化原因（JSON格式）

**方法2**: `save_persona_data()`
- 保存AI人格数据到数据库（当前风格、风险偏好、表现统计等）
- 参数：`model_name`, `persona_data` (字典)
- 使用 `INSERT OR REPLACE` 确保每个模型只有一条记录
- 自动将复杂数据（字典、列表）转换为JSON字符串存储

**代码示例**:
```python
def save_style_evolution(self, model_name: str, trading_cycle: int, 
                        from_style: str, to_style: str, reason: List[str] = None):
    """保存风格进化数据到数据库"""
    # ... 实现细节

def save_persona_data(self, model_name: str, persona_data: Dict):
    """保存AI人格数据到数据库"""
    # ... 实现细节
```

---

#### 2.3 新增加载方法

**文件**: `data_persistence.py`

**方法1**: `load_style_evolution()`
- 从数据库加载风格进化历史
- 参数：`model_name`, `limit=100`（最多加载100条记录）
- 按交易周期降序排列，返回最新的进化记录

**方法2**: `load_persona_data()`
- 从数据库加载AI人格数据
- 参数：`model_name`
- 自动将JSON字符串还原为字典/列表格式
- 如果不存在则返回 `None`

**代码示例**:
```python
def load_style_evolution(self, model_name: str, limit: int = 100) -> List[Dict]:
    """从数据库加载风格进化历史"""
    # ... 实现细节

def load_persona_data(self, model_name: str) -> Optional[Dict]:
    """从数据库加载AI人格数据"""
    # ... 实现细节
```

---

#### 2.4 集成到交易引擎

**文件**: `ai_trading_engine.py`

**变更1**: 风格进化时自动保存

在 `review_and_evolve_strategies()` 方法中：
- 当风格发生变化时，自动调用 `save_style_evolution()` 保存进化记录
- 每次策略回顾完成后，自动调用 `save_persona_data()` 保存当前人格状态
- 确保风格进化历史完整记录

**代码变更**:
```python
if new_style != old_style:
    persona.current_style = new_style
    evolution_record = {
        'cycle': self.trading_cycle,
        'from_style': old_style,
        'to_style': new_style,
        'reason': evolution_data.get("key_learnings", [])
    }
    perf.style_evolution.append(evolution_record)
    
    # 保存风格进化数据到数据库
    if self.data_persistence:
        self.data_persistence.save_style_evolution(
            model_name=model_name,
            trading_cycle=self.trading_cycle,
            from_style=old_style,
            to_style=new_style,
            reason=evolution_data.get("key_learnings", [])
        )

# 保存AI人格数据到数据库
if self.data_persistence:
    persona_data = {
        'current_style': persona.current_style,
        'style_confidence': persona.style_confidence,
        'risk_tolerance': persona.risk_tolerance,
        # ... 其他字段
    }
    self.data_persistence.save_persona_data(model_name, persona_data)
```

**变更2**: 启动时自动加载历史数据

新增 `_load_style_evolution_history()` 方法：
- 在 `__init__()` 中调用，程序启动时自动执行
- 加载每个模型的历史风格进化记录到 `ModelPerformance.style_evolution`
- 恢复每个模型的AI人格状态（当前风格、风险偏好等）
- 输出加载日志，显示恢复的状态信息

**代码示例**:
```python
def _load_style_evolution_history(self):
    """从数据库加载历史风格进化数据"""
    if not self.data_persistence:
        return
    
    for model_name in self.valid_models:
        # 加载AI人格数据
        persona_data = self.data_persistence.load_persona_data(model_name)
        if persona_data:
            persona.current_style = persona_data.get('current_style')
            persona.risk_tolerance = persona_data.get('risk_tolerance')
            # ... 恢复其他字段
        
        # 加载风格进化历史
        evolution_history = self.data_persistence.load_style_evolution(model_name)
        if evolution_history:
            perf.style_evolution = evolution_history
```

---

### 3. 持仓记录恢复功能

#### 3.1 功能概述

**文件**: `ai_trading_engine.py`

**方法**: `_load_positions_from_database()`

**调用位置**: `AStockAITrader.__init__()` (第506行)

系统停止再重启后，能够自动从数据库读取之前的交易记录，计算并恢复每个模型的持仓和可用资金状态。

#### 3.2 核心实现

**位置**: `ai_trading_engine.py:555-646`

**实现步骤**:

1. **初始化数据查询管理器**
   - 使用 `DataQuery` 类从数据库查询交易记录
   - 设置默认手续费率 `0.001` (0.1%)

2. **遍历所有有效模型**
   - 对每个模型单独恢复持仓状态
   - 如果模型没有交易记录，使用初始值

3. **获取交易历史记录**
   - 从数据库查询指定模型的所有交易记录（最多10000条）
   - 如果没有交易记录，跳过该模型

4. **从交易记录计算持仓和资金**
   - **买入操作** (`BUY`):
     - 计算成本：`价格 × 数量 × (1 + 手续费率)`
     - 累计买入成本
     - 增加持仓数量
   - **卖出操作** (`SELL`):
     - 计算收益：`价格 × 数量 × (1 - 手续费率)`
     - 累计卖出收益
     - 减少持仓数量（使用 `max(0, ...)` 确保不为负数）

5. **过滤并计算最终状态**
   - 过滤掉数量为0的持仓
   - 计算可用资金：`初始资金 - 买入成本 + 卖出收益`
   - 确保可用资金不为负数

6. **更新 ModelPerformance 对象**
   - `current_positions`: 当前持仓
   - `available_cash`: 可用资金
   - `buy_counts`: 买入数量统计
   - `sell_counts`: 卖出数量统计
   - `total_trades`: 交易次数

7. **输出详细日志**
   - 显示持仓数量、持仓股票、可用资金
   - 显示初始资金、投入成本、回收收益、交易次数

**代码示例**:
```python
def _load_positions_from_database(self):
    """从数据库加载持仓和可用资金（如果存在交易记录）"""
    try:
        from data_query import DataQuery
        data_query = DataQuery()
        fee_rate = 0.001
        
        for model_name in self.valid_models:
            if model_name not in self.performance:
                continue
            
            perf = self.performance[model_name]
            trades = data_query.get_trade_history(model_name=model_name, limit=10000)
            
            if not trades:
                continue
            
            # 从交易记录计算持仓和可用资金
            current_positions = {}
            total_buy_cost = 0.0
            total_sell_proceed = 0.0
            
            for trade in trades:
                symbol = trade['symbol']
                action = trade['action']
                amount = trade.get('amount') or 0
                price = trade.get('price') or 0.0
                trade_fee_rate = trade.get('fee_rate') or fee_rate
                
                if action == 'BUY':
                    trade_cost = price * amount * (1 + trade_fee_rate)
                    total_buy_cost += trade_cost
                    current_positions[symbol] = current_positions.get(symbol, 0) + amount
                elif action == 'SELL':
                    trade_proceed = price * amount * (1 - trade_fee_rate)
                    total_sell_proceed += trade_proceed
                    current_positions[symbol] = max(0, current_positions.get(symbol, 0) - amount)
            
            # 过滤空持仓
            current_positions = {k: v for k, v in current_positions.items() if v > 0}
            
            # 计算可用资金
            available_cash = perf.initial_capital - total_buy_cost + total_sell_proceed
            available_cash = max(0.0, round(available_cash, 2))
            
            # 更新 ModelPerformance 对象
            perf.current_positions = current_positions
            perf.available_cash = available_cash
            perf.total_trades = len(trades)
            
            logger.info(f"📊 {model_name} 从数据库加载持仓成功:")
            # ... 详细日志输出
            
    except Exception as e:
        logger.warning(f"从数据库加载持仓失败: {e}，将使用初始持仓和资金")
```

#### 3.3 功能特性

**自动恢复**:
- ✅ 程序启动时自动执行
- ✅ 无需手动干预
- ✅ 自动计算持仓和资金状态

**精确计算**:
- ✅ 考虑手续费（买入：1+费率，卖出：1-费率）
- ✅ 从交易记录逐条计算，确保准确性
- ✅ 处理边界情况（持仓不为负数，资金不为负数）

**完整性**:
- ✅ 恢复持仓（`current_positions`）
- ✅ 恢复可用资金（`available_cash`）
- ✅ 恢复买入/卖出统计（`buy_counts`, `sell_counts`）
- ✅ 恢复交易次数（`total_trades`）

**日志记录**:
- ✅ 详细输出恢复的持仓信息
- ✅ 显示可用资金、初始资金、投入成本、回收收益
- ✅ 异常时输出警告日志

#### 3.4 使用示例

**启动日志示例**:
```
✅ 数据持久化模块已初始化
📊 幻银超i 从数据库加载持仓成功:
   持仓数量: 3 只
   持仓股票: ['000001', '600000', '000002']
     000001: 100 股
     600000: 200 股
     000002: 150 股
   可用资金: 87500.50 元
   初始资金: 100000.00 元
   已投入成本: 25000.30 元
   已回收收益: 12500.80 元
   交易次数: 15 次
```

#### 3.5 数据流程

```
程序启动
  ↓
初始化 DataPersistence
  ↓
调用 _load_positions_from_database()
  ↓
对每个模型：
  ├─ 查询交易历史记录（最多10000条）
  ├─ 遍历每条记录
  │   ├─ BUY: 累计买入成本，增加持仓
  │   └─ SELL: 累计卖出收益，减少持仓
  ├─ 过滤空持仓
  ├─ 计算可用资金
  └─ 更新 ModelPerformance 对象
  ↓
输出详细日志
  ↓
继续其他初始化步骤
```

#### 3.6 注意事项

1. **手续费计算**:
   - 默认手续费率：`0.001` (0.1%)
   - 可以从交易记录中读取实际的 `fee_rate`
   - 买入成本：`价格 × 数量 × (1 + 手续费率)`
   - 卖出收益：`价格 × 数量 × (1 - 手续费率)`

2. **交易记录顺序**:
   - 数据库查询按时间倒序（`ORDER BY timestamp DESC`）
   - 计算时无论顺序如何，结果都是正确的（因为只是累加）

3. **边界处理**:
   - 持仓数量：使用 `max(0, ...)` 确保不为负数
   - 可用资金：使用 `max(0.0, ...)` 确保不为负数
   - 过滤空持仓：只保留数量 > 0 的持仓

4. **异常处理**:
   - 如果加载失败，使用初始值（初始资金，空持仓）
   - 不会影响程序启动

5. **性能考虑**:
   - 每个模型最多加载10000条交易记录
   - 计算过程是线性的，时间复杂度：O(n)

#### 3.7 相关代码位置

- **主实现**: `ai_trading_engine.py:555-646`
- **调用位置**: `ai_trading_engine.py:506`
- **数据查询**: `data_query.py:25-82`
- **数据保存**: `data_persistence.py:134-168`
- **数据库表**: `data_persistence.py:34-50`

---

## ✨ 功能特性

### 1. 自动持久化
- ✅ 风格进化时自动保存到数据库
- ✅ 策略回顾完成后自动更新人格数据
- ✅ 无需手动干预，完全自动化

### 2. 自动恢复
- ✅ 程序重启后自动加载历史数据
- ✅ 恢复AI人格状态（风格、风险偏好等）
- ✅ 恢复风格进化历史记录
- ✅ 恢复持仓和资金状态（从交易记录计算）

### 3. 数据完整性
- ✅ 保存完整的进化记录（周期、从风格、到风格、原因）
- ✅ 保存完整的人格数据（风格、置信度、风险偏好、表现统计等）
- ✅ 支持JSON格式存储复杂数据结构

### 4. 性能优化
- ✅ 添加数据库索引，优化查询性能
- ✅ 支持按模型、时间、周期查询
- ✅ 限制加载数量，避免内存溢出

---

## 🐛 问题修复

### 修复1: 财务数据下载只处理200只股票就结束
- **问题**: 循环提前退出，剩余股票未处理
- **原因**: `as_completed` 设置了120秒超时
- **解决**: 移除超时参数，等待所有任务完成
- **影响**: 确保所有股票都能被处理

### 修复2: 财务数据下载卡住不动
- **问题**: 某些股票数据获取卡住，程序无限等待
- **原因**: 网络请求没有设置超时，函数一直阻塞
- **解决**: 在 `future.result()` 中添加180秒超时控制
- **影响**: 即使任务卡住也能正常继续，程序能正常结束

---

## 📝 使用说明

### 1. 财务数据下载

**正常下载（全量）**:
```powershell
python -m tools.generate_financial_data
```

**测试模式（只下载2只股票）**:
```powershell
$env:TEST_MODE='true'
python -m tools.generate_financial_data
```

**退出测试模式**:
```powershell
$env:TEST_MODE='false'
python -m tools.generate_financial_data
```

### 2. AI风格进化持久化

**自动功能**:
- 风格进化时自动保存，无需手动操作
- 程序启动时自动加载历史数据
- 数据存储在 `logs/trades.db` 数据库中

**查看风格进化历史**:
```python
from data_persistence import DataPersistence

dp = DataPersistence()
# 加载指定模型的风格进化历史
history = dp.load_style_evolution('模型名称', limit=100)
for record in history:
    print(f"周期 {record['cycle']}: {record['from_style']} -> {record['to_style']}")

# 加载指定模型的AI人格数据
persona = dp.load_persona_data('模型名称')
if persona:
    print(f"当前风格: {persona['current_style']}")
    print(f"风险偏好: {persona['risk_tolerance']}")
```

---

## 🔄 数据库迁移

如果是从旧版本升级，数据库会自动创建新表：
- `style_evolution` - 风格进化历史表
- `persona_data` - AI人格数据表

**无需手动迁移**，程序首次运行时会自动创建这些表。

---

## ⚠️ 注意事项

1. **超时时间**: 每个财务数据下载任务最多等待180秒，超时会被跳过
2. **数据持久化**: 风格进化数据保存在 `logs/trades.db`，请确保该目录有写权限
3. **数据库路径**: 在打包环境中，数据库路径会使用exe所在目录的 `logs/trades.db`
4. **历史数据加载**: 程序启动时会加载所有模型的风格进化历史，如果数据量很大可能会稍微影响启动速度

---

## 📊 性能影响

- **财务数据下载**: 增加了任务级超时控制，防止卡死，对正常下载速度无影响
- **风格进化持久化**: 数据库操作是异步的，对交易流程性能影响极小
- **启动速度**: 加载历史风格数据会增加少量启动时间（通常<1秒）

---

## 5. 投资风格系统完善

#### 5.1 新增投资风格定义模块

**文件**: `investment_styles.py`

**功能概述**:
- 统一管理所有可用的投资风格类型
- 为AI提供清晰的风格选项列表
- 支持风格分类和描述

**核心数据结构**:

1. **投资风格字典** (`INVESTMENT_STYLES`):
   - 包含30种投资风格及其详细描述
   - 每个风格都有清晰的说明

2. **风格分类** (`STYLE_CATEGORIES`):
   - 将风格按类型分类（10个分类）
   - 方便AI理解和选择

**风格统计**:
- 总风格数：30种
- 总分类数：10类

#### 5.2 投资风格分类详情

**1. 量化类（3种）**:
- `quantitative` - 量化投资
- `algorithmic` - 算法交易
- `statistical_arbitrage` - 统计套利

**2. 价值类（3种）**:
- `value` - 价值投资
- `deep_value` - 深度价值
- `dividend` - 股息投资

**3. 成长类（3种）**:
- `growth` - 成长投资
- `aggressive_growth` - 激进成长
- `quality_growth` - 优质成长

**4. 趋势类（3种）**:
- `momentum` - 动量投资
- `trend_following` - 趋势跟踪
- `breakout` - 突破交易

**5. 套利类（3种）**:
- `arbitrage` - 套利投资
- `pairs_trading` - 配对交易
- `event_driven` - 事件驱动

**6. 技术分析类（3种）**:
- `technical` - 技术分析
- `swing_trading` - 波段交易
- `scalping` - 高频交易

**7. 基本面类（3种）**:
- `fundamental` - 基本面分析
- `sector_rotation` - 行业轮动
- `macro` - 宏观投资

**8. 混合类（4种）**:
- `balanced` - 平衡型
- `multi_strategy` - 多策略
- `hybrid` - 混合型
- `adaptive_investor` - 自适应投资者

**9. 博弈类（4种）** ✨ 新增:
- `speculative_trading` - 投机交易 - 聚焦短期价格波动，通过预判市场情绪与资金流向获利
- `contrarian_investing` - 逆向投资 - 博弈市场共识偏差，在大众悲观/乐观时反向布局（如抄底、逃顶）
- `sector_rotation_game` - 行业轮动博弈 - 预判政策导向、资金轮动节奏，切换布局高景气或低估行业
- `volatility_trading` - 波动率博弈 - 不赌价格方向，仅通过预判市场波动率升降（如VIX指数波动）获利

**10. 探索类（1种）**:
- `exploratory` - 探索型

#### 5.3 集成到AI提示词系统

**文件**: `ai_trading_engine.py`

**变更1**: 导入风格模块
```python
from investment_styles import INVESTMENT_STYLES, format_styles_for_prompt, get_style_description
```

**变更2**: 在提示词中显示风格选项

在 `_get_self_discovery_philosophy_prompt()` 方法中：
- 自动在提示词中显示所有可用的投资风格类型
- AI可以根据自己的特质选择合适的风格
- 风格描述帮助AI理解每种风格的特点

**变更3**: 在选股提示词中加入风格说明

在 `_get_self_discovery_selection_prompt()` 方法中：
- 显示风格分类和描述
- 帮助AI根据风格选择合适的选股逻辑

**代码示例**:
```python
可选的投资风格类型：
{format_styles_for_prompt()}

请以JSON格式返回，所有内容必须使用中文：
{{
    "current_philosophy": "你的投资哲学描述",
    "investment_style": "从上述风格中选择一个，或自定义风格名称",
    "risk_tolerance": "低/中/高",
    ...
}}
```

#### 5.4 工具函数

**提供以下工具函数**:

1. **`get_style_description(style: str)`** - 获取风格描述
2. **`get_all_styles()`** - 获取所有风格列表
3. **`get_styles_by_category()`** - 按分类获取风格
4. **`format_styles_for_prompt()`** - 格式化风格列表用于提示词

#### 5.5 添加新风格的方法

**步骤**:
1. 在 `INVESTMENT_STYLES` 字典中添加新风格：
   ```python
   "your_new_style": "风格描述 - 详细说明该风格的特点",
   ```

2. 在 `STYLE_CATEGORIES` 中归类：
   ```python
   "你的分类": ["your_new_style", ...],
   ```

3. 系统会自动识别并在提示词中显示新风格

#### 5.6 使用示例

**在配置文件中设置初始风格**:
```python
{
    'name': '模型名',
    'initial_persona': 'speculative_trading',  # 使用投机交易风格
    # ... 其他配置 ...
}
```

**在代码中获取风格描述**:
```python
from investment_styles import get_style_description

desc = get_style_description('quantitative')
# 返回: "量化投资 - 基于数学模型和统计分析的量化策略"
```

---

## 🎯 后续计划

1. 考虑添加风格进化历史可视化界面
2. 考虑添加风格进化数据分析功能
3. 考虑优化数据库查询性能（如果数据量很大）
4. 考虑添加风格进化数据的导出功能
5. 考虑添加风格性能统计和分析功能

---

## 📅 更新日期

**2025-11-22**

---

## 👥 贡献者

- 修复财务数据下载问题
- 实现AI风格进化持久化方案
- 添加超时控制机制
- 实现持仓记录恢复功能

---

## 📄 相关文件

- `tools/generate_financial_data.py` - 财务数据下载脚本
- `data_persistence.py` - 数据持久化模块
- `ai_trading_engine.py` - AI交易引擎主文件
- `data_query.py` - 数据查询模块（用于查询交易记录）
- `investment_styles.py` - 投资风格定义模块 ✨ 新增

---




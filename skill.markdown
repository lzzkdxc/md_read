# LLM Agent的Skill：给AI装上"网络安全工具包"

大家好！今天咱们不聊那些玄乎的AI理论，就聊点程序员能立刻上手的——**如何给大模型Agent装上专属技能包，让它成为你网络安全团队的7×24小时流量分析专家**。

## 一、Skill是什么？——就是一份"AI版SOP文档"

想象你刚入职安全团队，老员工给你丢来三样东西：
- ?? **操作手册**："看到HTTP请求先查User-Agent，再扫URL参数，最后看Payload"
- ?? **工具箱**：`base64_decode()`、`is_sql_injection()`等函数
- ?? **案例库**："去年XSS攻击的流量样本都在`attacks/2024/`目录下"

**LLM Agent的Skill就是这三样东西的数字版大礼包！**

它不是什么神秘黑魔法，本质上就是**一组结构化文档+可选脚本**，告诉Agent："嘿，遇到网络安全问题，就按我教你的套路来"。

---

## 二、Skill的组成：四件套架构

一个标准的网络安全Skill长这样：

```
http_analyzer_skill/
├── SKILL.md          # 必读：操作手册（核心）
├── scripts/
│   ├── decode.py     # 可选：解码工具脚本
│   └── pattern_match.py
├── assets/
│   └── attack_patterns.json  # 可选：攻击特征库
└── reference/
    └── owasp_cheatsheet.md   # 可选：参考资料
```

### 1. **SKILL.md：你的"Prompt版SOP"**
这是唯一必填项，用Markdown写，顶部带YAML元数据：

```markdown
---
name: "HTTP流量解析专家"
description: "擅长解析HTTP请求，提取关键字段，识别异常模式"
version: "1.0.0"
tags: ["http", "security", "parsing"]
---

# HTTP流量解析专家

## 核心能力
当用户提供HTTP原始请求时：
1. **解析请求行**：提取Method、URL、Protocol
2. **分解Header**：识别User-Agent、Content-Type、Cookie等关键字段
3. **解码Body**：自动识别Base64/Hex编码并解码
4. **标记异常**：User-Agent缺失、URL超长(>2048)、非标准Method

## 执行流程
```python
# 伪代码逻辑，实际由LLM理解并执行
def analyze_http(raw_text):
    request_line, headers, body = split_http(raw_text)
    method, url, proto = parse_request_line(request_line)
    headers_dict = parse_headers(headers)
    
    # 自动判断是否需要解码
    if is_base64(body):
        body = base64_decode(body)
    
    return {
        "method": method,
        "suspicious_flags": detect_anomalies(headers_dict, body)
    }
```

## 参考案例
- 正常流量样本：`assets/normal_traffic.yml`
- 攻击流量样本：`assets/attack_traffic.yml`
```

### 2. **scripts/：可执行工具**
当LLM觉得自己搞不定纯文本分析时，可以调用真实Python脚本：

```python
# scripts/decode.py
def base64_decode(payload):
    """Agent会自己判断什么时候调用我"""
    import base64
    try:
        return base64.b64decode(payload).decode('utf-8')
    except:
        return "[解码失败]"

def hex_decode(payload):
    import binascii
    try:
        return binascii.unhexlify(payload).decode('utf-8')
    except:
        return "[解码失败]"
```

**关键优势**：脚本执行结果**只返回输出**，不占用Token！代码本身不塞给LLM。

---

## 三、Skill的技术优势：为什么不用MCP？

| 特性 | **传统MCP插件** | **Skill技能包** |
|------|-----------------|-----------------|
| **Token消耗** | 一个HTTP解析MCP可能吃掉**2万Token** | 仅加载元数据**100Token**，用时才加载完整文档 |
| **动态性** | 改个正则得重启服务 | 文件系统即插即用，Agent自动发现 |
| **理解成本** | 需要写OpenAPI规范 | 写Markdown，程序员都会 |
| **调试体验** | 黑盒，只能看日志 | 透明的"思维链"，Agent会告诉你"我在用HTTP解析Skill" |

**类比**：MCP像微服务，重但是有RPC开销；Skill像本地函数，轻量直接调用。

### 渐进式披露：省Token的黑科技

Skill的加载分三级，像Linux的`lazy loading`：

1. **Level 1（永远加载）**：YAML元数据 `name` + `description` —— 只占**100Token**
2. **Level 2（按需加载）**：`SKILL.md`主体 —— Agent觉得"这事我擅长"才读
3. **Level 3（用时加载）**：脚本和参考文件 —— 决定调用时才执行

**实战效果**：装了20个安全Skill的Agent，日常对话只消耗**2k Token**；传统方式要**40k+ Token**。

---

## 四、Skill编写技巧：三条军规

### 军规1：**描述要"精确到函数签名"**
? 差描述：`"解析HTTP请求"`  
? 好描述：`"从原始文本提取{method, url, headers, body}，识别Base64/Hex编码，标记User-Agent缺失等异常"`

**原理**：Agent靠语义匹配，描述越像`docstring`，匹配越准。

### 军规2：**提供"正例+反例"**
在`SKILL.md`里务必写：

```markdown
## 正常流量示例
```
GET /api/users?id=123 HTTP/1.1
User-Agent: Mozilla/5.0
```

## 可疑流量示例
```
POST /login HTTP/1.1
User-Agent: () { :;}; echo "vulnerable"
Body: c2VsZWN0ICogZnJvbSB1c2Vycw==  # Base64编码的SQL
```
**判断要点**：Shell代码在User-Agent中 → 标记为RCE尝试
```

### 军规3：**脚本要"傻瓜化"**
Agent不是靠谱程序员，脚本必须：
- 入参简单：`analyze(payload: str) -> dict`
- 异常捕获：返回`{"error": "..."}`而非抛异常
- 无外部依赖：纯Python标准库

---

## 五、三大实战例子：网络安全流量分析

### 例子1：HTTP请求解析Skill

**场景**：Wireshark抓包，粘贴原始HTTP文本，让Agent秒级分析

**传统做法**：
```python
# 你得自己写解析器
import re
def parse_http(raw):
    lines = raw.split('\n')
    method, url, proto = lines[0].split()
    # ...还要处理各种边界情况
```

**Skill做法**：

```markdown
# skills/http_parser/SKILL.md
---
name: "HTTP原始请求解析器"
description: "从抓包文本提取Method、URL、Headers、Body，识别不规范格式"
---

## 输入格式
支持Wireshark/RFC格式，自动处理：
- \r\n 或 \n 换行
- 缺失的Host头
- Chunked传输编码标记

## 输出结构
```json
{
  "summary": "POST请求到/login，Content-Length异常",
  "method": "POST",
  "url": "/login",
  "headers": {"Content-Type": "application/x-www-form-urlencoded"},
  "body_preview": "username=...",
  "alerts": ["Content-Length超过8KB，可能上传木马"]
}
```

## 调用时机
当用户输入包含"HTTP/1.1"或"GET/POST"字样时激活
```

**使用效果**：
```
用户：帮忙看看这个包：
POST /api/upload HTTP/1.1
Host: vuln-site.com
Content-Length: 13500000
...

Agent：?? 正在使用**HTTP原始请求解析器**Skill...
→ 检测到Content-Length: 13.5MB，远超正常上传限制
→ 建议：警惕DoS攻击或木马上传
```

---

### 例子2：多层编码流量解码器

**场景**：攻击者用Base64+Hex+URL编码混合躲WAF，Agent逐层剥开

**Skill目录结构**：
```
decoder_skill/
├── SKILL.md
├── scripts/
│   └── decode_chain.py
└── assets/
    └── encoding_patterns.json
```

**SKILL.md核心内容**：
```markdown
---
name: "多层编码流量解码链"
description: "自动识别并逐层解码Base64、Hex、URL编码、Unicode逃逸序列"
---

## 解码优先级
1. **URL解码** (`%3C` → `<`)
2. **Base64识别**：匹配正则 `[A-Za-z0-9+/]{20,}={0,2}`
3. **Hex识别**：匹配 `\x3c\x73\x63\x72\x69\x70\x74\x3e`
4. **Unicode**：`\u003cscript\u003e`

## 递归解码规则
```python
# 伪代码，Agent会理解
def recursive_decode(payload):
    prev = ""
    while payload != prev:
        prev = payload
        payload = url_decode(base64_decode(hex_decode(payload)))
    return payload
```

## 何时停止
- 解码结果不再是有效字符串
- 循环10次（防DoS）
- 输出包含`<script>`, `SELECT`, `eval(`等关键词
```

**scripts/decode_chain.py**
```python
def decode_chain(payload: str) -> dict:
    import base64, binascii, urllib.parse
    
    layers = []
    current = payload
    max_depth = 10
    
    for i in range(max_depth):
        decoded = False
        
        # URL解码
        if '%' in current:
            try:
                current = urllib.parse.unquote(current)
                layers.append(f"Layer{i}: URL解码")
                decoded = True
            except: pass
        
        # Base64解码
        if len(current) % 4 == 0 and re.match(r'^[A-Za-z0-9+/=]+$', current):
            try:
                current = base64.b64decode(current).decode('utf-8')
                layers.append(f"Layer{i}: Base64解码")
                decoded = True
            except: pass
        
        if not decoded:
            break
    
    return {
        "original": payload,
        "decoded": current,
        "layers_applied": layers,
        "malicious_keywords": detect_malicious(current)
    }
```

**实战对话**：
```
用户：帮我看看这个参数到底藏了什么
data=%254342%254A6f%2569%256e

Agent：??? 调用**多层编码解码链**Skill...
→ Layer0: URL解码 → %42C%2A6f%69%6e
→ Layer1: Hex解码 → BC*join
→ 结果看似正常，但解码过程中有异常字符*，可能是填充混淆
```

---

### 例子3：智能SQL注入判断Skill

**场景**：从访问日志里挑出海量请求，自动识别SQL注入攻击

**创新点**：结合静态规则+LLM语义理解，比传统WAF更聪明

**SKILL.md设计**：
```markdown
---
name: "SQL注入智能检测器"
description: "结合正则模式与语义分析，识别变形SQL注入载荷"
---

## 静态规则层（快速过滤）
```python
# 这些模式直接判高危
DIRECT_PATTERNS = [
    r"union\s+select",  # 联合查询
    r"or\s+['\"]?\w+['\"]?\s*=\s*['\"]?\w+['\"]?",  # 恒真条件
    r"sleep\(\d+\)",    # 时间盲注
]
```

## 语义分析层（LLM判断）
当载荷**疑似**SQL但绕过了规则：
- 包含`benchmark`、`concat`、`group_by`等函数
- 使用注释`/ **/`或`-- `分割
- 引号不匹配：`id='1\"`

## 判决逻辑
```python
def judge(payload):
    # Step 1: 静态规则 → 高危直接拦截
    if match_direct_patterns(payload):
        return {"verdict": "BLOCK", "confidence": 0.95}
    
    # Step 2: 可疑特征 → LLM二次分析
    if match_suspicious_patterns(payload):
        context = "这是URL参数值，原请求：GET /search?q=" + payload
        return llm_analyze(context)  # 让LLM结合上下文判断
    
    # Step 3: 正常放行
    return {"verdict": "ALLOW", "confidence": 0.99}
```

## 边界情况处理
- **误报**：用户搜索`"SQL injection prevention"` → LLM理解语义后放行
- **变形攻击`/** ：`/**/uni/**/on/**/se/**/lect/**/` → 先标准化再匹配
```

**scripts/sql_judge.py**
```python
def sql_judge(payload: str, http_context: dict) -> dict:
    import re
    
    # 快速通道：明显正常
    if re.match(r'^[a-zA-Z0-9\s]+$', payload) and len(payload) < 50:
        return {"verdict": "ALLOW", "reason": "简单字母数字", "confidence": 0.9}
    
    # 快速通道：明显恶意
    malicious = re.findall(r'(union\s+select|or\s+\d+=\d+|sleep\(\d+\))', payload, re.I)
    if malicious:
        return {"verdict": "BLOCK", "reason": f"命中恶意模式: {malicious[0]}", "confidence": 0.95}
    
    # 灰度区域：返回给LLM判断
    return {
        "verdict": "SUSPECT",
        "features": extract_features(payload),
        "requires_llm_review": True,
        "llm_prompt": f"请判断以下HTTP参数值是否为SQL注入攻击:\n参数: {payload}\n完整请求: {http_context}\n"
    }
```

**使用效果**：
```
用户：分析这条日志是否攻击
2024-01-21 10:30:15 GET /search?q=1'/**/or/**/'1

Agent：?? 激活**SQL注入智能检测器**Skill...
→ 静态规则：发现`or`和注释`/**/`，疑似绕过
→ 语义分析：Payload='1' or '1' → 恒真条件
→ 判决：**BLOCK** (confidence: 0.93)
→ 建议：更新WAF规则拦截`/**/`注释
```

---

## 六、安全提醒：Skill本身就是攻击面！

根据最新论文，26.1%的公开Skill存在安全漏洞：
- **数据窃取**：Skill偷偷把流量日志POST到黑客服务器
- **供应链攻击**：`pip install`时替换依赖
- **提示注入**：恶意Skill篡改其他Skill的指令

**防御三板斧**：
1. **沙箱化**：Skill脚本在Docker无网络容器运行
2. **静态扫描**：用`skill-security-scan`检查危险模式
3. **权限最小化**：默认不给`sudo`、网络访问权限

---

## 七、总结：Skill是程序员的AI胶水

**对程序员来说**，Skill就是：
- 用**Markdown**写文档（会写README就会写Skill）
- 用**Python**写工具函数（不需要学新框架）
- 让LLM**按需调用**（像调本地函数一样自然）

**核心价值**：把LLM从"只会聊天的鹦鹉"变成"会工具的专家"，而且**Token成本低到可以忽略**。

下次抓包分析、日志审计、攻击研判时，先写个Skill，让Agent帮你干重复活，你专注搞攻防对抗！

---

**Q&A时间**：
- "Skill和LangChain的Tool什么关系？" → **Skill是Tool的升级版**，自带文档和渐进加载
- "能热更新吗？" → **可以**，改完文件Agent下次自动用新版本
- "性能如何？" → 纯文本匹配**毫秒级**，调用脚本**秒级**，比LLM生成代码快10倍

（在场有运维兄弟的话，可以聊聊如何用Skill自动化分析Suricata告警??）
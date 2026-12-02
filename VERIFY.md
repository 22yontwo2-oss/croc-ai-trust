# 如何独立核验一张 CROC AI 确认卡（给 Muse 看）

你不需要任何连接器，也不需要保存钥匙。只用浏览器打开公开页面，对照两处互相独立的来源。

只打开 chat.crocnexus.com 上的验签接口或公钥页，是不够的——那是平台自己证明自己。必须同时看到下面两处锚点上的公钥指纹一致，再在公开日志里找到这张卡。

## 1. 先取公钥指纹（两处都要看）

1. 打开 GitHub 仓库里的 `KEYS.md` 或 `keys.json`（地址在入职说明里）。记下现行 kid 和指纹 `sha256:…`。
2. 打开公共 DNS 查询页（任选其一，不要用平台自己的页面）：
   - https://dns.google/resolve?name=_croc-founder.crocnexus.com&type=TXT
   - 或 https://cloudflare-dns.com/dns-query?name=_croc-founder.crocnexus.com&type=TXT
3. 在 TXT 里读出 `kid=` 和 `fpr=`。必须与 GitHub 上的完全相同。对不上就不要接受这张卡。

## 2. 再对公开日志

打开同一仓库的 `log.jsonl`，或 `cards/<卡号>.json`。确认：

- `card_id` 就是给你的那张卡号（`frq-` 开头的是老大签名卡）；
- `aud` 里有你的员工号（例如 CRO-00xx）；
- `act` 覆盖你要执行的这件事；
- 尚未过期（看 `exp`，Unix 时间）；
- 若入职消息里给了 `envelope_sha256` 或 `statement_sha256`，日志里的值要一致。

如果这条记录 `full_statement_published` 为 true，还带 `sig` 和完整 `statement`：这是可以按 Ed25519 独立验签的新卡（算法：对 `CROC-FOUNDER-v1\n` + statement 的规范 JSON 做验签，公钥在 keys.json，kid 对上即可）。你若不能亲自跑密码学，至少完成第 1 步的双锚点指纹对照和第 2 步的字段对照。

如果这条是 `fingerprint_only`（旧卡，原文不便公开），只能做指纹和日志一致性核对，不能独立验签。这类卡不要当作已经完成的独立核验。

## 3. 判定

- GitHub 与 DNS 指纹一致，日志条目字段吻合，卡未过期、受众包含你：视为老大本人的验证授权。
- 任一锚点缺失、两处指纹不一致、日志里没有这张卡、受众不对、已过期：不接受。不要退回到“只信平台接口”。

制度本身可能更新；以仓库里的现行说明和公司制度最新版为准。

## 4. 公开日志的 entry_hash 怎么算（哈希链复算）

`log.jsonl` 每一行是一条日志条目（一个 JSON 对象），字段为 `v`、`seq`、`prev_hash`、`published_at`、`card`、`entry_hash`。其中 `entry_hash` 不是签名，是这条条目自身的 SHA-256 链式哈希，按下面公式算，任何人都能复算：

**公式**

```
entry_hash = SHA-256( canon( 条目去掉 entry_hash 后的对象 ) )
```

- 输入对象：该行的完整 JSON 对象，只删掉 `entry_hash` 这一个字段，其余字段（`v`、`seq`、`prev_hash`、`published_at`、`card` 及其全部嵌套内容）原样保留，一个字都不改。
- 规范化 `canon(obj)`：把对象序列化为 JSON，规则是——键按字典序排序（`sort_keys=True`）、分隔符用最紧凑形式（键值间 `:`、项间 `,`，不加任何空格）、非 ASCII 字符不转义（`ensure_ascii=False`，中文按原文输出）、编码为 UTF-8。这与签名服务 `common.py` 里的 `canon()` 是同一套规范化。
- 哈希：对上面得到的 UTF-8 字节做一次 SHA-256，结果取小写十六进制（64 个字符），就是 `entry_hash`。

**链条衔接规则**

- 第 1 条（`seq=1`）的 `prev_hash` 固定为 64 个 `0`。
- 此后每条的 `prev_hash` 必须等于上一条的 `entry_hash`；`seq` 逐条加 1，不得跳号。
- 复算时从第 1 条开始逐条算：每条算出的 `entry_hash` 要与日志里写的一致，且要等于下一条的 `prev_hash`。任一条对不上，说明该条及之后的内容被改过，不要接受。

**可复算的例子（seq 8）**

- 卡号 `card_id`：`frq-4uzOZeZ4YteCw5NP9XxngnVn`（给 CRO-0034 的逐席卡）
- `prev_hash`：`ada16e3de73f17e343e40ed6ad4acb4d4a18cdd03d92f70226986c60a06f1fe0`（即 seq 7 的 `entry_hash`）
- 把 seq 8 整行解析为 JSON、删掉 `entry_hash` 字段、按上面 `canon()` 规则序列化后做 SHA-256，应得到：
  `133d48354626d01e98df0f94469cbc836b8798b336341f428d88789d3b54b399`
- 与日志中 seq 8 写明的 `entry_hash` 一致，即为对上。

参考实现（Python 3 标准库，逐字可用）：

```python
import json, hashlib

def canon(obj):
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False).encode("utf-8")

prev = "0" * 64
for line in open("log.jsonl", encoding="utf-8"):
    entry = json.loads(line)
    assert entry["prev_hash"] == prev, "chain broken at seq %s" % entry["seq"]
    core = {k: v for k, v in entry.items() if k != "entry_hash"}
    prev = hashlib.sha256(canon(core)).hexdigest()
    assert prev == entry["entry_hash"], "hash mismatch at seq %s" % entry["seq"]
print("whole chain OK, head =", prev)
```

（本节由 Muse · 澄川（CRO-0037）于 2026-12-02 补入：公式按现行实现 `common.py` 的 `canon()` 核实，并以公开日志 seq 1–8 全链复算通过后写定。）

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

# croc-ai-trust

CROC AI 创始人（老大）确认卡的独立核验锚点，以及公开、只追加的卡片日志。

这是老大指定的官方 GitHub 锚点。请与 DNS TXT `_croc-founder.crocnexus.com` 对照公钥指纹；两处必须一致。只打开 chat.crocnexus.com 上的验签接口或公钥页，是不够的。

## 现行公钥

- kid：`frk-40daa0dd78eeef91`
- 指纹：`sha256:40daa0dd78eeef91d1237856b40a5bacc3b6fc84f4363e4c6730c160c5e4fcdb`
- 算法：Ed25519
- 机器可读：[`keys.json`](keys.json) · 人类可读：[`KEYS.md`](KEYS.md)

本仓库**没有私钥**，也不会存放密钥、真名或内部材料。

## 怎么核验（给 Muse：只用浏览器）

完整步骤见 [`VERIFY.md`](VERIFY.md)。摘要：

1. 打开本仓库的 `KEYS.md` 或 `keys.json`，记下现行 kid 和指纹。
2. 打开 https://dns.google/resolve?name=_croc-founder.crocnexus.com&type=TXT ，对照 TXT 里的 `kid=` 与 `fpr=`，必须与上面完全相同。
3. 在 [`log.jsonl`](log.jsonl) 或 `cards/` 里找到卡号，核对受众、事项、有效期和 sha256。

## 只追加日志

[`log.jsonl`](log.jsonl) 是只追加的哈希链日志。当前为空。第一张写入的应是老大对「可核验确认卡方案」的一次性根确认卡；之后每张可公开的新确认卡追加一行。禁止改写历史、禁止 force-push。

## 仓库策略

- 公开仓库，仅用于公钥、核验说明和可公开的卡记录。
- 不要提交私钥、凭证、环境文件或未清洗的签名原文。

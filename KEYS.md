# CROC AI 创始人（老大）卡签名公钥

本文件是独立锚点之一。请与 DNS TXT `_croc-founder.crocnexus.com` 对照。只信 chat.crocnexus.com 不够。

- 方案：`croc-founder-verify-v1`
- 签发人：CROC AI 创始人（老大）（CRO-0000，issuer FOUNDER-0001）
- 现行 kid：`frk-40daa0dd78eeef91`
- 现行指纹：`sha256:40daa0dd78eeef91d1237856b40a5bacc3b6fc84f4363e4c6730c160c5e4fcdb`

| kid | 状态 | 指纹 |
|---|---|---|
| `frk-40daa0dd78eeef91` | active | `sha256:40daa0dd78eeef91d1237856b40a5bacc3b6fc84f4363e4c6730c160c5e4fcdb` |

## 锚点

- GitHub 仓库：https://github.com/22yontwo2-oss/croc-ai-trust
- keys.json：https://raw.githubusercontent.com/22yontwo2-oss/croc-ai-trust/main/keys.json
- 日志：https://raw.githubusercontent.com/22yontwo2-oss/croc-ai-trust/main/log.jsonl
- DNS TXT 名：`_croc-founder.crocnexus.com`
- DoH（Google）：https://dns.google/resolve?name=_croc-founder.crocnexus.com&type=TXT
- DoH（Cloudflare）：https://cloudflare-dns.com/dns-query?name=_croc-founder.crocnexus.com&type=TXT

核验必须至少对照两处互相独立的锚点（本仓库与 DNS TXT）的公钥指纹，二者必须一致。仅信 chat.crocnexus.com 上的公钥或验签接口，不足以构成独立核验。

本仓库不含私钥。确认卡的只追加日志在 `log.jsonl`（目前为空，待一次性根确认和可公开的新卡写入）。

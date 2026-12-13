# Sub-Store ClashRule template

`substore-clashrule-template.yaml` is a credential-free Mihomo template.

Before using it:

1. Replace `https://YOUR-SUBSCRIPTION-URL` with your own subscription URL.
2. Keep private subscription URLs, UUIDs, Reality keys, and passwords out of Git.
3. AI services use `🤖 AI 专用`; GFW matches use `🛡️ GFW/异常代理`; known China domains use `🎯 全球直连`.

The final `MATCH` rule sends unidentified traffic through the proxy group. Change it to `DIRECT` if a domestic-direct default is preferred.

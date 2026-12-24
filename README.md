<p align="center">
  <a href="https://zeeekh35k.github.io/sms/">
    <img src="docs/assets/banner.svg" alt="SMS" width="840">
  </a>
</p>

<a href="https://zeeekh35k.github.io/sms/">⬆️ Open the SMS website</a>

<h1 align="center">SMS</h1>

<p align="center"><em>SMS toolkit: parse messages, extract OTP codes, score spam and generate forward rules from a CSV inbox.</em></p>

---

## What it is

**短信转发器 · SMS Forwarder** — monitor Android SMS, incoming calls and app notifications, and forward them by rules to other phones, email, webhooks, DingTalk / Feishu / WeCom bots, Bark, ServerChan, PushPlus and more.

备机必备神器：不仅只转发短信，还能按指定规则转发到各种通道，并支持远程控制服务端与客户端。

## What's inside

- Rule-based forwarding — match by sender, keyword, regex, time window
- Many out channels — SMS, email, webhook, DingTalk, Feishu, WeCom, Bark, ServerChan, PushPlus
- Remote control — send SMS, query messages / call log / contacts / battery
- Scheduled tasks and shortcuts for automation

## Quick start

```bash
git clone https://github.com/zeeekh35k/sms
cd sms
python -m sms --help
```

## FAQ

**What is this?** — A rule-based SMS / call / notification forwarder and automation toolkit for Android.
**Does it need root?** — No — it works with accessibility / notification permissions.
**Where are my messages sent?** — Only to the channels you configure; nothing leaves the device by default.

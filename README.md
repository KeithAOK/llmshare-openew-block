# LLMShare Campaign - openew.app Domain Block

Cross-platform hosts file block for the openew.app malicious domain, identified as part of the LLMShare campaign targeting users searching for ChatGPT desktop downloads via Google sponsored ads.

## Background

Between May 28 and June 1, 2026, researchers at Malwarebytes, Push Security, and BleepingComputer identified an active malware campaign dubbed LLMShare. Attackers purchase Google sponsored ads targeting search terms including "ChatGPT", "ChatGPT desktop app", and "ChatGPT download". Clicking the ad routes through a legitimate chatgpt.com share link to openew.app, which impersonates the OpenAI desktop application download page.

Windows users receive a credential-stealing malware loader that opens a back channel to an attacker-controlled server.

macOS users receive Odyssey Stealer, a fork of Atomic Stealer (AMOS), which targets browser passwords, cookies, Telegram sessions, and cryptocurrency wallets.

The site uses cloaking to serve benign content to automated security scanners, which may cause DNS-based blocking solutions to reject the domain as invalid during automated validation. A hosts file block at the OS level bypasses this limitation.

## Scripts

### macOS and Linux

```bash
#!/bin/bash
echo "0.0.0.0 openew.app" >> /etc/hosts
```

### Windows

```powershell
Add-Content -Path "$env:SystemRoot\System32\drivers\etc\hosts" -Value "0.0.0.0 openew.app"
```

## Deployment via JumpCloud MDM

macOS and Linux: Create a new Mac or Linux command in JumpCloud, paste the script, assign to your device group, and run.

Windows: Create a new Windows command in JumpCloud, paste the PowerShell script, assign to your Windows device group, and run.

## Verification

macOS and Linux:
```bash
cat /etc/hosts | grep openew
```

Windows:
```powershell
Get-Content "$env:SystemRoot\System32\drivers\etc\hosts" | Select-String openew
```

## Complementary Controls

A Google Workspace Chrome browser policy blocking openew.app can be pushed via the Google Workspace Admin Console as an additional layer alongside the hosts file block.

## References

- Malwarebytes Threat Intelligence, May 28, 2026
- BleepingComputer, May 29, 2026
- Push Security LLMShare campaign, May 29, 2026
- gHacks Tech News, June 1, 2026
- Cybernews, May 30, 2026
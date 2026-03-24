# 🌐 Domain Expiry Monitor

> Monitor domain expiration dates using free RDAP API. Get alerts before domains expire.

## Quick Start

```python
import requests
from datetime import datetime, timedelta

def check_expiry(domain):
    data = requests.get(f"https://rdap.org/domain/{domain}").json()
    for event in data.get("events", []):
        if event["eventAction"] == "expiration":
            exp = datetime.strptime(event["eventDate"][:10], "%Y-%m-%d")
            days_left = (exp - datetime.now()).days
            return {"domain": domain, "expires": event["eventDate"][:10], "days_left": days_left}
    return {"domain": domain, "expires": "unknown"}

# Check your domains
for d in ["example.com", "github.com"]:
    info = check_expiry(d)
    alert = "⚠️" if info.get("days_left", 999) < 30 else "✅"
    print(f"{alert} {info}")
```

## Features
- Bulk domain checking from CSV
- Email alerts for expiring domains
- RDAP (modern WHOIS) — returns JSON, no parsing needed

## Related
- [whois-lookup-tools](https://github.com/spinov001-art/whois-lookup-tools)
- [awesome-free-apis-2026](https://github.com/spinov001-art/awesome-free-apis-2026)

📫 **Spinov001@gmail.com** | [spinov001-art.github.io](https://spinov001-art.github.io)

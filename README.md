# Python-Observability
When Uvicorn workers choke at 5000 req/s, uptime checks and RSS graphs are useless. You need to see which endpoint degrades, which worker holds a lock, and why a request hit a 12s timeout. Standard monitoring won’t show it. Proper Python observability does—but most teams fail bridging install to real telemetry

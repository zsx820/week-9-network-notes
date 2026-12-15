# Week 9: network notes

## My shop in the Network tab

| Name | Status | Type | Size |
|---|---|---|---|
| localhost | 200 | document | 3.0 kB |
| style.css | 200 | stylesheet | 6.1 kB |
| script.js | 200 | script | 4.1 kB |

## Headers

Host (request): localhost:8000
Server (response): SimpleHTTP/0.6 Python/3.13.15
Content-type (response): text/html

## gitee.com

Number of requests: 158
Remote Address of the first row: 180.76.199.13:443
Protocol: h2
Certificate issued to: *.gitee.com
Certificate issued by: TrustAsia DV TLS RSA CA 2024 (TrustAsia Technologies, Inc.)
Certificate valid until: 2027年2月20日 14:59:59

## Timing comparison

My shop (localhost:8000):
- DNS Lookup: 无
- Initial connection: 5.86 ms
- SSL: 无
- Waiting for server response: 1.87 ms
- Content download: 0.77 ms
- Total: 10.82 ms

gitee.com:
- Queueing: 229.02 ms
- Initial connection: 1.20 ms
- Waiting for server response: 216.98 ms
- Content download: 95.20 ms
- Total: 314.27 ms

## nslookup

| Name | Address I got |
|---|---|
| gitee.com | 180.76.198.225 |
| gitee.com | 180.76.198.77 |
| gitee.com | 180.76.199.13 |

## ping
Website:
gitee.com (180.76.198.77):
- 4 packets sent, 4 received, 0% loss
- min = 12 ms, max = 13 ms, average = 12 ms
- TTL = 55

localhost (::1):
- 4 packets sent, 4 received, 0% loss
- min = 0 ms, max = 0 ms, average = 0 ms

My phone (on the hotspot):
10.132.254.20 (hotspot gateway):
- 4 packets sent, 4 received, 0% loss
- min = 4 ms, max = 16 ms, average = 7 ms
- TTL = 64

Note: my hotspot runs in bridge mode, so the gateway shown by
ipconfig is the campus router rather than the phone itself.
The phone is still the first hop the packets pass through.

## localhost timing (DevTools > Timing)

Total: 7.42 ms
- Queueing: 2.69 ms
- Stalled: 3.14 ms
- Request sent: 93 μs
- Waiting (TTFB): 1.05 ms
- Content download: 0.44 ms

The request never leaves the machine, so the whole round trip is
under 8 ms.

## Login test
## GET vs POST

GET  /login.html?username=chenjing&password=Shop123
- password visible in: address bar
- password visible in: browser history (Ctrl+H)
- password visible in: server log
    ::1 - - "GET /login.html?username=chenjing&password=Shop123" 200
- phone login also logged in clear text:
    ::ffff:10.132.254.20 - - "GET /login.html?username=chenjing&password=Shop123" 200

POST /login.html  ->  501 Unsupported method
- password NOT in address bar
- password NOT in browser history
- password NOT in server log (only "POST /login.html HTTP/1.1" 501)
- password STILL visible in DevTools > Network > Payload (Form Data):
    username: chenjing
    password: Shop123

## Why HTTPS matters (my own words)

Key idea: POST only hides the password from casual onlookers.
Anyone who can capture the network can still read it in the request
body. Only https encrypts the whole conversation, so a packet
capture shows ciphertext instead of the password.
Here are instructions for the quick performance test on your local machine.

To compare the performance precisely, we need to periodically monitor the performance, but it needs a lot of costs. This performance test is useful when you want to test performance quickly or analyze the details of bottlenecks.

This time, we use the desktop version of Google Chrome. Alternatively, you can use other Chromium-compatible browsers such as Chromium and MS Edge.

# 1. Open an incognito window

On the normal window, browser extensions may add some JavaScript and they may affect performance.
To remove such JavaScript, you need to disable all the browser extensions.
By default, all extensions are disabled on incognito mode and you don't have to worry about JavaScript from the extensions.

# 2. Open Chrome DevTools and check "Disable cache" in the Network panel.

![](https://github.com/xicri/genshin-dictionary/assets/107226297/d8d019ac-bea2-487c-9a47-6dc18109e07c)

This disables the browser cache so that you can measure the performance of users' first (slowest) access.

# 3. Keep opening the DevTools, open the target URL we want to measure, and reload once or twice.

On the first access, the CDN cache may not be enabled. Without this step, the contents are served from the origin server and it is slower.

cf. planned network structure of genshin-dictionary.com

```mermaid
graph TB;
  origin("Origin server\n(fly.io, located in Japan and US)") -->|cache| qiniu("Qiniu CDN\n(Located around mainland China?)") --> dns("Cloudflare DNS & DNS-based Load Balancer") --> users-china(End users in mainland China);
  origin -->|cache| cloudflare("Cloudflare CDN\n(Located in many countries except for mainland China)") --> dns --> users-global(End users outside mainland China);
```

# 4. Open the Performance panel and press reload icon in the panel

![](https://github.com/xicri/genshin-dictionary/assets/107226297/2119a03b-d53a-4c9c-9e81-e8ca932d25f5)

# 5.  Press "LCP" (Largest Contentful Paint), and log the value of the Timestamp. Log "L" (Load) and "FCP" (First Contentful Paint) too.

![](https://github.com/xicri/genshin-dictionary/assets/107226297/1d266f0d-d243-4c2b-96fc-c50287ce2f6f)

The meanings of FCP and LCP are explained here:

- [FCP](https://web.dev/fcp/)
- [LCP](https://web.dev/lcp/)

That's all.
Let me know the timestamps of FCP, LCP, and Load.
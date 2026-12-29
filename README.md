# Cloud storage vs. home NAS

Open `index.html` directly in a browser. It works from a local file or as the single root page on GitHub Pages. The hosted address is [Cloud vs. NAS Calculator](https://yoxm.github.io/cloud-vs-nas-calculator/). For offline use, save the page as HTML and open that copy. All inputs stay in page memory, and Export Local Audit JSON downloads the 121-row ledger to your device.

- **Default:** 1,200 GB, 15% annual growth, iCloud+, $0.17/kWh, 14 W and the 1.4% drive reserve. The tier rises in month 45. The NAS first breaks even in month 49, and the 120-month totals are $2,718.80 and $1,025.09.
- **Cost model:** Month 1 bills the opening library. At billing month `m`, use `startGB × (1 + annualGrowth) ^ ((m − 1) / 12)`. The $480 mirror covers 4 TB and the first month beyond that adds a $310 swap to 8 TB. Monthly operating costs accrue without intermediate rounding. The chart uses integer cents for displayed balances. First crossover and sustained crossover can differ after a drive swap.
- **Coverage:** The high-growth episode cases preserve the locked ledger. When the NAS exceeds 8 TB or the provider exceeds the last modeled tier, the displayed total is a cost floor. Dropbox’s $36/month post-3 TB entry is the episode’s team budget proxy. Use an actual capacity and seat quote. The $0.12/$0.17/$0.38 electricity options are modeled benchmarks. Check your utility bill.
- **Risk sliders:** The $95 and $170 stress cases replace the statistical drive reserve. Both apply upfront. The final $75 is an off-site budget allowance. A separate capacity check and a test restore are part of a usable 3-2-1 plan.
- **Privacy:** The page includes its exact CSP and no external assets, connections, telemetry, cookies or storage API calls. The monitor describes the loaded app, excluding the browser’s initial document request when hosted.

Run from the episode root with `node tools_src/test_tool.mjs`. The test checks the CSP, embedded scripts, all 30 published provider/rate comparisons and the four headline crossover months against `assets/data_ground_truth.json`.

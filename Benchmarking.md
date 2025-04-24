## EasyREST — Performance-Testing Manual  
This guide explains **exactly** how the benchmark above was produced so you can reproduce (or extend) it on any workstation with comparable resources. It is organised as a step-by-step recipe.

---

### 1 .  Prerequisites
| Requirement | Version / Notes |
|-------------|-----------------|
| **Host OS** | Any recent Linux (tested on Arch Linux 6.8) |
| **CPU / RAM** | Intel Core i5-10500H @ 2.50 GHz - 6 cores / 12 threads, 64 GB RAM |
| **Docker** | ≥ 25.0, with BuildKit enabled |
| **docker-compose** | v2 plugin (ships with Docker 25+) |
| **Rust tool-chain** | Needed only for `oha`; install with `rustup` |
| **oha** | Commit ≥ `v0.5.6` (cargo install oha) |

> **Tip:** Disable any host-side CPU governors and run on *performance* to minimise frequency scaling noise.

---

### 2 .  Directory Layout
```
easyrest-bench/
├── docker-compose.yaml        # full stack: Postgres, Valkey, EasyREST, PostgREST
├── init.sql                   # 1 M-row data set + roles
├── bench_config.yaml          # EasyREST runtime config
└── Dockerfile                 # multistage build for easyrest-server
```

Place **all four files** in the same directory before continuing.

---

### 3 .  Build & Launch the Stack
```bash
# 1. Build the EasyREST image (≈ 2 min on fast link / SSD)
docker compose build easyrest

# 2. Start everything in the background
docker compose up -d

# 3. Follow the health-checks
docker compose ps
```
> The database container is considered *healthy* once `pg_isready` succeeds five times; both API containers wait for this condition automatically.

#### 3.1  Inspect the network
Each container receives a **fixed IPv4** (see `docker-compose.yaml`) on the bridge `rest_comparison_net`.  
Verify:
```bash
docker network inspect rest_comparison_net --format '{{json .Containers}}' | jq .
```

---

### 4 .  Generate a Benchmark Token
EasyREST and PostgREST are configured with the **same HS256 JWT secret**:

```bash
python -m pip install pyjwt
TOKENBENCH=$(python - <<'PY'
import jwt, time, os, json, sys
secret = "SMMDJHas78mV74GT749po1U1j97EkbXS"
payload = {
    "sub": 1,
    "role": "webuser",
    "iat": int(time.time()),
    "exp": int(time.time()) + 3600
}
print(jwt.encode(payload, secret, algorithm="HS256"))
PY
)
```
Keep this shell variable for all `oha` invocations.

---

### 5 .  Warm-up the APIs (optional but recommended)
```bash
curl -H "Authorization: Bearer $TOKENBENCH"      'http://172.20.0.40:8080/api/test/ptable/?limit=1'
curl -H "Authorization: Bearer $TOKENBENCH"      'http://172.20.0.30:3000/ptable?limit=1'
```
A warm-up ensures caches, connection pools and the JIT inside Postgres are ready.

---

### 6 .  Running the Load Tests
Both commands are executed **from the host** (not inside a container).

```bash
# EasyREST (port 8080)
oha -z 60s -p 8 -c 100 -q 9000     -H "Content-Type: application/json"     -H "Authorization: Bearer $TOKENBENCH"     'http://172.20.0.40:8080/api/test/ptable/?limit=10'

# PostgREST v12 (port 3000)
oha -z 60s -p 8 -c 100 -q 9000     -H "Content-Type: application/json"     -H "Authorization: Bearer $TOKENBENCH"     'http://172.20.0.30:3000/ptable?limit=10'
```

Parameter meaning | Value
------------------|------
`-z 60s`          | Test duration: 60 seconds
`-c 100`          | Concurrency: 100 TCP connections
`-p 8`            | HTTP/1.1 pipeline length
`-q 9000`         | Target **max** RPS (acts as a soft upper bound)

> **Why pipelining?** Both servers are fronted by the Docker bridge; pipelining amortises RTT overhead and reveals pure request processing latency.

---

### 7 .  Raw Results  
*(identical to the user-supplied run, repeated here for completeness)*

| Metric (60 s run) | **EasyREST 0.5.x** | **PostgREST 12.2.11** |
|-------------------|--------------------|-----------------------|
| Requests/second   | **5663.7**         | 3794.0 |
| Throughput MiB/s  | **15.08**          | 9.58 |
| Avg latency (ms)  | **17.6**           | 26.4 |
| 95-th pct (ms)    | **26.5**           | 45.3 |
| 99-th pct (ms)    | **31.6**           | 62.3 |
| Slowest request   | 117 ms             | 381 ms |
| Fastest request   | 2.2 ms             | 0.8 ms |
| Success rate      | 100 % (deadline-aborted) | 100 % (deadline-aborted) |

---

### 8 .  Interpreting the Numbers
* **EasyREST** sustained ~**1.49×** higher request rate and ~**1.57×** higher data throughput than PostgREST on the same hardware.  
* Tail latency (99-th percentile) was **≈ 2 ×** lower for EasyREST, indicating fewer outliers under load.  
* The extremely low *fastest* figure on PostgREST (0.8 ms) shows that its minimal overhead per request is comparable; the difference lies in variability and peak throughput.

---

### 9 .  Cleaning Up
```bash
docker compose down --volumes
```
This removes containers **and** the 1 M-row database volume, keeping your workstation clean between runs.

---

### 10 .  Extending the Test Suite
Ideas you can add without changing the core stack:

1. **JSON output:** `oha --json easyrest.json …` then feed into `jq` or Grafana for time-series charts.  
2. **TLS-offload:** Place an Nginx side-car with HTTPS to measure certificate cost.  
3. **Cache layer:** Set `enable_cache: true` in `bench_config.yaml` and compare *cold* vs *warm* runs.  
4. **Read vs Write mix:** Insert/Update tests to evaluate transaction contention.  
5. **Connection scaling:** Sweep `-c` from 10 to 500 and plot latency curves.

---

### 11 .  Troubleshooting Checklist
| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| `connection refused` | Wrong IP or container not healthy | `docker compose ps` and inspect logs |
| `oha` stalls at 0 RPS | Forgot to export `$TOKENBENCH` | Re-generate token in § 4 |
| High error rate | DB still initialising (1 M rows) | Wait until CPU drops after data load |

---

### 12 .  Reproducibility Tips
* Pin Docker image versions explicitly (e.g., `postgres:16.2`) to avoid future tag drift.  
* Commit the generated JWT to a `.bench.env` file if you automate CI runs.  
* Tag the EasyREST server Git commit in `Dockerfile`’s `context` URL to make builds deterministic.

---

### 13 .  Conclusion
Following this manual you can **reproduce** the benchmark that shows EasyREST outperforming a stock PostgREST v12 by a comfortable margin on commodity hardware. The same workflow doubles as a template for stress-testing any EasyREST plug-in or schema—just swap the SQL and update `bench_config.yaml`.

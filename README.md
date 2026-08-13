# IRCTC Self-Healing Infrastructure

An automated, closed-loop **Self-Healing Infrastructure** designed for high-traffic web applications, modeled after the high-concurrency challenges of the IRCTC ticketing portal. 

By integrating real-time Prometheus monitoring, Grafana visualization, Locust load testing, and an intelligent Python-based healing daemon, this system detects high error rates under heavy load and automatically recovers the application without manual intervention.

---

## 📌 Project Overview

Online ticketing portals experience massive traffic spikes (e.g., Tatkal hours in India), which can lead to high resource utilization, memory leaks, or application crashes. This project implements a **self-healing loop** that:
1. **Generates Synthetic Load**: Locust simulates thousands of users performing login and registration actions.
2. **Collects Health Metrics**: Prometheus scrapes endpoints to monitor active requests, errors, and logins.
3. **Visualizes System State**: Grafana displays real-time statistics (error rates, request speeds, failure counts).
4. **Performs Autonomous Healing**: A Python script (`healingscript.py`) continuously polls Prometheus metrics. If the HTTP error rate (4xx/5xx status codes) exceeds **30%**, the daemon automatically restarts the underlying Flask web server, restoring system health.

---

## 🏗️ Architecture

```
                       ┌─────────────────────────┐
                       │   Locust Load Generator │
                       └────────────┬────────────┘
                                    │ (Simulated Traffic)
                                    ▼
                       ┌─────────────────────────┐
                       │    Flask Web Application│
                       └────────────┬────────────┘
                                    │ (Metrics Endpoint)
                                    ▼
                       ┌─────────────────────────┐
                       │    Prometheus Server    │◄─────────────────┐
                       └────────────┬────────────┘                  │
                                    │                               │
            ┌───────────────────────┴───────────────────────┐       │
            ▼                                               ▼       │ (PromQL Query)
┌───────────────────────┐                       ┌───────────────────┴───┐
│   Grafana Dashboard   │                       │  healingscript.py     │
│   (Visualization)     │                       │  (Self-Healing Loop)  │
└───────────────────────┘                       └───────────┬───────────┘
                                                            │
                                                            │ (Auto-Restart Process)
                                                            ▼
                                                ┌───────────────────────┐
                                                │  Flask Application    │
                                                │  (Recovered State)    │
                                                └───────────────────────┘
```

---

## 🛠️ System Components

### 1. Flask Web Application (`shopping.py`)
The web application simulates an IRCTC booking service. It exposes endpoints for:
- `/login` (Tracked via `login_requests_total` and `login_failures_total`)
- `/register` (Tracked via `registration_requests_total`)
- `/metrics` (Exposes Prometheus-readable metrics)

### 2. Prometheus Monitoring
Prometheus is configured to scrape the Flask application. It tracks critical counters to evaluate application health:
- `login_requests_total`: Cumulative count of login attempts.
- `registration_requests_total`: Cumulative count of user registrations.
- `login_failures_total`: Count of failed logins, indicating potential authentication system issues or database slowdowns.

![Prometheus Dashboard](images/prometheus_dashboard.png)

### 3. Locust Load Testing
Locust simulates realistic user workflows under stress, sending concurrent POST requests to the login and registration endpoints.
- **Mock User Behavior**: Simulates logins and registrations at scale.
- **Performance Evaluation**: Provides metrics such as Requests Per Second (RPS), percentile response times, and failure rates to validate system stability under heavy load.

![Locust Load Test](images/locust_load_test.png)

### 4. Grafana Visualization Dashboard
Grafana provides a real-time visual control room displaying:
- **Active Traffic**: Rate of login and registration requests per second.
- **Failures**: Red-highlighted count of failed logins and error rates.
- **System Stability**: Current error percentage over time.

![Grafana Dashboard](images/grafana_dashboard.png)

---

## ⚡ Self-Healing Daemon (`healingscript.py`)

The self-healing script acts as a closed-loop controller that monitors the application's overall error rate.

### How it Works
1. **Query Prometheus**: Every 10 seconds, it sends a PromQL query to the Prometheus API to calculate the percentage of HTTP error responses (4xx and 5xx) over a sliding 5-minute window:
   ```promql
   100 * sum(rate(http_requests_total{status=~"[45].."}[5m])) / sum(rate(http_requests_total[5m]))
   ```
2. **Threshold Evaluation**: If the calculated error rate exceeds **30%**, it identifies a system malfunction.
3. **Execution of Recovery**: It prints a recovery log and executes a subprocess to restart the Flask application:
   ```python
   subprocess.Popen(["python", "shopping.py"])
   ```
4. **Cool-off Period**: It sleeps for 10 seconds to allow the web server to fully boot up and start serving requests before evaluating the metrics again, preventing rapid boot-looping.

---

## 🚀 How to Run the Infrastructure

### Prerequisites
- Python 3.x
- Prometheus installed and running locally
- Grafana installed and configured with Prometheus as a Data Source

### 1. Install Python Dependencies
```bash
pip install requests locust flask prometheus_client
```

### 2. Start the Components
1. **Run the Flask App**:
   ```bash
   python shopping.py
   ```
2. **Start Prometheus**:
   Ensure your `prometheus.yml` contains a target pointing to the Flask app (usually `localhost:5000` or the port configured).
3. **Start Locust**:
   ```bash
   locust -f locustfile.py
   ```
   Open `http://localhost:8089` to start the load test.
4. **Launch the Self-Healing Daemon**:
   ```bash
   python healingscript.py
   ```

When the load test forces the web application's error rate above 30%, you will see the recovery sequence trigger in the healing daemon console:
```text
Error Rate = 8.21%
Error Rate = 15.42%
Error Rate = 34.12%
ERROR RATE TOO HIGH!
Restarting Flask App...
```

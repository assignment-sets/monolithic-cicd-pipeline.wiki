 ### 1. Pipeline Speed & Deployment Duration
  • Total End-to-End Duration: ~5 to 5.5 minutes from Git push to live production cutover.
  • GitHub Actions CI Quality Gate: ~24 seconds (dependency caching, Prisma model generation, ESLint 9 static analysis, Vitest unit test suite).
  • Jenkins CD Blue-Green Pipeline: ~4.5 to 5 minutes (SCM checkout 1s, dependency install ~1m 50s, Next.js standalone build & .tar.gz packaging ~2m 30s,
  target environment detection 1s, SCP payload transfer ~5s, /api/health gate probe & Nginx symlink swap ~3s).
  ──────
  ### 2. Quality Gates & Test Coverage

  • Checks Run in GitHub Actions:
      • Prisma Schema Validation: pnpm prisma generate (verifies database schema integrity and TypeScript models).
      • Static Code Analysis: pnpm run lint (ESLint 9 ruleset for Next.js, React, and TypeScript type safety).
      • Automated Unit & Integration Tests: pnpm run test:run (Vitest test suites validating core helper functions, UI components, role-based authorization
      middleware, and API endpoints).
  • Pass Rate: 100% test pass rate enforced as a hard blocking gate before Jenkins CD is triggered via webhook.
  ──────
  ### 3. Deployment Strategy & Uptime

  • Strategy: Blue-Green Deployment using dual Systemd node engines (student-blue on port 3000 and student-green on port 3001) fronted by an Nginx reverse
  proxy.
  • Measured Uptime: 100% Availability (0 seconds dropped requests) verified via client-side 1-second continuous polling loops during the live cutover.
  • Cutover Mechanism: Jenkins queries /api/health on the idle target port until healthy, performs an atomic symlink swap (/etc/nginx/sites-
  enabled/student-app), and issues a graceful sudo systemctl reload nginx (no worker drops). The previous environment stays in idle standby for instant 0.
  1s rollback and connection draining.
  ──────
  ### 4. Cloud Footprint & Provisioning

  • AWS Resources Provisioned via Terraform (ap-south-1):
      • 3 EC2 Instances: t3a.medium (Jenkins CI/CD Server), t3a.small (App Server hosting Blue/Green + Nginx), and t3a.small (Observability Server).
      • Networking & Perimeter: Default VPC, public subnets, and a custom Security Group (pipeline-shared-security-group) allowing open node-to-node
      internal VPC communication, SSH restricted to deployer IP, and public access to ports 80 (App), 8080 (Jenkins), and 3000 (Grafana).
      • Key Management: Auto-generated 4096-bit RSA key pair (tls_private_key) output as .pem.
  • Managed Containers & Services: 2 systemd node engines + Nginx on the App Server, plus 4 Docker containers on the Monitoring Server (otel-collector,
  prometheus, loki, grafana).
  ──────
  ### 5. Observability Scope

  • Metrics (Prometheus & OpenTelemetry Collector):
      • Request Throughput: Requests per second (nextjs_http_server_duration_milliseconds_count).
      • Latency Distributions: p95 and p99 response times in milliseconds calculated via histogram quantile buckets.
      • Error Rates: Real-time tracking of HTTP 4xx client errors and 5xx server errors.
      • Runtime Health: Process CPU utilization percentage, heap memory consumption (in MB), and Node.js event loop delay (p99).
  • Logs (Loki & Pino):
      • Structured JSON application logs streamed in real-time via pino-loki.
      • Captures timestamp, log level, HTTP method, route path, status code, and correlated distributed trace_id / span_id.
  • Visualization (Grafana):
      • Pre-provisioned unified dashboard (nextjs-app-observability) correlating time-series metrics with synchronized live Loki log streams.
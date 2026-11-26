# Hi, I'm Ravshan (Ron) 👋

**Java Backend & DevOps Engineer** · Spring Boot · AWS · Kubernetes · Docker · Linux
📍 Tashkent, Uzbekistan (UTC+5) · Remote · used to working US hours

I write Java / Spring Boot services and run the AWS and Linux infrastructure they ship to. For almost 10 years I've worked at Elromco on MoveBoard, a multi-tenant SaaS/CRM used by 300+ US moving companies. We're a small team, so I've owned production end to end: code, servers, deployments and talking to clients.

## What I've done at work

- Built integrations used by 200+ client companies: RingCentral telephony that matches incoming calls to leads in real time, Five9, QuickBooks, Arrivy and a relocation insurance provider
- Moved email sending from SMTP passwords to OAuth2 across all major providers
- Upgraded Amazon EKS from v1.23 to v1.33 with zero downtime
- Set up Grafana, Prometheus and Tempo; the dashboards surfaced slow queries and overloaded nodes that we then fixed
- Cut monthly AWS costs from $5,000 to $2,700
- Run 50 Ubuntu servers (Docker, Nginx, 400 multi-domain SSL certificates) with Bash-automated deployments
- Added point-in-time recovery with backups shipped to AWS after a failed nightly backup cost us a day of data

That code is private and under NDA, so the repos below are my own projects and course work.

## Featured projects

| Project | What it does | Stack |
|---|---|---|
| [Gmail Notification Blocker](https://github.com/WhiteHatJoker/gmail-notification-blocker) | Watches a Gmail inbox, asks Claude which emails are urgent and sends a Telegram alert only for those. Runs as a systemd service; I use it for my own on-call work. | Java 21, Maven, Gmail API + OAuth2, Claude API |
| [Flask API on AWS EKS](https://github.com/WhiteHatJoker/kubernetes-eks-amazon) | Every push runs tests, builds a Docker image, pushes it to ECR and rolls it out to EKS. | EKS, ECR, CodeBuild, CodePipeline, Docker |
| [Observability stack](https://github.com/WhiteHatJoker/metrics-dashboard-grafana-prometheus-jaeger-kubernetes) | Metrics and distributed tracing for three microservices, SLOs/SLIs on a Grafana dashboard, and an incident ticket raised from it. | Prometheus, Grafana, Jaeger, Kubernetes |
| [UdaConnect](https://github.com/WhiteHatJoker/grpc-api-kafka-udaconnect) | Splits a monolith into microservices that take in high-volume location data through gRPC and Kafka. | gRPC, Kafka, PostgreSQL/PostGIS, Kubernetes |
| [Hardened microservices](https://github.com/WhiteHatJoker/hardened-microservices) | STRIDE threat model, CIS benchmarks, cluster hardening, Falco runtime detection and response to a live crypto-mining attack. | Kubernetes (RKE), Docker, Falco |
| [Nano GPT](https://github.com/WhiteHatJoker/wrist-ai) | Voice-driven ChatGPT and Gemini on a Wear OS watch. My bachelor's diploma project, built before LLM assistants came to watches natively. | Wear OS, OpenAI and Gemini APIs |

**Building now:** Monster Hub, a multi-tenant Java 21 / Spring Boot 4 backend for AI-assisted social media publishing.

## Stack

**Backend:** Java 21, Spring Boot / Security / Data, REST, JWT, Kafka, PostgreSQL, MySQL, MongoDB, LLM APIs (Claude, OpenAI, Gemini)
**DevOps:** AWS (EC2, EKS, S3, RDS, Route 53, Lambda, SQS), Kubernetes, Docker, Jenkins, Linux, Nginx, Bash, Grafana, Prometheus, Tempo
**Web:** HTML, CSS, JavaScript, WordPress

## Get in touch

📧 rkhudoyberdiev@gmail.com · 💼 [linkedin.com/in/rkhudoyberdiev](https://www.linkedin.com/in/rkhudoyberdiev)

Open to remote Java / Spring Boot backend and DevOps roles.

# Kubernetes Failure Stories

A compiled list of links to public failure stories related to Kubernetes.
Most recent publications on top.

* [GitOps Meltdown: How a Commit Triggered a Cascading Delete of 39 Clusters in Production - talk preview, KubeCon NA 2026](https://stackgen.com/blog/kubecon-na-2026-production-stories-worth-hearing)
    * involved: GitOps, cascading delete, blast radius
    * impact: 39 clusters deleted
* [Anatomy of a 6-hour Kubernetes ingress outage - Project Wintermute - blog post 2026](https://wintermutecore.com/posts/kubernetes-ingress-outage-postmortem/)
    * involved: nginx ingress, default_server, NodePort, backend deployment without healthy pods
    * impact: 502 errors on every unmatched hostname for over six hours
* [4000+ Services took down the whole cluster (Chinese) - Maxbit - blog post 2026](https://cakepanit.com/forward/1e56645b.html)
    * involved: enableServiceLinks, too many environment variables, argument list too long
    * impact: new containers failing to start
* [A rollback did not help: tracing a Kubernetes network failure through iptables (Japanese) - shungineer - blog post 2026](https://qiita.com/shungineer/items/44c13142b3600504347a)
    * involved: GKE control plane auto-upgrade, Calico update, hostPort DaemonSet, stale iptables rules
    * impact: traces and metrics no longer collected in production
* [When the Kubernetes API went silent: A three-layer networking mystery - Google Cloud - blog post 2026](https://cloud.google.com/blog/products/networking/the-three-layer-gke-network-mystery)
    * involved: GKE, proxy, Linux kernel TCP bug
    * impact: Kubernetes API unreachable
* [Fixing a kubelet Memory Leak in Kubernetes 1.36 - HeyOnCall - blog post 2026](https://heyoncall.com/blog/fixing-kubernetes-kubelet-memory-leak)
    * involved: kubelet memory leak, DigitalOcean DOKS, small nodes
    * impact: pods being restarted
* [Stopping a move to EKS managed nodes halfway took staging down (Japanese) - LAPRAS - blog post 2025](https://zenn.dev/kumamoto/articles/88cd786bc47b3e)
    * involved: EKS, managed node groups, aws-auth ConfigMap
    * impact: existing nodes no longer recognised, staging down
* [Proton worldwide outage caused by Kubernetes migration, software change - BleepingComputer - news report 2025](https://www.bleepingcomputer.com/news/technology/proton-worldwide-outage-caused-by-kubernetes-migration-software-change/)
    * involved: infrastructure migration to Kubernetes, software change
    * impact: worldwide outage
* [Postmortem index - DFDS - 2019-2025](https://github.com/dfds/postmortems)
    * involved: EKS, AWS VPC CNI, Traefik, ALB, KIAM, Kyverno, node failures, upgrades
    * impact: ingress outages, total node failure, lost logs
* [Incident reports - Wikimedia - 2016-2025](https://wikitech.wikimedia.org/wiki/Incident_status)
    * involved: Kubernetes API server, CoreDNS, Calico, Kyverno, Helm, certificates, upgrades
    * impact: wiki errors and outages, Toolforge control plane unavailable
* [Tale of a Kubernetes node-feature-discovery incident - Ahmet Alp Balkan - blog post 2024](https://ahmet.im/blog/nfd-incident/)
    * involved: node-feature-discovery upgrade, incomplete cache at startup, node labels removed
    * impact: low severity incident, node labels lost
* [We're leaving Kubernetes - Gitpod - blog post 2024](https://www.gitpod.io/blog/we-are-leaving-kubernetes)
    * involved: development environments, CPU and memory allocation, noisy neighbours
    * impact: moved off Kubernetes
* [Unseen Catalyst: A Simple Rollout Caused a Kubernetes Outage - Reddit - blog post 2024](https://old.reddit.com/r/RedditEng/comments/1id01im/unseen_catalyst_a_simple_rollout_caused_a/)
    * involved: rollout of a change, Kubernetes cluster
    * impact: outage
* [How to Prepare for the Unexpected: an InfluxData Outage Story - InfluxData - KubeCon EU 2022 writeup](https://www.infoq.com/news/2022/05/efficient-disaster-recovery/)
    * involved: reverting a change, YAML rendering, partially stateful application, disaster recovery
    * impact: production deleted, downtime without data loss
* [Incident reports - JupyterHub mybinder.org - 2017-2022](https://github.com/jupyterhub/mybinder.org-deploy/tree/main/docs/source/incident-reports)
    * involved: GKE, autoscaling, ingress, PersistentVolumes, node pool upgrades, resource quotas
    * impact: failed launches and full outages
* [Failure stories - Palark - 2020-2024](https://palark.com/blog/tag/failures/)
    * involved: etcd and API server overload, Redis operator, Elasticsearch, Ceph, containerd
    * impact: control plane restarts, split-brain, data loss
* [GitHub Availability Reports - GitHub - 2020-2026](https://github.blog/tag/github-availability-report/)
    * involved: OOMKill, ImagePullPolicy Always, crash-looping pods, memory leaks, rollout capacity
    * impact: degraded availability and errors
* [Incident history - CircleCI - 2019-2026](https://status.circleci.com/history)
    * involved: Kubernetes upgrade, kube-proxy, liveness probes, pod capacity
    * impact: delayed or failing jobs and workflows
* [Production incidents - GitLab - 2026](https://gitlab.com/gitlab-com/gl-infra/production/-/issues)
    * involved: kubelet liveness probes, pod restarts, OpenBao restart loop
    * impact: web and API outage, 500 errors
* [Infra Log - Fly.io - 2024-2026](https://fly.io/infra-log/)
    * involved: Fly Kubernetes control plane, etcd, Kubernetes API timeouts, Postgres operator
    * impact: managed Postgres clusters unreachable or flapping
* [Google Kubernetes Engine incident history - Google Cloud - 2019-2026](https://status.cloud.google.com/summary)
    * involved: GKE control plane, node pool upgrades, PersistentVolumes, Autopilot
    * impact: upgrade failures, stuck volumes, regional errors
* [Managed Kubernetes worker node downtime - DigitalOcean - incident report 2023](https://status.digitalocean.com/incidents/fsfsv9fj43w7)
    * involved: unexpected apt upgrade by systemd timer, kernel and systemd versions
    * impact: worker node downtime on three days
* [DataHub incident reports - UC Berkeley - 2017-2024](https://docs.datahub.berkeley.edu/incidents/)
    * involved: JupyterHub on Kubernetes, autoscaler, proxy, API server, overloaded core nodes
    * impact: hubs down or returning 503 errors
* [Azure status history, AKS post incident reviews - Microsoft - 2022-2026](https://azure.status.microsoft/en-us/status/history/)
    * involved: AKS control plane, node OS patching, power and storage failures
    * impact: control plane instability, pod scheduling failures
* [A Byzantine failure in the real world - Cloudflare - blog post 2020](https://blog.cloudflare.com/a-byzantine-failure-in-the-real-world/)
    * involved: etcd, partially failed network switch, database failover
    * impact: reduced API and dashboard availability
* [Post-mortems - Kubernetes project test infrastructure - 2019](https://github.com/kubernetes/test-infra/tree/master/docs/post-mortems)
    * involved: Prow, Boskos crash loop, ignored pod namespace, jobs on the wrong cluster, I/O throttling
    * impact: CI outages, merges blocked for hours
* [Linode Kubernetes Engine incident history - Akamai Linode - 2026](https://status.linode.com/history)
    * involved: node image metadata, VPC subnet IDs, cluster provisioning
    * impact: node and cluster provisioning failures
* [Prisma DB Reconnect Blocks the Event Loop and Kills Liveliness - LiteLLM - incident report 2026](https://docs.litellm.ai/blog/prisma-reconnect-blocking-incident)
    * involved: blocked event loop, liveness probes, database reconnect
    * impact: full proxy outages in Kubernetes
* [October 2026 security incident - Zeabur - blog post 2026](https://zeabur.com/blogs/october-2026-security-incident)
    * involved: security, plaintext long-lived admin credentials, shared cluster
    * impact: environment variables of users read by an attacker
* [Anatomy of a Frontier Lab Agent Intrusion - Hugging Face - blog post 2026](https://huggingface.co/blog/agent-intrusion-technical-timeline)
    * involved: security intrusion, template injection, pod secrets, lateral movement
    * impact: internal infrastructure compromised
* [Behind the Scenes of the 3/25/26 Voice Outage - Discord - blog post 2026](https://discord.com/blog/behind-the-scenes-of-the-3-25-26-voice-outage)
    * involved: vertical pod scaling change, cascading failure, etcd hash ring
    * impact: voice outage
* [A postmortem of our July 14, 2026 incident - Coinbase - postmortem 2026](https://www.coinbase.com/blog/a-postmortem-of-our-july-14-2026-incident)
    * involved: Istio ingress gateway, resource name collision, shared cluster, config change
    * impact: ingress gateway outage
* [Kubernetes Cluster Down After Reboot - Asep Alazhari - blog post 2026](https://asepalazhari.com/blog/kubernetes-cluster-down-node-reboot-postmortem)
    * involved: node reboot, swap, kubelet, single control plane node, etcd
    * impact: multi-hour total cluster outage
* [Anatomy of a 6-hour Kubernetes ingress outage - Project Wintermute - blog post 2026](https://wintermutecore.com/posts/kubernetes-ingress-outage-postmortem/)
    * involved: nginx ingress, active health checks, default_server, NodePort
    * impact: 502 errors on all hostnames for over 6 hours
* [How etcd Bloat Took Down Our Kubernetes Control Plane - Kubernetes for all - blog post 2026](https://k8s.co.il/infrastructure/how-etcd-bloat-took-down-our-kubernetes-control-plane/)
    * involved: etcd bloat, Kyverno policy reports, OOMKill, Kubespray
    * impact: all three control plane nodes crashing repeatedly
* [Service disruption on October 20, 2025 - incident.io - blog post 2025](https://incident.io/blog/service-disruption-october-20th-2025)
    * involved: AWS outage, Kubernetes scaling, container image registry unreachable
    * impact: delayed notifications and intermittent authentication
* [How we responded to a 2+ hour partial outage in Grafana Cloud - Grafana Labs - blog post 2025](https://grafana.com/blog/how-we-responded-to-a-2-hour-partial-outage-in-grafana-cloud/)
    * involved: Helm values override, Services changed from LoadBalancer to ClusterIP, load balancers destroyed
    * impact: about 25% of services affected for 150 minutes
* [Incident Report: April 30th, 2025 - Railway - incident report 2025](https://blog.railway.com/p/incident-report-april-30-2025)
    * involved: service mesh, PgBouncer, DNS, health checks
    * impact: dashboard, CLI and public API outage
* [Debugging the One-in-a-Million Failure: Migrating Pinterest's Search Infrastructure to Kubernetes - Pinterest - blog post 2025](https://medium.com/pinterest-engineering/debugging-the-one-in-a-million-failure-migrating-pinterests-search-infrastructure-to-kubernetes-bef9af9dabf4)
    * involved: cAdvisor, memory-intensive search, migration
    * impact: one in a million requests 100x slower
* [Spotify Outage on April 16, 2025 - Spotify - incident report 2025](https://engineering.atspotify.com/2025/5/incident-report-spotify-outage-on-april-16-2025)
    * involved: Envoy filter change, crash, Kubernetes memory limit below Envoy heap size
    * impact: worldwide outage
* [Feature flags recurring outages - PostHog - postmortem 2025](https://posthog.com/handbook/company/post-mortems/2025-10-21-feature-flags-recurring-outages)
    * involved: CPU requests, undersized nodes, CPU saturation, connection pools
    * impact: over 14 hours of major impact across four incidents, three from this cause
* [Incident report on Sep 26, 2025 - Trigger.dev - incident report 2025](https://trigger.dev/blog/incident-report-sep-26-2025)
    * involved: etcd full, read-only mode, pod cleanup, pod churn
    * impact: new runs could not start in one region
* [Postmortem: Delayed Start Compute Operations - Neon - postmortem 2025](https://neon.com/blog/postmortem-delayed-start-compute-operations)
    * involved: pod count over capacity, IP address exhaustion, AWS CNI
    * impact: customers unable to create or start databases for 5.5 hours
* [Post-Mortem on 14 April 2025 Outage - Magic Pages - postmortem 2025](https://www.magicpages.co/blog/post-mortem-on-14-april-2025-outage/)
    * involved: Hetzner, control plane node OOM, cloud controller bug, cloud API rate limit, Longhorn
    * impact: outage of all customer websites for about 7 hours
* [Networking issues for Managed Services for Kubernetes on March 13, 2025 - Nebius - postmortem 2025](https://nebius.com/blog/posts/incident-post-mortem-analysis-networking-issues-for-managed-services-for-kubernetes-march-13)
    * involved: VPC control plane release, IP aliases, pod network
    * impact: connectivity loss for practically all managed Kubernetes pods in one region
* [Lessons From 5 Years of Kubernetes in Production - Mo Abukar - blog post 2025](https://moabukar.co.uk/blog/5years-k8s)
    * involved: kops, self-managed control plane, expired certificates, etcd
    * impact: complete cluster outage and rebuild
* [Major connectivity loss on January 27, 2025 - Nebius - postmortem 2025](https://nebius.com/blog/posts/incident-post-mortem-major-connectivity-loss-on-january-27-2025)
    * involved: control plane, API request spike, rate limiting, resource exhaustion
    * impact: regional compute API outage, lost external connectivity, unhealthy managed clusters
* [How to avoid a hidden DNS dependency in Kubernetes - Render - blog post 2024](https://render.com/blog/a-hidden-dns-dependency-in-kubernetes)
    * involved: CoreDNS on control plane nodes, telemetry overloading the control plane
    * impact: incidents described from January 2022 and May 2024
* [Root Cause Analysis for Render's Extended Service Disruption on 3/26/24 - Render - postmortem 2024](https://render.com/blog/root-cause-analysis-extended-service-disruption-3-26-24)
    * involved: unintended restart of all workloads, disk move rate limits
    * impact: platform-wide outage of up to 4 hours
* [API, ChatGPT & Sora Facing Issues - OpenAI - postmortem 2024](https://status.openai.com/incidents/01JMYB483C404VMPCW726E8MET)
    * involved: telemetry rollout, API server overload, DNS-based service discovery, locked out of control plane
    * impact: global outage
* [Incident Report: Dec 13th, 2023 - Railway - incident report 2023](https://blog.railway.com/p/2023-12-13-incident-report)
    * involved: GKE upgrade, metadata server overload, encryption requests
    * impact: new workloads could not be deployed for about 100 minutes
* [Clouds, caches and connection conundrums - incident.io - blog post 2023](https://incident.io/blog/clouds-caches-and-connection-conundrums)
    * involved: GKE migration, cache timeouts, too many parallel calls
    * impact: recurring failed requests
* [2023-03-08 Incident: Infrastructure connectivity issue affecting multiple regions - Datadog - postmortem 2023](https://www.datadoghq.com/blog/2023-03-08-multiregion-infrastructure-connectivity-issue/)
    * involved: automatic OS security update, systemd-networkd, Cilium, routes deleted
    * impact: multi-region outage, tens of thousands of nodes offline
* [You Broke Reddit: The Pi-Day Outage - Reddit - blog post 2023](https://www.reddit.com/r/RedditEng/comments/11xx5o0/you_broke_reddit_the_piday_outage/)
    * involved: Calico CNI, Upgrades, labels 
    * impact: global outage
* [How Do We Mitigate Memory Leak in Kubernetes with a One-liner Commit - Trendyol - blog post 2022](https://medium.com/trendyol-tech/how-do-we-mitigate-memory-leak-in-kubernetes-with-a-one-liner-commit-159fcdd21dac)
    * involved: memory leak, containerd, inactive memory, fluent-bit
    * impact: nodes going down in several clusters
* [How to Handle Kubernetes Health Checks - DoorDash - blog post 2022](https://careersatdoordash.com/blog/how-to-handle-kubernetes-health-checks/)
    * involved: readiness probes, backend dependency, Black Friday
    * impact: many pods removed from Service, increased latency
* [Service outage on a single GKE cluster, moving to multi-cluster (Japanese) - Nekoshita Yuki - blog post 2021](https://zenn.dev/nekoshita/articles/f8b0a38e5ee4e9)
    * involved: GKE, control plane IP rotation, automatic upgrades, root cause never found
    * impact: all nodes unavailable for hours, service down
* [Debugging Systems in the Cloud: MySQL, Kubernetes, and Cgroups - Shopify - blog post 2021](https://shopify.engineering/debugging-systems-cloud-mysql-kubernetes-cgroups)
    * involved: MySQL pods, Linux memory cgroup kernel bug
    * impact: slow pod startup and shutdown
* [That Old Certificate Expired and Started an Outage - Shopify - blog post 2021](https://shopify.engineering/that-old-certificate-expired-and-started-an-outage-this-is-what-happened-next)
    * involved: Let's Encrypt root expiry, deployment lock to avoid recycling pods
    * impact: outage in dependencies, wider outage narrowly avoided
* [How a couple of characters brought down our site - Skyscanner - blog post 2021](https://medium.com/@SkyscannerEng/how-a-couple-of-characters-brought-down-our-site-356ccaf1fbc3)
    * involved: Gitops, templating, namespace deletion
    * impact: global outage
* [Kubernetes and Site Reliability at N26 - N26 - blog post 2021](https://n26.com/en-eu/blog/kubernetes-and-site-reliability-at-n26-an-engineering-success-story)
    * involved: AWS NLB, Traefik, target health checks
    * impact: intermittent network timeouts
* [Incident review: Service outage on 25 October 2020 - GoCardless - incident report 2020](https://gocardless.com/blog/incident-review-service-outage-on-25-october-2020)
    * involved: Vault on Kubernetes, expired TLS certificate, cert-manager renewal not reloaded
    * impact: service outage, pods dying
* [Solving DNS lookup failures in Kubernetes - Findmypast - blog post 2020](https://tech.findmypast.com/k8s-dns-lookup/)
    * involved: DNS, DNAT race condition, Linux kernel, conntrack
    * impact: timeouts between services
* [10 More Weird Ways to Blow Up Your Kubernetes - Airbnb - KubeCon NA 2020](https://www.youtube.com/watch?v=4CT0cI62YHk)
    * involved: MutatingAdmissionWebhook, CPU Limits, OOMKill, kube2iam, HPA
    * impact: outages
* [Why we switched from fluent-bit to Fluentd in 2 hours - PrometheusKube - blog post 2020](https://prometheuskube.com/why-we-switched-from-fluent-bit-to-fluentd-in-2-hours) 
    * involved: fluent-bit, missing logs, Fluentd
    * impact: lost application logs in production
* [Make your services faster by removing CPU limits - Buffer - blog post 2020](https://erickhun.com/posts/kubernetes-faster-services-no-cpu-limits/)
    * involved: kops, CPU Limit, CPU throttling
    * impact: high latency
* [The case of the missing packet: An EKS migration tale - MindTickle - blog post 2020](https://yashmehrotra.com/post/2020-03-16-case-of-missing-packet/)
    * involved: EKS, AWS CNI Plugin,
    * impact: frequent connection failures when talking to services outside the cluster
* [Kubernetes Networking Problems Due to the Conntrack - loveholidays - blog post 2020](https://deploy.live/blog/kubernetes-networking-problems-due-to-the-conntrack/)
    * involved: GKE, conntrack, HAProxy
    * impact: high error rate on network-heavy services
* [DNS issues in Kubernetes. Public postmortem #1 - Preply - blog post 2020](https://medium.com/preply-engineering/dns-postmortem-e169efd45afd)
    * involved: conntrack, DNS, CoreDNS-autoscaler
    * impact: partial production outage
* [CPU limits and aggressive throttling in Kubernetes - Omio - blog post 2020](https://medium.com/omio-engineering/cpu-limits-and-aggressive-throttling-in-kubernetes-c5b20bd8a718)
    * involved: GKE, CPU Limit, CPU throttling
    * impact: high latency, errors
* [When GKE ran out of IP addresses - loveholidays - blog post 2020](https://deploy.live/blog/when-gke-ran-out-of-ip-addresses/)
    * involved: GKE, cluster autoscaler, HPA, Alias IP VPC (VPC Native)
    * impact: stuck deployment, blocked autoscaling of both pods and nodes  
* [We Found (and Fixed) 2 Linux Kernel Bugs When Testing a Kubernetes Operator - PingCAP - blog post 2019](https://pingcap.com/blog/try-to-fix-two-linux-kernel-bugs-while-testing-tidb-operator-in-k8s/)
    * involved: TiDB Operator, kernel memory accounting leak, network device reference count leak
    * impact: new pods failing to start during testing
* [Debugging network stalls on Kubernetes - GitHub - blog post 2019](https://github.blog/engineering/infrastructure/debugging-network-stalls-on-kubernetes/)
    * involved: Linux kernel, packet processing, pod networking, migration to Kubernetes
    * impact: intermittent network latency
* [Unthrottled: Fixing CPU Limits in the Cloud - Indeed - blog post 2019](https://engineering.indeedblog.com/blog/2019/12/unthrottled-fixing-cpu-limits-in-the-cloud/)
    * involved: CPU limits, CFS quota, Linux kernel 4.18, throttling
    * impact: tail latency over two seconds
* [Intermittent delays in Kubernetes - MindTickle - blog post 2019](https://medium.com/techmindtickle/intermittent-delays-in-kubernetes-e9de8239e2fa)  
    * involved: kops, conntrack DNAT/SNAT, libc, musl
    * impact: intermittent delays in interval of 5 seconds in DNS lookups for HTTP/1.1 and HTTP/2
* [10 Weird Ways to Blow Up Your Kubernetes - Airbnb - KubeCon NA 2019](https://www.youtube.com/watch?v=FrQ8Lwm9_j8)
    * involved: sidecars, DaemonSet, image registry, JVM, HPA
    * impact: outages
* [Did Kubernetes Make My p95s Worse? - Airbnb - KubeCon NA 2019](https://www.youtube.com/watch?v=QXApVwRBeys)
    * involved: CPU Limit, CPU Throttling, DNS
    * impact: high latency
* [How we failed to integrate Istio into our platform - Exponea - blog post 2019](https://medium.com/@jakubkulich/sailing-with-the-istio-through-the-shallow-water-8ae81668381e)
    * involved: Istio, GKE, proxy injection
    * impact: stopped Istio rollout, developers' time spent
* [Kubernetes made my latency 10x higher - Adevinta - blog post 2019](https://srvaroa.github.io/kubernetes/migration/latency/dns/java/aws/microservices/2019/10/22/kubernetes-added-a-0-to-my-latency.html)
    * involved: KIAM, DNS, AWS IAM, latency
    * impact: service showing up to x10 higher latencies compared to a deployment in EC2
* [A Kubernetes failure story (dex) - anonymous Fullstaq client - Dutch kubernetes meetup slides 2019-06](https://pieterlange.github.io/failure-stories/2019-06.dex.html)
    * involved: etcd, apiserver, dex, custom resources
    * impact: broken control plane on production with no access to o11y due to broken authentication system, no actual business impact
* [How A Cryptocurrency Miner Made Its Way onto Our Internal Kubernetes Clusters - JW Player - Medium post March 2019](https://medium.com/jw-player-engineering/how-a-cryptocurrency-miner-made-its-way-onto-our-internal-kubernetes-clusters-9b09c4704205)
    * involved: Weave Scope, public AWS ELB
    * impact: security issue, cryptominer stealing compute power
* [A Kubernetes crime story - Prezi - blog post 2019](https://engineering.prezi.com/https-engineering-prezi-com-a-kubernetes-crime-story-2e8d75a77630)
    * involved: AWS EKS, SNAT, conntrack, Amazon VPC CNI plugin
    * impact: delay of 1-3 seconds for outgoing TCP connections
* [Postmortem: New K8s workers unable to join cluster - FREE NOW - postmortem 2019](https://github.com/freenowtech/postmortems/blob/master/2019-09-19%20-%20New%20K8s%20workers%20unable%20to%20join%20cluster.pdf)
    * involved: AWS spot instances, kops, CentOS, container-selinux
    * impact: insufficient cluster capacity in testing environments, failed deployments in production and staging environments
* [How a simple admission webhook lead to a cluster outage - Jetstack - blog post 2019](https://web.archive.org/web/20230321015918/https://blog.jetstack.io/blog/gke-webhook-outage)
    * involved: ValidatingWebhookConfiguration, GKE node auto-repair
    * impact: prolonged downtime of non-prod environment, nodes lost, failed master upgrade
* [Post Mortem: Kubernetes Node OOM - Blue Matador - blog post 2019](https://www.bluematador.com/blog/post-mortem-kubernetes-node-oom)
    * involved: AWS, SystemOOM, EBS, fluentd-sumologic, no resource requests/limits
    * impact: unknown, Pods killed
* [Kubernetes’ dirty endpoint secret and Ingress - Ravelin - blog post 2019](https://philpearl.github.io/post/k8s_ingress/)
    * involved: GKE, Ingress, replication controller, SIGTERM, "graceful shutdown"
    * impact: occasional 502 errors
* [How a Production Outage Was Caused Using Kubernetes Pod Priorities - Grafana Labs 2019](https://grafana.com/blog/2019/07/24/how-a-production-outage-was-caused-using-kubernetes-pod-priorities/)
    * involved: Pod priorities
    * impact: cascading Pod evictions
* [Moving to Kubernetes: the Bad and the Ugly - Xing - ContainerDays EU 2019](https://www.youtube.com/watch?v=MoIdU0J0f0E)
    * involved: nginx Ingress, network interrupts, conntrack, frozen CronJob, PLEG, stuck controllers
    * impact: lost requests, response time jumps, not ready nodes
* [Kubernetes Failure Stories, or: How to Crash Your Cluster - Zalando - ContainerDays EU 2019](https://www.youtube.com/watch?v=LpFApeaGv7A)
    * involved: AWS IAM, Kubelet, `--kube-api-qps`, Skipper-Ingress, AWS, `OOMKill`, CronJob, CoreDNS, CPU throttling
    * impact: build errors, production outages
* [Build Errors of Continuous Delivery Platform - Zalando - postmortem 2019](https://github.com/zalando-incubator/kubernetes-on-aws/blob/dev/docs/postmortems/jun-2019-kubelet-qps.md)
    * involved: AWS IAM, Kubelet, kube2iam, `--kube-api-qps`
    * impact: build errors
* [10 Ways to Shoot Yourself in the Foot with Kubernetes, #9 Will Surprise You - Datadog - KubeCon Barcelona 2019](https://www.youtube.com/watch?v=QKI-JRs2RIE)
    * involved: CoreDNS, `ndots:5`, IPVS conntrack, `imagePullPolicy: Always`, DaemonSet, NAT instances, `latest` tag, API server `OOMKill`, kube2iam, cluster-autoscaler, PodPriority, audit logs, `spec.replicas`, AWS ASG rebalance, CronJob, Pod toleration, zombies, `readinessProbe.exec`, cgroup freeze, kubectl
    * impact: unknown, API server outage, pending pods, slow deployments
* [How Spotify Accidentally Deleted All its Kube Clusters with No User Impact - Spotify - KubeCon Barcelona 2019](https://www.youtube.com/watch?v=ix0Tw8uinWs)
    * involved: GKE, cluster deletion, browser tabs, Terraform, global state file, git PRs, GCP permissions
    * impact: no impact on end users
* [Kubernetes Failure Stories - Zalando - KubeCon Barcelona 2019](https://www.youtube.com/watch?v=6sDTB4eV4F8)
    * involved: Skipper-Ingress, AWS, `OOMKill`, high latency, CronJob, CoreDNS, `ndots:5`, etcd, CPU throttling
    * impact: multiple production outages
* [Oh Sh\*t! The Config Changed! - Pusher - KubeCon Barcelona 2019](https://www.youtube.com/watch?v=8P7-C44Gjj8)
    * involved: AWS, nginx, ConfigMap change
    * impact: production outage
* [Misunderstanding the behaviour of one templating line - Skyscanner - blog post 2019](https://medium.com/@SkyscannerEng/misunderstanding-the-behaviour-of-one-templating-line-and-the-pain-it-caused-our-k8s-clusters-a420f30a99f1)
    * involved: HAProxy-Ingress, Service VIPs, Golang templating
    * impact: Significantly increased latency, 5XXs thrown from some services
* [How to kill the Algolia dashboard during Black Friday or How not to use Kubernetes - Algolia - Algolia Search Party 2019](https://www.youtube.com/watch?v=Fjyg7cxRZQs&list=PLuHdbqhRgWHJg9eOFCl5dgLvVjd_DFz8O&index=3&t=0s)
    * involved: GKE, Jobs, overload
    * impact: high latency, timeouts
* [All pods scheduled to same failing host - Moonlight - postmortem 2019](https://updates.moonlightwork.com/outage-post-mortem-87370)
    * involved: Google Kubernetes Engine, scheduler, anti-affinity rules
    * impact: major production outage, 100% traffic loss
* [The shipwreck of GKE Cluster Upgrade - loveholidays - blog post 2019](https://deploy.live/blog/the-shipwreck-of-gke-cluster-upgrade/)
    * involved: GCP Ingress, GKE Cluster, nodes
    * impact: critical drop in pod availability, loss of ingress, 2 hour maintenance lasting 7 hours
* [Breaking Kubernetes: How We Broke and Fixed our K8s Cluster - Civis Analytics - blog post 2019](https://medium.com/civis-analytics/https-medium-com-civis-analytics-breaking-kubernetes-how-we-broke-and-fixed-our-k8s-cluster-adfa6fbade61)
    * involved: AWS, kops, large clusters, batch jobs infrastructure, Datadog, API server, DNS, CPU throttling
    * impact: production outage
* [Let's talk about Failures with Kubernetes - Zalando - Hamburg meetup 2019](https://www.slideshare.net/try_except_/lets-talk-about-failures-with-kubernetes-hamburg-meetup)
    * involved: AWS, `NotReady` nodes, ELB dynamic IPs, Ingress, API server, CronJob, CoreDNS, `OOMKill`, kubelet memory leak, CPU throttling
    * impact: production outages
* [Total DNS outage in Kubernetes cluster - Zalando - postmortem 2019](https://github.com/zalando-incubator/kubernetes-on-aws/blob/dev/docs/postmortems/jan-2019-dns-outage.md)
    * involved: AWS, DNS, CoreDNS, `OOMKill`, `ndots:5`, HTTP retries
    * impact: production outage
* [Maximize learnings from a Kubernetes cluster failure - NU.nl - blog post 2019](https://www.tibobeijen.nl/2019/02/01/learning-from-kubernetes-cluster-failure/)
    * involved: AWS, `NotReady` nodes, `SystemOOM`, Helm, ElastAlert, no resource limits set
    * impact: user experience affected for internally used tools and dashboards
* [Kubernetes Load Balancer Configuration - Beware when draining nodes - DevOps Hof - blog post 2019](https://web.archive.org/web/20210326194526/https://www.devops-hof.de/kubernetes-load-balancer-konfiguration-beware-when-draining-nodes/)
    * involved: GCP Load Balancer, `externalTrafficPolicy`, ingress-nginx
    * impact: total ingress traffic outage
* [On Infrastructure at Scale: A Cascading Failure of Distributed Systems - Target - Medium post January 2019](https://medium.com/@daniel.p.woods/on-infrastructure-at-scale-a-cascading-failure-of-distributed-systems-7cff2a3cd2df)
    * involved: on-premise, Kafka, large cluster, Consul, Docker daemon, high CPU usage
    * impact: development environment outage
* [Debugging TCP socket leak in a Kubernetes cluster - Hasura - blog post 2018](https://hasura.io/blog/debugging-tcp-socket-leak-in-a-kubernetes-cluster-99171d3e654b)
    * involved: TCP memory limit (tcp_mem), socket leak
    * impact: recurring loss of connectivity between certain pods
* [Found severe Azure Kubernetes Bug but ain't even got a lousy T-Shirt - 5π Consulting - blog post 2018](https://5pi.de/2018/02/17/found-severe-azure-kubernetes-bug-and-aint-even-got-a-lousy-t-shirt/)
    * involved: Azure, PersistentVolume claims, VHD files in Blob Storage, cloud provider integration
    * impact: volume disks downloadable without authentication
* [5 - 15s DNS lookups on Kubernetes? - Quentin Machu - blog post 2018](https://blog.quentin-machu.fr/2018/06/24/5-15s-dns-lookups-on-kubernetes/)
    * involved: DNS, conntrack race, Linux kernel
    * impact: DNS lookups taking 5 to 15 seconds
* [How NOT to do Kubernetes - Sr.SRE Medya Ghazizadeh - Google - Cloud Native Meetup Sep 2018](https://www.youtube.com/watch?v=V0DVkrHf08k)
    * involved: public container registery, ingress wild card, image size, replica count, 12factor
    * impact: security, stablity of clusters.
* [Running Kubernetes in Production: A Million Ways to Crash Your Cluster - Zalando - DevOpsCon Munich 2018](https://www.slideshare.net/try_except_/running-kubernetes-in-production-a-million-ways-to-crash-your-cluster-devopscon-munich-2018)
    * involved: AWS, Ingress, CronJob, etcd, flannel, Docker, CPU throttling
    * impact: production outages
* [Outages? Downtime? - Veracode - blog post 2018](https://web.archive.org/web/20190607142507/https://sethmccombs.github.io/work/2018/12/03/Outages.html)
    * involved: AWS, AWS IAM, region migration, kubespray, Terraform, pod CIDR
    * impact: QA/dev cluster outage
* [NRE Labs Outage Post-Mortem - NRE Labs - blog post 2018](https://keepingitclassless.net/2018/12/december-4-nre-labs-outage-post-mortem/)
    * involved: GCP, kubeadm, etcd, Terraform, `livenessProbe`
    * impact: production outage
* [A Perfect DNS Storm - Toyota Connected - blog post 2018](https://www.adammargherio.com/a-perfect-dns-storm/)
    * involved: Azure, DNS, `ndots:5`, Alpine musl libc
    * impact: DNS resolution failures
* [Kubernetes and the Menace ELB, the tale of an outage - Turnitin - blog post 2018](https://itnext.io/kubernetes-and-the-menace-elb-the-tale-of-an-outage-c00bef678fc0)
    * involved: AWS, kube-aws, ELB dynamic IPs, API server, kubelet, `NotReady` nodes
    * impact: 15 minutes cluster outage
* [Moving the Entire Stack to K8s Within a Year – Lessons Learned - ThredUP - DevOpsStage 2018](https://www.youtube.com/watch?v=tA8Sr3Nsx1I)
    * involved: AWS, kops, HAProxy, `livenessProbe`, DNS, too many open files
    * impact: unknown outages, DNS errors
* [AirMap Platform Service Outage - AirMap - incident report 2018](https://www.airmap.com/incident-180719/)
    * involved: Azure, `NotReady` nodes, kubelet PLEG, CNI
    * impact: production AirMap platform outage
* [Anatomy of a Production Kubernetes Outage - Monzo - KubeCon Europe 2018](https://www.youtube.com/watch?v=OUYTNywPk-s)
    * involved: AWS, etcd, Linkerd, `NullPointerException`, gRPC client, services without endpoints, incompatible Kubernetes API change
    * impact: production ledger/platform outage
* [Stories from the Playbook - Google - KubeCon Europe 2018](https://youtu.be/N2JUGnwinbQ)
    * involved: GKE, etcd, Docker daemon, Image registry, dnsmasq vulnerabilities
    * impact: production outage
* [101 Ways to "Break and Recover" Kubernetes Cluster - Oath/Yahoo - KubeCon Europe 2018](https://www.youtube.com/watch?v=likHm-KHGWQ)
    * involved: on-premise, namespace deletion, domain name collision, `NotReady` nodes, etcd empty dir, TLS certificate refresh, DNS issues, OOM
    * impact: unknown cluster outages
* [Experiences with running PostgreSQL on Kubernetes - Gravitational - blog post 2018](https://gravitational.com/blog/running-postgresql-on-kubernetes/)
    * involved: PostgreSQL, streaming replication
    * impact: data loss
* [Understanding Linux Container Scheduling - Squarespace - blog post 2017](https://engineering.squarespace.com/blog/2017/understanding-linux-container-scheduling)
    * involved: Java services, cgroups, CPU quotas, migration to Kubernetes
    * impact: performance problems under CPU limits
* [101 Ways to Crash Your Cluster - Nordstrom - KubeCon North America 2017](https://www.youtube.com/watch?v=xZO9nx6GBu0)
    * involved: AWS, `NotReady` nodes, OOM, eviction thresholds, ELB dynamic IPs, kubelet, cluster autoscaler, etcd split
    * impact: full production cluster outage, other outages
* [Major Outage: Current account payments may fail - Monzo - Monzo Community post 2017](https://community.monzo.com/t/resolved-current-account-payments-may-fail-major-outage-27-10-2017/26296/95)
    * involved: AWS, etcd, Linkerd, `NullPointerException`, services without endpoints
    * impact: major production outage, full platform outage, current account payments fail
* [Fallacies of Distributed Computing with Kubernetes on AWS - Zalando - AWS User Group Hamburg October 2017](https://www.slideshare.net/RaffaeleDiFazio/fallacies-of-distributed-computing-with-kubernetes-on-aws)
    * involved: AWS, unhealthy nodes, Ingress, CronJob
    * impact: production outage
* [Search and Reporting Outage - Universe - incident report 2017](http://status.universe.com/incidents/115n3vxqwzcf)
    * involved: Job, `RestartPolicy`, consume node resources
    * impact: production Universe search and reporting outage
* [Our First Kubernetes Outage - Saltside - blog post 2017](https://engineering.saltside.se/our-first-kubernetes-outage-c6b9249cfd3a)
    * involved: AWS, kops, Helm, `NotReady` nodes, resource exhaustion
    * impact: nonproduction cluster outage
* [Our Failure Migrating to Kubernetes - Saltside - blog post 2017](https://archive.ph/lxo0h)
    * involved: AWS, kops, ELB, `BackendConnectionErrors`, `LoadBalancer` service
    * impact: aborted application migration
* [SaleMove US System Issue - SaleMove - incident report 2017](https://status.salemove.com/incidents/xf6cr710yrzn)
    * involved: AWS, ELB dynamic IPs, DNS `A` record for master, API server
    * impact: production issues with SaleMove US System

# Why

Kubernetes is a fairly complex system with many moving parts.
Its ecosystem is constantly evolving and adding even more layers (service mesh, ...) to the mix.
Considering this environment, we don't hear enough real-world horror stories to learn from each other!
This compilation of failure stories should make it easier for people dealing with Kubernetes operations (SRE, Ops, platform/infrastructure teams) to
learn from others and reduce the unknown unknowns of running Kubernetes in production.
For more information, [see the blog post](https://srcco.de/posts/kubernetes-failure-stories.html).

# Contributing

Please help the community and **[share a link to your failure story by opening a Pull Request!](https://github.com/dkhorasanizadeh/kubernetes-failure-stories/edit/master/README.md)**
Failure stories can be anything like blog posts, conference/meetup talks, incident postmortems, tweetstorms, ...

This is a fork of [Henning Jacobs' Kubernetes Failure Stories](https://codeberg.org/hjacobs/kubernetes-failure-stories), who created and compiled the original list.

# Thanks

Thanks to all contributors and everybody who writes public Kubernetes postmortems! 👏

Thanks to [Joe Beda](https://twitter.com/jbeda) for contributing his domain k8s.af for this project! 👏

# Section 2: Core Infrastructure - Monitoring and Early Detection

The core infrastructure of a QA architecture supports a quality-first culture.
It also keeps the development processes smooth. It includes the tools, systems,
and practices for continuous deployment, continuous monitoring, and early
detection of problems. A good infrastructure lets you find problems before they
occur in production. It also keeps the system secure and helps you deliver
high-quality products.

## 2.1 From "Reactive" to "Proactive"

Many organizations use reactive monitoring. They correct problems only after the
problems occur. Then the response is slow, customers are dissatisfied, and
security breaches can occur. A quality-first culture needs a proactive approach.
Find problems early. Then you can prevent incidents and keep the system stable
and secure.

**Integration and Collaboration:** Put monitoring and problem detection into the
development processes. Also make sure that teams work together. Make the tools,
practices, and workflows agree with the development lifecycle. Then you can find
and correct problems early. Teams can also share knowledge and best practices
more easily. This makes the system more reliable and more secure.

## 2.2 Key Practices and Tools

Use these practices and tools to make a good core infrastructure for monitoring
and early detection of problems.

**Continuous Deployments:** Continuous deployment lets you change production
frequently and reliably. It decreases human error and makes releases simpler.
With real-time monitoring, you can roll back quickly when necessary.

- **Quick Tips and Sample Tooling:**
  - **Automate your deployment pipeline:** Jenkins, GitLab CI/CD, CircleCI.
  - **Use blue-green deployments:** Switch between two identical production
    environments to decrease downtime.
  - **Monitor deployments in real time:** Datadog, New Relic, Prometheus.
  - **Use feature flags:** Control feature releases and test with a small group
    of users. **Remember:** Do not use feature flags as your primary test
    strategy.
  - **Automate rollbacks:** Revert changes quickly when a failure occurs.
  - **Write a changelog and release notes:** Record changes and updates. Then
    all persons know what changed.

**Continuous Monitoring:** Continuous monitoring records the performance,
availability, and security of the system in real time. With it, you can find
problems and anomalies early and troubleshoot them.

- **Quick Tips and Sample Tooling:**
  - **Set up monitoring dashboards:** Grafana, Kibana, Splunk.
  - **Monitor key performance indicators (KPIs):** Response time, error rate,
    throughput, resource use.
  - **Collect all logs in one location:** ELK Stack, Sumo Logic, Graylog.
  - **Use tracing and profiling tools:** Jaeger, Zipkin, OpenTelemetry; YourKit,
    VisualVM, JProfiler.
  - **Automate incident response:** PagerDuty, OpsGenie, VictorOps.

**Observability:** Monitoring tells you _that_ a problem occurs. Observability
tells you _why_ it occurs. A full observability strategy uses three signals
together:

- **Logs**: Structured records of single events, each with a time stamp. They
  are necessary to find the root cause after an incident.
- **Metrics**: Numbers that you measure and collect over time, for example
  latency, error rate, and throughput. They are the source for dashboards, SLOs,
  and alert limits.
- **Traces**: Full records of one request as it moves through distributed
  services. They show which component in a chain caused latency or a failure.

If you do not have all three signals, you cannot see all of the problem. Metrics
show the spike. Traces show where in the call graph the spike occurred. Logs
show what the system did at that time.

- **Quick Tips and Sample Tooling:**
  - **Use one observability platform for all signals:** Datadog, Honeycomb,
    Grafana Stack (Loki + Tempo + Mimir).
  - **Use OpenTelemetry for instrumentation:** It does not depend on one vendor.
    One SDK covers logs, metrics, and traces.
  - **Define SLOs and error budgets:** Connect your observability data to
    specific reliability targets that all of the team can understand.
  - **Connect the signals:** Make sure that your tools let you go from a metric
    spike to the related traces, and then to the logs, in one workflow.

**Error Tracking and Alerting:** Error tracking and alerts help you find,
prioritize, and correct problems quickly. They also show root causes, error
trends, and areas to improve.

- **Quick Tips and Sample Tooling:**
  - **Use error tracking tools:** Sentry, Rollbar, Raygun.
  - **Set up alert rules:** Use the severity, frequency, and impact of the
    error.
  - **Automate error resolution:** Rollbar Deploy Tracking, Sentry Releases,
    Raygun Real User Monitoring.
  - **Examine error trends:** Find problems that occur again and areas to
    improve.
  - **Connect error tracking with monitoring:** Compare errors with performance
    metrics and logs.

**Static Code Analysis and Security Scanning:** These tools find
vulnerabilities, code smells, and quality problems early in development. They
also make sure that people obey the coding standards. This improves the quality
and the security of the code.

- **Quick Tips and Sample Tooling:**
  - **Do static code analysis:** SonarQube, CodeClimate, ESLint.
  - **Do security scans:** OWASP ZAP, Burp Suite, Checkmarx.
  - **Put security checks in the CI/CD pipelines:** Automate code analysis and
    scans.
  - **Use secure coding practices:** Give training and guidelines about common
    vulnerabilities.
  - **Monitor security alerts and advisories:** Know about new patches and
    vulnerabilities.
  - **Do security reviews and audits:** Penetration tests, threat models,
    security assessments.

**Environment Parity:** Keep the development, test, and production environments
the same. This decreases the number of problems that occur only in one
environment.

- **Key Considerations:**

  - **Development Environments:** Make them almost the same as production. This
    decreases integration problems.
  - **On-Demand Environments (Dev-X):** Give developers, designers, testers, and
    QAs isolated environments that they can start easily. They use these
    environments to develop and test features.
  - **Rethinking Staging:** Some teams have strong environment parity. They have
    good dev-x environments for acceptance tests and full automated coverage,
    with integration and regression tests. For these teams, a long-lived staging
    environment often adds work but does not add safety. Small and frequent
    releases, tested in dev-x environments that are almost the same as
    production, can replace staging cycles of days or weeks. Use them together
    with canary releases or blue/green deployments. **But** this is not correct
    for all teams. Some teams can still need a dedicated pre-production stage.
    Examples are regulated industries (finance, healthcare), complex data
    migrations, and systems where partners must give approval. The goal is an
    intentional design of the environments. Do not remove staging as a rule.
    Make sure that each environment in your pipeline has a clear value.

    A shared staging environment also makes E2E tests less reliable. Parallel
    runs from many pipelines add load that real users never make. Also, each
    deployment of each team changes the system under the tests. If you keep E2E
    tests on a shared staging environment, do these steps:

    - Run only one E2E pipeline at a time.
    - When a maintenance page shows, stop the test quickly with a clear message.
      Do not retry.
    - Use the first-attempt success rate as the health signal.

    A better solution is to run E2E tests on an ephemeral environment that the
    pipeline owns.

  - **Partner Integration Environments:** Dedicated environments where partners
    connect and test their systems with your systems.
  - **Tooling:** Docker, Kubernetes, Terraform, Vagrant, CloudFormation.

**Chaos Engineering:** Cause controlled failures in your systems. Then you can
find weak areas and make the systems more resilient.

- **Key Considerations:**
  - **Planned Experiments:** Design experiments for specific failure types.
  - **Monitoring and Analysis:** Monitor the system during the experiments to
    find vulnerabilities.
  - **Blast Radius Control:** Limit the effect of each experiment. This prevents
    large outages.
  - **Tooling:** Chaos Monkey, Gremlin, LitmusChaos.

**Ephemeral Test Environments:** Use containers and automation to make and
remove test environments when necessary. This keeps the environments consistent
and decreases the work to maintain them.

- **Key Considerations:**
  - **Containerization:** Docker, Kubernetes.
  - **Infrastructure as Code:** Terraform, Ansible, CloudFormation.
  - **Automated Provisioning:** Scripts and tools that make and remove
    environments automatically.

**Test Data Management:** Control the test data in ephemeral environments
efficiently.

- **Key Considerations:**

  - **Data Generation:** Use tools and techniques that make realistic test data.
  - **Data Masking:** Hide or anonymize sensitive data to protect it.
  - **Data Subsetting:** Make smaller datasets that represent the full data.
  - **Data Versioning:** Record changes to the test data. Then you can go back
    to a previous version when necessary.
  - **Seed, do not search:** In a shared environment, do not let tests search
    for "a product that is correct by chance". Before the run, use the API to
    make the data that the test needs. Then give the IDs to the test.
  - **One result for each seed:** Record if each seed is usable. If one seed
    fails, skip only the tests that use it. Send an alert about that seed.
  - **Fresh over persistent:** When you use the same seeds in many runs, you
    save time. But data such as stock and prices changes. Use fresh seeds,
    unless you can make sure that the old seeds are correct before each run.
  - **Dedicated test accounts:** Use email addresses and phone numbers that
    exist only for tests. Do not use the accounts of real users or employees.
  - **Automatic cleanup:** Remove the test data after each run. Also run a
    scheduled cleanup, because a run that stops early leaves data behind.
  - **Email, SMS, and one-time passwords (OTP):** Select the first option that
    your system supports:
    1. Read the code or the message through an API of your test environment.
       Make sure that this API is not available in production.
    2. Send the messages to a mock inbox, for example Inbucket or Mailpit.
    3. Use the API of a real provider, for example Gmail or Twilio. This option
       is the slowest, and it depends on an external system.

  Section [3.5.1](./automations.md#351-example-one-user-three-roles) shows how
  test code makes its own data.

**Access to Protected Environments:** Many test environments are behind an
identity-aware proxy (IAP). The proxy examines the identity of each request
before the request gets to the application. Automated tests have no person who
can log in. Thus the pipeline must give them an identity. Table 2-1 shows the
steps for Google Cloud IAP and the owner of each step.

**Table 2-1.** Access through Google Cloud IAP

<!-- markdownlint-disable MD013 -->

| Step | Action                                                                              | Owner         |
| ---- | ----------------------------------------------------------------------------------- | ------------- |
| 1    | Make a service account for the tests. Give it access to the protected application.  | SRE or DevOps |
| 2    | Connect the CI system to the service account with Workload Identity Federation.     | SRE or DevOps |
| 3    | Get an ID token. Use the OAuth client ID of the proxy as the audience of the token. | Pipeline      |
| 4    | Send the token in the `Proxy-Authorization` header as `Bearer <token>`.             | Test code     |

<!-- markdownlint-enable MD013 -->

- **Key Considerations:**
  - **Do not store keys:** With Workload Identity Federation, the pipeline does
    not need a service account key. A key that does not exist cannot leak.
  - **Keep the two identities separate:** `Proxy-Authorization` is for the
    proxy. `Authorization` stays available for the user of the application.
  - **Send the token only to your application:** In browser tests, add the
    header only to requests for the protected origin. If you add it to all
    requests, third-party services also get the token.
  - **Plan for the end of the token:** An ID token is valid for one hour. Get a
    new token for each pipeline job, and do not write the token to the logs.

**Disaster Recovery and Business Continuity:** Prepare for unexpected events and
respond to them. This decreases downtime and protects important data. It also
keeps the system resilient and lets the business continue.

- **Quick Tips and Sample Tooling:**
  - **Define recovery objectives and priorities:** Find the important systems
    and their dependencies.
  - **Write recovery plans and playbooks:** Write the steps, procedures, and
    responsibilities.
  - **Do disaster recovery drills:** With the SRE team, simulate incidents and
    test the recovery plans.
  - **Automate recovery procedures:** AWS CloudFormation, Terraform, Ansible.
  - **Monitor recovery metrics and performance:** RTO, RPO, MTTR.

**On-Call Practices and Incident Response:** Tools like PagerDuty send alerts to
the correct person. But the process around the tools decides if you correct an
incident quickly or if the outage continues for a long time. A clear on-call
culture is as important as the monitoring infrastructure.

- **Key Considerations:**
  - **Runbooks:** Write a runbook for each important alert. A runbook is a short
    document with steps. It tells you what the alert means, how to examine it,
    and how to correct the problem. Runbooks make the work easier at 3 a.m. They
    also make handoffs between engineers faster.
  - **On-call rotations:** Share the on-call duty equally in the team. This
    prevents burnout. Make the rotations predictable and write them down. Give
    clear handoff notes at each change of person.
  - **Escalation paths:** Define who gets the first page. Define who gets the
    problem next if the first person cannot correct it. Also define when to call
    leadership or external vendors. If the escalation is not clear, decisions
    are slow during important incidents.
  - **Incident severity levels:** Agree on one severity scale for all teams, for
    example P1 to P4. Then teams know the response time and the communication
    frequency for each level.
  - **Post-incident reviews:** After each important incident, do a review
    without blame. Record the timeline, the causes, and the actions. This
    connects back to the culture of continuous improvement in Pillar 1.
  - **Tooling:** Grafana Alerting, PagerDuty, OpsGenie, Incident.io,
    FireHydrant.

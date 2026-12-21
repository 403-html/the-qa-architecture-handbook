# Section 3: Automations - confidence at scale

In a QA architecture, automations are an important component. They let teams
increase their confidence in the quality of their products as the products grow.
When you use many types of automated processes and tests, you can make sure that
your software has high quality, correct function, and good performance. This
section tells you about the important parts of automations. It also gives
practical advice to use them well.

## 3.1 Why automations matter

Development environments change constantly and quickly. Manual work cannot keep
the same speed as these changes. Automation makes the development process
faster. It also decreases human error and gives results that are consistent and
reliable. Automate repetitive tasks, for example tests, deployments, and
monitoring. Then teams can do more strategic and creative work, and the quality
of the products increases. These are the important advantages of automation:

- **Faster feedback**: You can run automated tests quickly and frequently. They
  tell you about the quality of the code immediately.
- **More test coverage**: Automated tests can cover many scenarios and edge
  cases. Some of these are difficult to test manually.
- **Consistent results**: Automated processes run each test in the same way each
  time. This decreases the risk of human error.
- **Less human error**: Automation removes manual steps. This decreases the risk
  of human error and makes the test results accurate.
- **More efficiency**: Automation does tasks faster and more reliably than
  manual processes. This saves time and effort.
- **Time for strategic work**: When you automate repetitive tasks, teams have
  more time for strategic work. Examples are exploratory testing, test plans,
  and the analysis of test results.
- **Scalability**: Automation lets teams test on many environments, platforms,
  and configurations. The quality stays the same on all of them.
- **Long-term savings**: At the start, an automation setup needs an investment.
  Over time, you get less test time, faster delivery to the market, and better
  product quality.

## 3.2 Types of automations

There are two main types of automations: process automations and test
automations. Both types are important. They make the software development
process efficient and reliable, and they keep the quality high.

### Process automations

Process automations make the development process simpler and better. They
automate repetitive tasks and workflows. These automations remove manual steps
from routine tasks. Thus teams save time, make fewer errors, and work more
efficiently. Examples of process automations are:

- **Continuous integration (CI)**: Automatically merge code changes into a
  shared repository, run automated tests, and give feedback to developers
  immediately.
- **Continuous deployment (CD)**: Automatically deploy code changes to
  production or staging environments. Then you can release new features quickly
  and reliably.
- **Release management**: Automatically manage and coordinate software releases.
  This includes versions, tags, and deployments.
- **Infrastructure as code (IaC)**: Use code to make and manage infrastructure
  resources automatically. Then teams can deploy and scale applications more
  efficiently.
- **Monitoring and alerting**: Automatically monitor applications and
  infrastructure. Find problems and tell the teams before the problems have an
  effect on users.
- **Security scanning**: Automatically scan the codebase for security
  vulnerabilities. Then you can find and correct security problems.
- **Documentation generation**: Automatically make documentation, for example
  API documentation, user guides, and release notes. This keeps the data current
  and consistent.
- **Environment setup and teardown**: Automatically make and remove test
  environments. Then teams can get and release resources quickly when necessary.
- **Task automation**: Automate routine tasks, for example code reviews, issue
  triage, and test case generation. This makes teams more productive and
  decreases manual work.

### Test automations

Test automations automate the test process. They make sure that the software has
the necessary quality. Automated tests can cover many scenarios. Unit tests
examine single components. End-to-end tests examine the function of all of the
system. Examples of test automations are:

- **Unit tests**: Automated tests that examine the behavior of single components
  or modules in isolation.
- **Integration tests**: Automated tests that examine the interactions between
  different components or services in the system.
- **API tests**: Automated tests that examine the function and performance of
  APIs. Examples are RESTful APIs, GraphQL endpoints, and web services.
- **Performance tests**: Automated tests that measure the performance and
  scalability of the application under different loads.
- **Security tests**: Automated tests that find security vulnerabilities, for
  example SQL injection, cross-site scripting, and authentication problems.
- **Accessibility tests**: Automated tests that examine if users with
  disabilities can use the application. They also make sure that the application
  obeys accessibility standards.
- **End-to-end tests**: Automated tests that simulate the actions of a user in
  the application. They cover many components and workflows, and they examine
  the full function from start to end.

#### Select the correct test automation strategy

For test automations, select a strategy that agrees with your goals, resources,
and limits. Common test automation strategies are:

- **Test pyramid**: This strategy has many unit tests at the base. Above them
  are fewer integration tests. At the top are even fewer end-to-end tests. You
  test the application at different levels, and you get a good balance between
  coverage and speed.
- **Trophy model**: This strategy gives priority to the test cases with the most
  value. These cases have the most business value or cover the most important
  functions. You find and automate the scenarios that are necessary for the
  success of the application. Usually, most tests are integration tests and unit
  tests. End-to-end tests cover only the most important paths.
- **Ice cream cone model**: This strategy has many end-to-end tests. Below them
  are fewer integration tests. At the bottom are even fewer unit tests. The
  focus is on the full function of the application, with fewer tests at the
  lower levels. This strategy is correct for an MVP, where the important paths
  must operate correctly. But do not use it as a long-term strategy.

  The cone is also correct as a short-term step in a mature product. Sometimes
  you find a gap in the coverage of important business behavior. And the teams
  do not have time to close the gap at the correct layer. Then E2E tests give
  you coverage quickly. First get business coverage, then move the tests to the
  correct layer. Make the exit part of the plan:

  - **Record why each test is at the E2E level.** For example: "There is no
    component test for the price box at this time."
  - **Examine the gap again when the lower layers have more tests.** Then move
    the check down and delete the E2E version.
  - **Monitor the cost while you have the cone.** Each new E2E test increases
    the run time, the flaky rate, and the load on the shared environment.

#### E2E as a temporary layer

Many teams think that end-to-end tests are the last safety net, and that each
product must keep them. But an E2E suite is expensive. It depends on a shared
environment, on live data, and on each service in the path. When the lower
layers are strong, most E2E checks only do again what the lower layers do. The
E2E checks are also slower and less reliable.

Use E2E as a temporary layer. It covers only what the lower layers cannot cover
**yet**. Remove an E2E check when all of these conditions are true for the code
that it covers:

- **Changed code has full coverage**: A diff coverage gate stops the merge
  request if the coverage is not sufficient. For example, the gate can require
  100% of the changed lines and branches.
- **Tests can fail**: Mutation tests show that the tests find changes in the
  code. The tests must do more than only run the code.
- **Tests follow user stories**: Component tests and integration tests follow
  the steps of the user (story-based cases). They use real child components and
  contract fixtures for the services.
- **Contracts have coverage**: Integration tests or contract tests examine the
  connections between your code and the services that it calls.
- **Production has monitoring**: Monitoring and alerts on real traffic cover the
  journey after each deployment.

Keep E2E tests where one of these conditions is not true. Examples are legacy
pages without unit tests, or journeys across systems without contract tests. For
each E2E test that you keep, write down the gap that it covers. Then you know
when to delete it.

### Select the correct tools

There are many tools for automations, thus it can be difficult to select one.
When you select tools for process automations and test automations, think about
these factors:

- **Compatibility**: Make sure that the tools operate with your technology
  stack, development environment, and infrastructure. It is better when more
  people can use the tools.
- **Ease of use**: Select tools that are easy to use, set up, configure, and
  maintain. When a tool is easy to use, the team will probably use it.
- **Scalability**: Select tools that can grow with your team and projects. They
  must support more users, environments, and configurations over time.
- **Integration**: Select tools that connect easily to your current systems, for
  example version control, issue tracking, and project management tools.
- **Community support**: Select tools that have an active community of users,
  contributors, and developers. This community can help you, share best
  practices, and develop the tool.
- **Cost**: Think about the full cost of the tools. This includes license fees,
  maintenance, and training. Select tools that give good value for their cost
  and that agree with your budget.
- **Features**: Examine the features of the tools, for example reports,
  analytics, collaboration, and extensibility. Select tools that agree with your
  requirements and help you reach your automation goals.

#### Popular tools for automations

The industry uses these popular tools for process automations and test
automations:

- **Continuous integration**: Jenkins, GitLab CI/CD, GitHub Actions
- **Continuous deployment**: Kubernetes, Docker, Ansible
- **Infrastructure as code**: Terraform, AWS CloudFormation, Azure Resource
  Manager
- **Test automation**: Pytest, JUnit, NUnit, Mocha, Jest
- **Monitoring and alerting**: Prometheus, Grafana, Datadog, New Relic
- **Security scanning**: OWASP ZAP, SonarQube, Snyk
- **Documentation generation**: Swagger, Slate, MkDocs
- **Task automation**: Zapier, GitHub Actions, Bitbucket Pipelines, Python
  scripts
- **Performance testing**: JMeter, Gatling, Locust, K6
- **API testing**: Jest, Postman, RestAssured
- **End-to-end testing**: Playwright or Selenium (read why Cypress is not on
  this list
  [here](https://dev.to/inanoniloquent/reality-check-cypress-actions-speak-louder-than-words-3c6b))

## 3.3 Best practices for automations

Good automations need careful plans, collaboration, and continuous improvement.
When teams obey best practices, their automations are strong, reliable, and
scalable. These are the important best practices for automations:

- **Start small**: First, automate small and repetitive tasks that give value
  immediately. This shows the team the advantages of automations.
- **Collaborate**: Include all stakeholders in the automation process. These are
  developers, testers, QAs, product managers, and operations teams. Then all
  persons agree with the work and support it.
- **Enforce standards in tooling, not in documents**: Written conventions change
  over time. Make each important convention into a check that can fail. Use lint
  rules, including rules for each layer, for example "page objects do not call
  the API". Also use complexity and size limits, a duplication check, type
  checks, and zero warnings. Run these checks in a pre-commit hook and in CI. Do
  not increase a limit to let a change pass. Divide the code into smaller parts
  instead. Keep the written guide short. Use it only to explain _why_ each gate
  is necessary.
- **AI agents need gates more than people do**: An agent obeys a check that
  fails better than a paragraph of rules. Run lint, type, and duplication checks
  after each edit by an agent. Keep the instructions for agents short. Refer the
  agents to the gates. Do not write the rules again in the instructions.
- **Version control**: Keep automation scripts, configurations, and
  documentation in a version control system, for example Git. Then you can
  record changes, work together, and find the source of each change.
- **Continuous integration**: Put automations into the CI/CD pipeline. Automate
  the tests, deployments, and monitoring. Then you can examine changes and
  release them quickly.
- **Feedback loop**: Collect feedback from users, stakeholders, and team
  members. Use it to find areas to improve and to make the automations better
  over time.
- **Documentation**: Write documentation for automation scripts, configurations,
  and processes. Then all persons have the knowledge, and new team members can
  start quickly.
- **Training**: Give team members training and support for the use and
  maintenance of automations. Make sure that all persons have the necessary
  skills and knowledge.
- **Monitoring and alerting**: Monitor the performance of automations and send
  alerts when they fail. Then you can find failures and correct problems
  quickly.
- **Security**: Make automations secure. Obey the best practices for
  authentication, authorization, encryption, and data protection.

## 3.4 Challenges and considerations

Automations have many advantages. But they also have problems that teams must
solve to be successful. Common problems and considerations are:

- **Maintenance**: Automations need regular maintenance and updates. Without
  them, the automations are not effective or reliable. Teams must give time and
  resources to this maintenance.
- **Complexity**: Automations can become complex and difficult to manage. This
  occurs mostly when they grow across many environments, platforms, and
  configurations. Teams must design automations to be simple and easy to
  maintain.
- **Tool selection**: There are many tools, thus it is difficult to select the
  correct ones. Teams must examine tools carefully. They must select the tools
  that agree best with their requirements.
- **Skill gap**: Automations need special skills and knowledge. Examples are
  scripts, code, tests, and infrastructure. Teams must invest in training to
  close skill gaps.
- **Integration**: It can be complex and slow to connect automations to current
  systems, tools, and processes. Teams must plan and coordinate this work
  carefully.
- **Dependencies**: Automations can depend on external systems, APIs, or
  services. These dependencies add risk. Teams must find and manage the
  dependencies to keep the automations reliable.
- **Testing**: You must also test the automations. A test that cannot fail is
  worse than no test, because it looks like coverage. Do these practical checks:
  - **Mutation tests** (for example Stryker, PIT) change the code. They show
    which tests do not find the change.
  - **Strict, type-aware lint** finds promises and assertions that the code does
    not await. These assertions never run.
  - **Make each new test fail one time** intentionally before you trust it.
  - **Examine negative assertions** ("is hidden", "has no items"). Make sure
    that they fail when the element is there.
- **Flaky tests**: Correct the cause, not the symptom. Some common causes are
  actions before the page is interactive, and waits for "network idle". Other
  causes are listeners that the test adds after the action, and reads of
  eventually consistent data without polling. Put a test in quarantine only with
  an owner and an end date. Count the failures that the quarantine hides.
  Measure your retry policy. Do not guess its effect.
- **Compliance**: Automations must obey regulations, security standards, and the
  policies of the organization. Teams must make sure that automations obey these
  standards and do not add risks or vulnerabilities.
- **Cost**: Automations have costs for tools, infrastructure, training, and
  people. Teams must make a budget and a plan for these costs. Then the
  automations can continue and give a return on the investment.
- **Culture**: A culture of automation needs a change of mindset and a
  commitment to continuous improvement. Teams must make a culture where people
  learn, try new things, and work together.

## 3.5 From "helpers" to "roles": the structure of automation code

Test code is production code for your confidence. Give it an architecture with a
small number of clear roles. Use lint to keep the roles separate.

- **Gateways call**: Use one class for each service base URL, and one method for
  each endpoint. A gateway decides what an empty answer means (for example
  `null` on 404). A gateway never selects test data.
- **Finders pick**: Use one class for each topic. A finder gets a list of
  candidates through a gateway and selects the first candidate that is correct.
  Keep the loop in one shared helper.
- **Predicates judge**: Predicates are pure functions. They answer one question:
  "Is this candidate correct?". They do not send requests. Thus they are easy to
  test and to use again.
- **Builders make**: When no candidate is correct, build the data through the
  API. Do not search more.
- **Page objects and components act**: Use one page object for each route. Use
  components that you can use again for shared parts, for example the header,
  filters, and product cards. Use composition, not a base page class.
- **Tests assert**: Keep the assertions in the test body. Do not use conditional
  assertions. Put the conditions in the data selection, not in `expect`.

Get types from the code. For example, get the locator types from the selector
objects. Do not keep copies that you write manually, because these copies become
different from the code over time.

### 3.5.1 Example: one user, three roles

This example shows how the roles operate together. A test needs a user with the
administrator role. The gateway calls the API, the builder makes the user, and
the test asserts. The examples use TypeScript and Playwright, but the roles are
the same in other languages and tools.

**Listing 3-1.** The gateway calls the API

```typescript
export type NewUser = { name: string; role: "member" | "admin" };
export type User = NewUser & { id: string };

export class UsersGateway {
  constructor(private readonly baseUrl: string) {}

  async find(id: string): Promise<User | null> {
    const response = await fetch(`${this.baseUrl}/users/${id}`);
    return response.status === 404 ? null : this.read(response);
  }

  async create(user: NewUser): Promise<User> {
    const response = await fetch(`${this.baseUrl}/users`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(user),
    });
    return this.read(response);
  }

  private async read(response: Response): Promise<User> {
    if (!response.ok) throw new Error(`${response.status} ${response.url}`);
    return (await response.json()) as User;
  }
}
```

The gateway decides what each answer means. An unknown user is a usual result,
thus `find` returns `null`. All other failures cause an error that shows the
status and the URL. The gateway uses `fetch` and does not start a browser.

**Listing 3-2.** The builder makes the data

```typescript
export class UserBuilder {
  private user: NewUser = { name: "Test User", role: "member" };

  constructor(private readonly users: UsersGateway) {}

  withName(name: string): this {
    this.user.name = name;
    return this;
  }

  asAdmin(): this {
    this.user.role = "admin";
    return this;
  }

  build(): Promise<User> {
    return this.users.create(this.user);
  }
}
```

The builder has a safe default for each field. Thus a test writes only the
values that are important for its result.

**Listing 3-3.** The test asserts

```typescript
import { test as base, expect } from "@playwright/test";

const test = base.extend<{ newUser: UserBuilder }>({
  newUser: async ({}, use) => {
    const users = new UsersGateway("https://test.example.com/api");
    await use(new UserBuilder(users));
  },
});

test("the profile shows the administrator role", async ({ page, newUser }) => {
  const user = await newUser.withName("Ada").asAdmin().build();

  await page.goto(`https://test.example.com/users/${user.id}`);

  await expect(page.getByTestId("user-role")).toHaveText("Administrator");
});
```

The fixture connects the roles, and each test gets a new builder. The test body
has only three steps: arrange, act, and assert.

### 3.5.2 Shared code

Some code is useful for more than one test suite. Share it intentionally:

- **Selectors**: Keep the test IDs in one location, and let the application and
  the tests import them. When a developer changes an ID, the tests get the same
  change.
- **Utilities**: Put custom matchers, builders, and gateways in a package when a
  second project needs them. Give the package versions, an owner, and its own
  tests. Do not make the package before the second project exists.

## 3.6 Select a pattern for test code

Section 3.5 gives each part of the code a role. A pattern decides how a test
describes the actions of the user. Table 3-1 compares four common patterns.

**Table 3-1.** Patterns for test code

<!-- markdownlint-disable MD013 -->

| Pattern                               | Main idea                                                                              | Use it when                                               | Be careful                                               |
| ------------------------------------- | -------------------------------------------------------------------------------------- | --------------------------------------------------------- | -------------------------------------------------------- |
| **Page Object Model**                 | One object for each page or component. It contains the locators and the actions.       | Many tests use the same pages.                            | Large objects and base classes are difficult to change.  |
| **App Actions**                       | Commands that extend the test framework, for example custom commands in Cypress.       | The suite is small, and one team owns it.                 | You must know the framework to debug a command.          |
| **Behavior-Driven Development (BDD)** | Scenarios in plain language (Gherkin). Code runs each step.                            | Product or business people write or review the scenarios. | The step layer is only a cost if only engineers read it. |
| **Action Sequence**                   | Functions for the steps of a user flow. They use the native commands of the framework. | Long flows go through many pages.                         | Without clear rules, people write the same action again. |

<!-- markdownlint-enable MD013 -->

Start with page objects and composition, as section 3.5 recommends. Then use
these rules to decide if you need more:

- **Add action sequences for long flows.** A sequence such as "buy a product as
  a guest" calls the page objects in the correct order. It does not contain
  locators.
- **Add BDD for collaboration, not for structure.** The value comes from the
  discussion about the scenarios. If this discussion does not occur, write usual
  tests with clear names.
- **Use one primary pattern in each suite.** When patterns mix without a rule,
  people do not know where to put new code.
- **Let the pattern grow with the suite.** Ten tests do not need the structure
  of a thousand tests. Add a layer when you see the same code in many tests.

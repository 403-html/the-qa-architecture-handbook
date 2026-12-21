# Section 1: Culture foundation - a quality culture

A quality-first culture is not a slogan. It is a way to work. In this culture,
quality is part of each process, each decision, and each conversation in the
company. This section tells you how to make a quality culture in your
organization.

## 1.1 From "QA phase" to "Quality all the way"

In many organizations, quality assurance is a separate phase at the end of the
development cycle. With this method, the team can find quality problems only at
the last stages. These late problems cause rework, delays, and fixes. They also
cause teams to become frustrated and customers to become dissatisfied. To
prevent these problems, change the focus from the "QA phase" to "Quality all the
way".

### 1.1.1 Key Points

- **Quality is the responsibility of all persons**: All team members are
  responsible for the quality of the product. This includes developers, testers,
  QAs, product managers, and designers. Quality is not only the work of the QAs.
  All team members want to deliver a good product, thus all team members share
  this work.
- **Quality is not only a checklist**: Quality is more than requirements and
  tests that pass. Quality is the value that the product gives to its users.
  Think about the experience of the user. Make sure that the product gives users
  what they need and what they expect. Use quality as the reason for each
  decision, from the plan of the requirements to the delivery of the feature.
- **Build quality into the process**: Do not add quality at the end. Put it into
  the development process from the start. Use code reviews, pair programming,
  continuous integration, and automated tests. These practices find problems
  early and prevent defects in production. When quality is part of each stage,
  the product quality is high. You also have more confidence that you will have
  fewer defects and less rework.

### 1.1.2 Practical Steps

- **Remove the silos between teams.** Make sure that teams work together and
  speak to each other.
- **Start QA work early** in the development process. Then you find problems
  faster and at a lower cost. Quality also saves money.
- **Improve all the time.** Collect feedback, examine data, and learn from
  mistakes.
- **Keep tests next to the code they check.** Tests in a separate repository
  learn about a change after it ships. Thus they follow the product, but they do
  not guard it. Tests in the same repository change in the same merge request.

## 1.2 From "Blame" to "Feedback"

In a blame culture, people hide or ignore mistakes. Or they say that one person
caused the mistake. Then the team does not trust each other, and people are
afraid to try new and better methods. A quality culture needs a feedback culture
in place of a blame culture. Open and honest feedback helps you find problems.
It also helps you improve processes and learn. Make a workplace where people
welcome feedback, give it in a constructive way, and use it to change things.

### 1.2.1 Key Points

- **Give constructive feedback**: Give feedback with respect. Speak about
  behavior, processes, and results. Do not speak about the person. Make a safe
  space where team members can share their ideas without fear.
- **Give feedback that people can use**: Make feedback specific and practical.
  It must help people improve. Do not give vague or general feedback, because it
  does not tell people how to correct a problem. When you give feedback, suggest
  an improvement. Then find the solution together.
- **Make feedback loops**: Feedback loops are necessary for good feedback. Make
  a method to collect feedback from team members, stakeholders, and customers.
  Use surveys, retrospectives, one-on-one meetings, and other tools. Examine the
  feedback regularly and use it to improve.

### 1.2.2 Practical Steps

- **Make clear channels and expectations for communication**
  - Make specific channels for feedback, for example regular meetings, online
    tools, or a set time.
  - Tell people which type of feedback has the most value. This is feedback that
    is practical, specific, and helps people improve.
- **Make a culture of psychological safety**
  - Tell people that feedback helps all of the team to grow. It is not a method
    to blame.
  - Tell people that it is good to ask questions, to admit mistakes, and to ask
    for help.
  - Leaders must show this behavior. They must accept feedback openly and give
    good feedback.
- **Close the feedback loop**
  - Do not let feedback disappear. Have a method to record feedback, to speak
    about it, and to do something about it.
  - Tell the team the results. Then people see that their feedback has value and
    causes change.

## 1.3 From "Testing" to "Quality Engineering"

A quality culture needs teams that have the correct resources and knowledge.
Then the teams can deliver quality products all the time. For this, change from
traditional "testing" to a wider approach. Quality engineering is a strategic
and complete approach to quality. It puts the focus on prevention, early
detection, and continuous improvement. It includes many practices, tools, and
techniques. With them, quality is part of each stage of the development process.
A later part of this handbook gives more data about this. For now, remember this
point: quality engineering is more than tests. You must put time and effort into
quality from the start.

## 1.4 From "Chaos" to "Metrics-driven"

In a chaotic workplace, people make decisions from feelings, opinions, or the
loudest voice in the room. The results are not consistent, the priorities are
not correct, and effort is lost. A quality culture uses metrics in place of
chaos. When you use data, metrics, and insights for decisions, your decisions
are better. You can also measure progress and find areas to improve. Set clear
goals, define key performance indicators (KPIs), and record metrics. Then you
can monitor the health of processes and products.

### 1.4.1 Key Points

- **Define clear goals**: Set goals for your team and projects that are
  specific, measurable, achievable, relevant, and time-bound (SMART). Make sure
  that all persons know the goals. Make sure that they know how their work helps
  the organization.
- **Find key performance indicators (KPIs)**: Define metrics that agree with
  your goals. These metrics measure the performance of your processes and
  products. Select KPIs that are relevant and practical, and that show success.
  Record these metrics regularly and use them for decisions.
- **Use data and insights**: Collect data from many sources, for example test
  tools, monitoring systems, user feedback, and surveys. Examine this data to
  learn about the health of your products and processes. Use the data to find
  trends, patterns, and areas to improve.
- **Iterate and improve**: Use metrics to find areas to improve, and change your
  processes. Monitor your KPIs all the time, examine the results, and change
  your strategies when the data shows a need. Before you start to use a new
  change, try it on old data. For example, use old CI logs to see if a "stop
  after N failures" rule can help.
- **Celebrate success and learn from failure**: When you reach your goals, tell
  the team and celebrate. When you fail, learn from it. Find areas to improve
  and prevent the same problem in the future. Make a culture where people try
  new things, learn, and grow.
- **Share insights and lessons**: Tell your team and stakeholders what you find
  and what you learn. Share good results, best practices, and lessons. This
  makes the work open and helps people work together.
- **Give data to teams**: Give teams access to the data, metrics, and insights
  that they need for good decisions. Ask teams to use data in their discussions,
  experiments, and new work.
- **Measure what users get**: Do not measure success only with internal metrics.
  Also use metrics that show the experience of the users. Monitor user
  satisfaction, engagement, retention, and other important indicators. Then you
  can make sure that your products give users what they need and expect.

### 1.4.2 Examples of Metrics

- **Defect Density**: The number of defects in a specified period or project.
- **Test Coverage**: The percentage of code that automated tests run. Coverage
  alone shows only which code ran. It does not show which code the tests
  checked. AI agents can get 100% coverage with tests that check almost nothing.
  Too many mocks cause a similar problem: the tests pass, but they do not show
  how the real system operates. Thus, use coverage together with these metrics:

  - **Mutation score**: The percentage of intentional code changes (mutants)
    that cause one or more tests to fail. It shows what the tests really check.
  - **Lint and complexity gates**: Custom rules that keep code and tests small.
    They also stop test smells, for example assertions that never run, checks
    that cannot fail, and setup that people copy and paste.

  Gate coverage on changed code. Do mutation tests on changed code. Make the
  build fail when a lint rule fails. Use all three together.

- **Code Churn**: The rate of code change over time.
- **Code Complexity**: The complexity of the codebase.
- **Performance Metrics**: Response time, throughput, error rates, and other
  performance data.
- **User-Centric Metrics**: User satisfaction, Net Promoter Score (NPS),
  retention rate, and other user data.
- **Test Suite Health**: The first-attempt success rate of CI jobs, the flaky
  rate, the retry pass rate, and the time to a green run. For each rate, examine
  the total that you divide by. If the total includes skipped and quarantined
  tests, the rates can show a result that is too good or too bad. Count the
  failures that quarantine hides as a separate number.

## 1.5 Leadership

Leadership is very important to make and keep a quality-first culture. Leaders
and QAs must speak for quality. They must also show quality in their own work.
When executives support quality work, this work gets the resources and priority
that it needs.

### 1.5.1 Key Points

- **Set the tone from the top**: Leaders and QAs must tell people clearly and
  regularly that quality is important. They must explain the quality vision of
  the company, or make one if there is none. They must explain how quality
  connects to the business goals. They must also explain how quality changes
  customer satisfaction and the reputation of the company.
- **Give resources**: Quality needs investment. Give sufficient budget, time,
  tools, and people for quality work. This shows a real commitment. It also lets
  teams make quality a priority.
- **Remove obstacles**: Find and remove the obstacles that stop quality work.
  Examples are slow procedures, bad tools, too little training, or priorities
  that do not agree. Leaders must make workflows simpler and let teams put their
  focus on quality.
- **Show by example**: What you do is more important than what you say. Leaders
  and QAs must show their commitment to quality in their own work and decisions.
  Then other people follow this example, and quality becomes important in all of
  the organization. Be visible in quality work. For example, attend reviews, ask
  for feedback, and admit mistakes.

## 1.6 Training and Education

A quality-first culture needs people with the correct skills and knowledge.
People must learn all the time. Then they have the skills and knowledge to make
quality a priority and to deliver it.

### 1.6.1 Key Points

- **Give specific workshops and training**: Give regular training about quality
  topics. Make the training specific to each role. Topics can include the
  principles of quality management, quality tools and techniques, and industry
  best practices. Examples of techniques are root cause analysis and statistical
  process control.
- **Support professional certification**: Help team members to get
  certifications that the industry knows. These certifications increase their
  skills. They also show that the organization wants people to grow and wants
  high quality.
- **Share knowledge and work together**: Make a culture where people share
  knowledge and work together. Use internal presentations, mentor programs,
  communities of practice, and online platforms. There, team members can share
  best practices, lessons, and quality data.

## 1.7 Rewards and Recognition

When people do good quality work, recognize it and reward it. This makes people
continue the correct behavior, and it makes quality part of the company culture.
Celebrate the quality results of persons and of teams.

### 1.7.1 Key Points

- **Put quality metrics in performance reviews**: Use quality metrics when you
  examine the performance of persons and teams. Then quality is an important
  part of each review, and people see that quality is important.
- **Celebrate results in public**: Tell all of the company about good quality
  results. Public recognition celebrates success, and it makes other people want
  to do excellent work. When you share good results and best practices, more
  people learn from them.

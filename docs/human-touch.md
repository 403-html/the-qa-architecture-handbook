# Section 4: Human-Driven Testing

We have automation, AI, and machine learning. But software tests still need
people. Many types of tests need human insight, creativity, and feedback to find
problems and to make the user experience better. This section tells you why
human-driven testing is important, what its advantages are, and how to put it
into your QA architecture.

## 4.1 From "Checkboxes" to "Exploration"

In traditional tests, people often follow test cases that someone wrote before.
Then they mark each box on a checklist. This approach is necessary to make sure
that the software agrees with the specified requirements. But it is possibly not
sufficient to find all problems. Human-driven testing puts the focus on
exploration, creativity, and critical thought. With it, you can find problems
that automated tests and scripted scenarios do not find.

### Strengths of human-driven testing

- **Critical thought and intuition**: People can use critical thought,
  intuition, and domain knowledge. Thus they can find problems that automated
  tests do not find.
- **Creativity and exploration**: In human-driven testing, testers can use the
  software in ways that automated tests cannot. Thus they find unexpected
  problems and edge cases.
- **Empathy and the user perspective**: Think like your customers when you test.
  Find usability problems. Make sure that the software gives users what they
  need and expect.

### Practical steps

#### Exploratory testing

Automated tests are very good for known scenarios. Exploratory testing is a
strong technique to find unknown problems. Testers use the software freely. They
follow their intuition and creativity to find possible problems. These are tips
for good exploratory testing:

- **Start early**: Start exploratory testing when new features are available. Do
  not wait for the formal test cases.
- **Put the focus on risk**: Give priority to the important areas and to the
  possible points of failure.
- **Record what you find**: Write detailed notes for each exploratory session.
  Record the steps, the observations, and the problems.
- **Work with the team**: Share what you find with developers, product managers,
  and other stakeholders. Then they can correct the problems quickly.
- **Iterate and improve**: Change your exploratory approach regularly. Use
  feedback, lessons, and new requirements.
- **Automate where possible**: Human-driven testing is necessary. But also find
  repetitive tasks and scenarios that you can automate. This increases
  efficiency and coverage.
- **Use your automation tools again**: Seed scripts, test users, and network
  capture scripts make exploratory sessions faster and repeatable. For example,
  use them when you compare analytics events between an old frontend and a new
  frontend. The builders from section
  [3.5.1](./automations.md#351-example-one-user-three-roles) are also useful
  here. A tester can make a user with a specific role or state quickly, and use
  the session time to explore.

#### Usability testing

Usability testing examines the software from the perspective of the end user. It
finds usability problems and makes sure that the user experience is smooth.
These are tips for good usability testing:

- **Define clear objectives**: Set specific goals for each usability session.
  Put the focus on the important user interactions and workflows.
- **Select users who represent your audience**: Then the feedback and insights
  that you get are relevant.
- **Make realistic scenarios**: Write scenarios and tasks that are like real
  user interactions. Then the participants can give useful feedback.
- **Watch and listen**: Watch how users use the software. Record where they are
  confused, frustrated, or pleased. Listen to their feedback and watch their
  behavior to find usability problems.
- **Iterate and improve**: Use what you learn from usability testing to make the
  software and the user experience better. This increases user satisfaction.
- **Use the feedback**: Share the usability results with the development team,
  product managers, and designers. Find solutions together, and use the user
  feedback to make improvements.
- **Do usability testing all the time**: Make usability testing part of your
  development process. Do sessions regularly to collect feedback, to examine
  your assumptions, and to find improvements.
- **Use tools and techniques**: Use tools to record user interactions, collect
  feedback, and examine usability metrics. Always get consent from the users
  first. These tools give you more insight into what users do and what they
  like.

#### Accessibility testing

Accessibility testing makes sure that persons with disabilities can use the
software. It also makes sure that the software obeys accessibility standards and
guidelines. These are tips for good accessibility testing:

- **Know the accessibility requirements**: Learn the accessibility standards,
  for example WCAG. Also learn what users with disabilities need. Use this
  knowledge to guide your tests.
- **Use assistive technologies**: Use screen readers, magnifiers, voice
  recognition software, and other assistive technologies. Then you can simulate
  the experience of users with disabilities.
- **Test with real users**: Include persons with disabilities in your test
  process. Ask for their feedback and insights to find accessibility obstacles
  and usability problems.
- **Do manual tests and automated tests**: Use manual test techniques together
  with automated accessibility tools. Then you get full coverage and make sure
  that the software obeys the accessibility standards.
- **Record problems and give recommendations**: Record each accessibility
  problem with a detailed description. Suggest how to correct the problem and
  how to make the software more accessible.
- **Speak for accessibility**: Tell people in your organization about
  accessibility. Teach team members the best practices. Ask for inclusive
  design, so that all users can use the software.
- **Make accessibility part of your development process**: Put accessibility
  testing into your QA process. Do audits regularly. Make sure that the team
  thinks about accessibility at each stage of the software development
  lifecycle.

### Collaboration with automations

Human-driven testing and automated testing do not exclude each other. They
complete each other. Together, they give full test coverage and keep the
software quality high. When you use the strengths of human testers and of
automated tools together, you get a balance between creativity, exploration, and
efficiency. Use automation for repetitive tasks, regression testing, and
performance testing. Let people put their focus on exploratory testing,
usability testing, and accessibility testing. Think about these points:

- **Automations as the base**: Use automated tests as the base of your test
  strategy. Let them cover the important paths, regression scenarios, and
  performance benchmarks.
- **Human insights**: Use human-driven testing to add creativity, intuition, and
  empathy to the test process. People find problems that automated tests do not
  find.
- **Continuous improvement**: Change your test approach regularly. Make your
  automated tests and your human-driven tests better with feedback, lessons, and
  new requirements.

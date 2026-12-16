# Section 1: Culture foundation - cultivating a quality culture

Quality-first culture isn't just a slogan; it's a fundamental way of operating where quality is integrated in every process, decision, and interaction in company. This section will guide you through the key steps to cultivate a culture of quality in your organization.

## 1.1 From "QA phase" to "Quality all the way"

In many organizations, quality assurance is often seen as a separate phase of
the development process, at the end of the cycle. This approach introduces risk
of overlooking quality issues all the way to the final stages, which can lead to
costly reworks, bottlenecks, fixes, frustrated teams and not satisfied
customers. To avoid these pitfalls, it is crucial to shift the focus from the
“QA phase” to the “Quality all the way”.

### Key Points

- **Quality is everyone's responsibility**: All team members (developers,
  testers, QA, product managers, designers, etc.) should be responsible for
  product quality. Encourage shared responsibility for quality across the
  organization. Quality should not be the sole responsibility of QAs; it is a
  shared effort that involves all team members. After all, everyone wants to
  deliver a quality product.
- **Quality is not just a checklist**: Quality is not just about meeting
  requirements or passing tests. It's about delivering value to end users. Focus
  on the end-user experience and make sure the product meets their needs and
  expectations. Quality should be the mindset that drives every decision and
  action, from requirements planning to feature delivery and beyond.
- **Quality should be built-in**: Instead of treating quality lightly, build it
  into the development process from the beginning. Implement practices such as
  code reviews, pair programming, continuous integration and automated testing
  to catch problems early and prevent defects from getting into production. By
  integrating quality into every stage of the development cycle, you can ensure
  that the product is of high quality, and you can grow confidence that you
  minimize the risk of defects and rework later on.

### Practical Steps

- **Break down conventional silos** and encourage cross-functional collaboration
  and communication between teams.
- **Integrate QA practices early** in the development process to catch problems
  faster and reduce costs (yes, quality is also cost-effective).
- **Implement a culture of continuous improvement** by collecting feedback,
  analyzing data and learning from mistakes.
- **Keep tests next to the code they check.** Tests in a separate repository
  learn about a change after it ships, so they follow the product instead of
  guarding it. Tests in the same repository change in the same merge request.

## 1.2 From "Blame" to "Feedback"

In a blame culture, mistakes are often hidden, ignored or attributed to
individuals, which can lead to a lack of transparency, trust issues and fear of
failure when trying new, better things. To foster a quality-oriented culture, it
is necessary to move from a blame culture to a feedback culture. Open and honest
feedback is the key to identifying problems, improving processes and supporting
a culture of learning and development. Create an environment where feedback is
welcomed, constructive and used to drive change.

### Key Points

- **Constructive feedback** should be given in constructive and respectful
  manner. Feedback should focus on behaviors, processes and results, not on
  individuals. Create a safe space where team members feel comfortable sharing
  their thoughts and ideas without fear of retaliation.
- **Use feedback that can be used**, it should be specific, actionable and
  focused on improvement. Avoid vague or general feedback that doesn't provide
  clear guidance on how to address an issue. When providing feedback, offer
  suggestions for improvement and work together to find solutions.
- **Feedback loops** are key to successful feedback. Establish mechanisms for
  collecting feedback from team members, stakeholders and customers. Use
  surveys, retrospectives, one-on-one meetings and other tools to gather
  feedback and identify areas for improvement. Regularly analyze feedback and
  act on it for continuous improvement.

### Practical Steps

- **Establish clear communication channels and expectations**
  - Create specific ways for feedback to be given (regular meetings, online
   tools, dedicated time slots).
  - Clearly communicate what kind of feedback is most valuable (actionable,
   specific, focused on improvement).
- **Foster a culture of psychological safety**
  - Emphasize that feedback is about collective growth, not blame.
  - Encourage asking questions, admitting mistakes, and seeking help as positive
   behaviors.
  - Leaders should model this by openly receiving and giving good feedback
   themselves.
- **Close the feedback loop**
  - Don't let feedback disappear. Have mechanisms to track, discuss, and act on
   it.
  - Share outcomes with the team, so people see their input is valued and leads
   to change.

## 1.3 From "Testing" to "Quality Engineering"

To build a culture of quality, teams need to be equipped with the right
resources and knowledge to consistently deliver quality products. This requires
moving away from traditional “testing” to a more holistic approach. Quality
engineering is a strategic and comprehensive approach to quality that focuses on
prevention, early detection and continuous improvement. It encompasses a wide
range of practices, tools and techniques to ensure that quality is built into
every stage of the development process. We'll talk more about this later in the
manual, just remember that it's not just about testing; it's about investing
(time and effort) in quality from the very beginning.

## 1.4 From "Chaos" to "Metrics-driven"

In a chaotic environment, decisions are made based on hunches, opinions or the
loudest voice in the room. This can lead to inconsistent results, misplaced
priorities and wasted efforts. To create a quality-oriented culture, it is
necessary to move from chaotic, to a metrics-based approach. By using data,
metrics and insights to make decisions, you can make informed choices, measure
progress and identify areas for improvement. Set clear goals, define key
performance indicators (KPIs) and track metrics to monitor the health of
processes and products.

### Key Points

- **Define clear goals**: Establish specific, measurable, achievable, relevant,
  and time-bound (SMART) goals for your team and projects. Ensure that everyone
  understands the objectives and how they contribute to the overall success of
  the organization.
- **Identify key performance indicators (KPIs)**: Define metrics that align with
  your goals and measure the performance of your processes and products. Choose
  KPIs that are relevant, actionable, and indicative of success. Track these
  metrics regularly and use them to guide decision-making.
- **Leverage data and insights**: Collect data from various sources, such as
  testing tools, monitoring systems, user feedback, and surveys. Analyze this
  data to gain insights into the health of your products and processes. Use
  data-driven insights to identify trends, patterns, and areas for improvement.
- **Iterate and improve**: Use metrics to identify areas for improvement and
  iterate on your processes. Continuously monitor your KPIs, analyze the
  results, and adjust your strategies based on the data. By using a
  metrics-driven approach, you can make data-informed decisions and drive
  continuous improvement. Replay a proposed change on past data before you adopt
  it (for example, replay old CI logs to see if a "stop after N failures" rule
  would have helped).
- **Celebrate successes and learn from failures**: Recognize and celebrate
  achievements when you meet your goals. Use failures as learning opportunities
  to identify areas for improvement and prevent similar issues in the future.
  Encourage a culture of experimentation, learning, and growth.
- **Share insights and learnings**: Communicate your findings, insights, and
  learnings with your team and stakeholders. Share success stories, best
  practices, and lessons learned to foster a culture of transparency,
  collaboration, and continuous improvement.
- **Empower teams with data**: Provide teams with access to relevant data,
  metrics, and insights to make informed decisions. Encourage data-driven
  discussions, experiments, and initiatives to drive improvements and
  innovation.
- **Focus on user-centric metrics**: Measure success not only by internal
  metrics but also by user-centric metrics. Monitor user satisfaction,
  engagement, retention, and other key indicators to ensure that your products
  meet the needs and expectations of your users.

### Examples of Metrics

- **Defect Density**: Number of defects found in a specific period or project.
- **Test Coverage**: Percentage of code that automated tests run. On its own,
  coverage only shows what ran, not what was checked, and AI agents can reach
  100% with tests that assert almost nothing. Read it together with:
  - **Mutation score**: the share of deliberate code changes (mutants) that
    make at least one test fail. It shows what the tests really check.
  - **Lint and complexity gates**: custom rules that keep code and tests small
    and reject test smells (assertions that never run, checks that cannot
    fail, copy-pasted setup).

  Gate coverage on changed code, run mutation testing on changed code, and
  fail the build on the lint rules. Use all three together.
- **Code Churn**: Rate of change in code over time.
- **Code Complexity**: Complexity of the codebase.
- **Performance Metrics**: Response time, throughput, error rates, etc.
- **User-Centric Metrics**: User satisfaction, Net Promoter Score (NPS), retention rate, etc.
- **Test Suite Health**: first-attempt success rate of CI jobs, flaky rate,
  retry pass rate, and time to a green run. Check what each rate divides by:
  skipped and quarantined tests in the total make rates look better or worse
  than they are. Count failures hidden by quarantine separately.

## 1.5 Leadership

Leadership plays a pivotal role in establishing and nurturing a quality-first culture. Leaders and QAs must not only advocate for quality, but actively embody it in their own actions. Executive sponsorship ensures that quality initiatives receive the necessary resources and prioritization to thrive.

### Key Points

- **Set the Tone from the Top**: Leaders and QAs must clearly and consistently communicate the importance of quality. This includes articulating the company's quality vision (or building it from the ground up), explaining how it connects to overall business goals, and emphasizing the impact of quality on customer satisfaction and the company's reputation.
- **Provide Resources**: A commitment to quality requires investment. Allocate sufficient resources, including budget, time, tools, and personnel, to support quality initiatives. This demonstrates a tangible commitment and empowers teams to prioritize quality.
- **Remove Barriers**: Identify and address any obstacles that hinder quality processes. These barriers could include bureaucratic processes, inadequate tools, lack of training, or conflicting priorities. Leaders should actively work to streamline workflows and empower teams to focus on quality.
- **Lead by Example**: Actions speak louder than words. Leaders and QAs must demonstrate a personal commitment to quality in their own work and decisions. This sets a powerful example for others to follow and reinforces the importance of quality throughout the organization. Visibility in quality-related activities, such as participating in reviews, actively seeking feedback, and acknowledging mistakes, reinforces the message.

## 1.6 Training and Education

A quality-first culture requires a skilled and knowledgeable workforce. Continuous learning and development are essential for equipping team members with the necessary skills and understanding to prioritize and deliver quality.

### Key Points

- **Targeted Workshops and Training Programs**: Offer regular training sessions on quality-related topics tailored to different roles and responsibilities. These could include training on quality management principles, specific quality tools and techniques (e.g., root cause analysis, statistical process control), and industry best practices.
- **Professional Certifications**: Encourage and support team members in pursuing relevant industry-recognized certifications. This not only enhances their skills but also demonstrates the organization's commitment to professional development and quality excellence.
- **Knowledge Sharing and Collaboration**: Foster a culture of knowledge sharing and collaboration. This can be achieved through internal presentations, mentorship programs, communities of practice, and online platforms where team members can share best practices, lessons learned, and quality-related information.

## 1.7 Rewards and Recognition

Recognizing and rewarding quality-focused efforts is crucial for reinforcing desired behaviors and embedding quality into the company culture. Celebrate both individual and team accomplishments related to quality improvement.

### Key Points

- **Integrate Quality Metrics into Performance Evaluations**: Align individual and team performance evaluations with quality-related metrics. This ensures that quality is a key factor in performance assessment and reinforces its importance.
- **Publicly Acknowledge and Celebrate Achievements**: Highlight quality achievements through shout-outs in company-wide communications. Public recognition not only celebrates success but also inspires others to strive for excellence. Sharing success stories and best practices can further amplify the impact.

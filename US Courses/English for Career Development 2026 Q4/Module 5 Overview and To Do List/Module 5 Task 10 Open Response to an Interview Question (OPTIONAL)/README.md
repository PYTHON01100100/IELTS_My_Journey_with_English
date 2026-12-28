# Module 5, Task 10: Open Response to an Interview Question (Optional)

## Directions

Read an example interview question and write your response to that interview question.

## Interview Question

> Describe a time when you faced a difficulty and what you did to overcome that challenge.

## Requirements

Write **five to eight sentences**. In your response, you should:

- Answer the question completely and clearly.
- Use past-tense verbs.
- Give two or three examples from your own life or experience.

## Model Response from the Lesson

> Five years ago, I worked at a restaurant in New York City. I worked as a server three or four nights a week while I was going to school during the day. A lot of my coworkers were also students at my school, and we all had similar challenges of managing our time between school and work. To help solve this problem, I created a flexible schedule system for servers, and I presented my idea to the manager. She agreed to try the new system for one month. It worked so well that she decided to keep my flexible system.

## Self-Assessment Rubric

| Criterion | Requirement | Meets Expectations | Does Not Meet Expectations |
| --- | --- | --- | --- |
| **Content: The Challenge** | Describe a time when you faced a challenge at work. | I described a challenge at work. | I did not describe a challenge at work. |
| **Content: The Solution** | Describe what you did to overcome a challenge at work. | I described how I overcame a challenge at work. | I did not describe overcoming a challenge at work. |
| **Grammar** | Include past-tense verbs. | I used the past tense. | I did not use the past tense. |
| **Supporting Details** | Include two or three examples from your own life or experience. | I gave two or three examples from my own life. | I did not give two or three examples from my own life. |

## My Reply

*Draft based on the vLLM and OpenWebUI deployment you previously described. Review the details before posting.*

One challenge I faced at work was deploying a container that ran both an AI model server and a web interface. I built the image and pushed it to a container registry, but the cloud service reported that the application was unhealthy. I checked the deployment settings and found that the health check used the wrong port. The model server used port 8000, while the web interface used port 8081. I corrected the health check to use port 8000. I also configured the web interface to connect to the model server inside the container. After I corrected the configuration, the health check passed. This experience taught me to check service connections and health checks carefully when deploying AI applications.

## Supporting Details in My Reply

The draft uses one deployment incident with three concrete examples from the work:

1. Building the container image and pushing it to a registry.
2. Finding and correcting the health-check port.
3. Configuring the connection between the web interface and the model server.

Past-tense verbs include **faced**, **built**, **pushed**, **reported**, **checked**, **found**, **used**, **corrected**, **configured**, **passed**, and **taught**.

## Submission Checklist

- [ ] Confirm that the details accurately describe your experience.
- [ ] Keep the response between five and eight sentences.
- [ ] Describe the challenge and explain how you addressed it.
- [ ] Use past-tense verbs.
- [ ] Include two or three concrete examples from your experience.
- [ ] Explain the result or what you learned.

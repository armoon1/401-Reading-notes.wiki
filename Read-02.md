## Explain the levels of abstraction in AWS to someone without a technical background.
Physical Infrastructure: Think of buying land and building a store.
Compute Services: Rent a store in a mall with walls and space.
Platform Services: Rent a fully equipped store with services like security.
Application Services: Outsource specific tasks like inventory management.
Abstracted Services (Serverless): Run your business without worrying about the store; services appear when needed.
## What are the control plane and data plane responsible for in container abstraction?
A containers control plane that is responsible for exposing the API and interfaces to define, deploy, and lifecycle containers. This is also sometimes referred to as the container orchestration layer.
A containers data plane that is responsible for providing capacity (as in CPU/Memory/Network/Storage) so that those containers can actually run and connect to a network. From a practical perspective this is typically a Linux host or less often a Windows host where the containers get started and wired to the network.
## Where does AWS Lambda fall in the layers of abstraction and what makes it so special?
AWS Lambda falls into the "Serverless" or "Abstracted Services" layer, where users only need to focus on their application code without managing servers.
## Things I want to know more about:
S3

Source: https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/
Source: https://chat.openai.com/c/aae7237c-0622-4755-832a-6b98f63cc7fb
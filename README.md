## Architecture

```mermaid
flowchart TD
    A[User submits Image URL] --> B[Java Producer / API]
    B --> C[Redis Job Queue]
    C --> D[Worker 1]
    C --> E[Worker 2]
    C --> F[Worker 3]
    D --> G[Job Processing]
    E --> G
    F --> G
    G --> H[Update Job Status in Redis]
    H --> I[Dashboard]
    G -->|Job fails| J[Retry Mechanism]
    J --> K[Dead Letter Queue]
    L[Worker Crash Recovery] -->  C
```
    
## Key Features
- Job submission using Java
- Redis-based job queue
- Multiple workers
- Job status tracking
- Automatic retries
- Dead Letter Queue
- Worker crash recovery
- Idempotency
- Dashboard

## How It Works
.The user submits an image URL.
. Java receives the job and creates a job ID.
. Redis stores the job details.
. Workers take jobs from the queue and process them.
. The system updates the job status.
. If a job fails, the system tries again.
. If a worker crashes, the unfinished job is recovered.

## Project Status

The project is currently in the initial development stage
- Java and Git setup completed.
- GitHub repository create
- Basic project architecture planned.
- Redis integration and job queue implementation are yet to be completed.

## Future Work
- Implement the job queue using Redis.
- Connect Java with Redis.
- Build multiple workers.
- Implement retries and crash recovery.
- Build the dashboard.
- Test the system with 500 jobs.

## Technology Stack

- **Programming Language:** Java
- **Message Broker:** Redis
- **Version Control:** Git and GitHub
- **Development Environment:** BlueJ / Java IDE

## Project structure
CrashProof-Job-Queue
src
  producer
  worker
  queue
  dashboard

README.md
.gitignore

## How to Run
1. Install Java.
2. Install Redis.
3. Clone the project from GitHub.
4. Run the Java application.

## Future Improvements

- Improve the job monitoring dashboard.
- Add better error handling.
- Improve worker performance.
- Add support for more workers.
- Improve job recovery and retry mechanisms.

## Contributors

- Project developed as part of a student project.





## Architecture
User submits an image URL
        ↓
Java Producer receives the job
        ↓
Redis stores the job
        ↓
Multiple Workers process jobs
        ↓
Redis updates job status
        ↓
Dashboard displays progress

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
1. The user submits an image URL.
2. Java receives the job and creates a job ID.
3. Redis stores the job details.
4. Workers take jobs from the queue and process them.
5. The system updates the job status.

## Project Status
The project is currently in the initial development stage.
- Java and Git setup completed.
- GitHub repository created.
- Basic project architecture planned.
- Redis integration and job queue implementation are yet to be completed.
  
7. If a job fails, the system tries again.
8. If a worker crashes, the unfinished job is recovered.

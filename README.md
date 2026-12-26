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
- GitHub repository created.
- Basic project architecture planned.
- Redis integration and job queue implementation are yet to be completed.

## Future Work
- Implement the job queue using Redis.
- Connect Java with Redis.
- Build multiple workers.
- Implement retries and crash recovery.
- Build the dashboard.
- Test the system with 500 jobs.



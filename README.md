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

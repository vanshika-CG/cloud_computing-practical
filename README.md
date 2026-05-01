# AI Resume Screening Model
                     +--------+
                     |  User  |
                     +--------+
                          |
                          v
                  +---------------+
                  | Web Browser   |
                  +---------------+
                     /       \
                    v         v
     +---------------------+   +------------------+
     | Serverless          |   | Authentication   |
     | (Resume Upload)     |   +------------------+
     +---------------------+
                |
                v
     +---------------------------+
     | Object Storage (AWS S3)   |
     +---------------------------+
                |
                v
         +------------------+
         | Message Queue    |
         +------------------+
                |
                v
     +------------------------------------------+
     | AI Process (Container)                   |
     | Docker + Kubernetes + GPU               |
     +------------------------------------------+
                |
                v
        +----------------------+
        | Database (NoSQL)     |
        +----------------------+
                |
                v
        +----------------------+
        | Ranking & Result     |
        +----------------------+
                |
                v
        +----------------------+
        | Interview Schedule   |
        +----------------------+
      - Private Cloud + Public Cloud = Hybrid  
  (sensitive data)      (normal data flow)

- AWS - S3 for storage and batch processing

- Public Cloud provides: (PaaS)  
  • No infrastructure cost  
  • Scales automatically  

- For Authentication, we can use SaaS like  
  Auth 2.0 for security.

- AI Processing:
  1) user upload resume  
  2) Convert to text  
  3) AI NLP extracts skills, education, experience  
  4) Match resume with job description  
  5) Rank candidate  

- Object storage is useful because it can store unlimited data & DB is more expensive for large files.

-> NoSQL for easy horizontal scaling  

### Serverless used when event-based task, short execution time. Container when heavy AI models and taking long time.

### Batch used when large storage & no real time data needs, real time use when instant reply.

### GPU for high computation like AI model

```

# OTT Streaming Platform (Box Diagram)

+----------------------+
|     Video Stream     |
+----------------------+
           |
           v
+----------------------+
|     Upload Video     |
+----------------------+
           |
           v
+------------------------------+
|  Store in Object Storage     |
+------------------------------+
           |
           v
+--------------------------------------+
| Transcode According to Internet      |
+--------------------------------------+
           |
     +-----------+-----------+
     |                       |
     v                       v
+----------------+   +----------------------+
| 240p (Low Net) |   | 720p (HD - High Net)|
+----------------+   +----------------------+
       \                   /
        \                 /
         v               v
     +----------------------+
     |    Convert to HLS    |
     +----------------------+
              |
              v
     +----------------------+
     |     Serve to CDN     |
     +----------------------+
```


- HSL (HTTP Live streaming): instead of sending one big video, video is broken into small chunks and automatically switches quality.


- Object Storage: we can use to store large files as DB is expensive.


- We can use Real-time data.
- CDN for low latency while playing videos

### We can use hybrid models:

IaaS -> (compute instance)

PaaS -> (manage DB & auto scaling)

SaaS -> (Authentication)

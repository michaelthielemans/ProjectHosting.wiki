Uptime = (total time the system is running - downtime / total time the system is running) * 100

example:
system was down for 10 hours in a month (out of a total 720 hours in a month)
uptime = (720 - 10 / 720) * 100 = 710 / 720 * 100 = 98.61%

to ensure high uptime %:
- redundancy at every level (power, networking, hardware)
- load balancing (to prevent a single server from becoming overwhelmed)
- maintenance and monitoring (software updates, security patches, hardware checks)
- automated failover (system quickly detects and responds to failures by redirecting traffic to redundant systems)
- scalability (scaling horizontally - more servers AND scaling vertically (increasing resources)
- response time (optimizing website and application code for fast response times - minimizing file sizes, database queries, using content delivery networks (CDNs) to cache and serve static content)
- DDoS protection
- backups

#note
where to get the data from (for how long the system was down)?
- make stuff up
- estimate
- test during production phase
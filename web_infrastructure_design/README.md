# Three-Server Web Infrastructure for www.foobar.com

User Access
-----------
- The user opens a browser and types https://www.foobar.com.

DNS Resolution
--------------
- The domain foobar.com has a DNS record:
  - Type: A
  - Name: www
  - Value: 8.8.8.8 (IP address of the load balancer)
- The user's computer resolves www.foobar.com to 8.8.8.8.

Load Balancer (HAProxy)
-----------------------
- The browser sends an HTTPS request to 8.8.8.8 on port 443.
- HAProxy receives the request and forwards it to one of the backend servers.
  - Configuration: Clustered HAProxy in Active-Active mode with another load balancer.
  - Load balancing algorithm: Round-robin, distributing requests evenly across backend servers.

Backend Servers
---------------
- Server 1:
  - Web Server: Nginx
  - Application Server: Hosts application logic
  - Database: MySQL (Primary for read/write operations)
- Server 2:
  - Web Server: Nginx
  - Application Server: Hosts application logic
  - Database: MySQL (Replica for read-only)
- Server 3:
  - Web Server: Nginx
  - Application Server: Hosts application logic
  - Database: MySQL (Replica for read-only)

Database Cluster
----------------
- Primary node: Handles read and write operations.
- Replica nodes: Continuously replicate data from the Primary and handle read-only queries to reduce load.

Security
--------
- SSL/TLS: Traffic between the user and load balancer is encrypted for security.
- Firewalls: Implemented on all servers to allow only necessary ports (80, 443, 3306) and block unauthorized access.

Monitoring
----------
- Monitoring clients (e.g., Sumologic, Prometheus) are installed on each server.
  - Collect metrics: CPU, memory, disk, network, web server logs.
  - Send data to a central monitoring system for analysis and alerting.

Component Roles
---------------
- Web Server (Nginx): Handles HTTP/HTTPS requests and serves static content.
- Application Server: Executes application logic and processes dynamic requests.
- MySQL Database: Stores data; Primary handles writes, Replicas handle read-only queries.
- Load Balancer (HAProxy): Distributes traffic, improves availability, supports clustering.
- Monitoring Clients: Collect metrics and logs to detect performance issues and trigger alerts.
- Firewalls: Protect servers by restricting access to required ports.
- SSL/TLS: Encrypts traffic to secure communication between users and the infrastructure.

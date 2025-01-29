---

Day 7 Highlights: Elastic Load Balancing & Scalability

35. Elastic Load Balancing & Scalability
- Scalability: Ability to handle increased load by adapting resources.
  - Vertical Scaling (Scale Up/Down):
    - Increasing instance size (e.g., t2.micro → t2.large).
    - Common in non-distributed systems like databases.
    - Limited by hardware constraints.
  - Horizontal Scaling (Scale Out/In = Elasticity):
    - Adding more instances to handle load.
    - Common in distributed systems like web applications.
    - Easier to implement in cloud environments.

36. High Availability & Scalability for EC2
- Vertical Scaling: Increase instance size.
- Horizontal Scaling: Add/remove instances dynamically.
  - Key Components:
    - Auto Scaling Group (ASG): Automatically scales instances based on demand.
    - Load Balancer (LB): Distributes traffic efficiently.
- High Availability:
  - Running instances in multiple Availability Zones (AZs).
  - Ensures system survives data center failures.

37. Scalability vs Elasticity
- Scalability: Ability to handle larger loads by adding resources.
  - Scale Up: Upgrade hardware (bigger instance).
  - Scale Out: Add more instances (horizontal scaling).
- Elasticity: Automatic scaling based on demand.
  - Optimizes cost & performance by matching resource allocation to load.

---

38. What is Load Balancing?
- Definition: Load balancing distributes incoming traffic across multiple EC2 instances to improve performance, availability, and reliability.

---

39. Why Use a Load Balancer?
1. Distributes Traffic Efficiently  
   - Spreads requests across multiple backend servers.  
2. Improves Availability & Fault Tolerance  
   - Redirects traffic if a server fails, ensuring uptime.  
3. Enhances Performance & Scalability  
   - Routes traffic based on health, location, and response time.  
4. Supports Auto Scaling  
   - Works with ASGs to dynamically adjust resources.  
5. Increases Security  
   - Handles SSL/TLS termination and protects against DDoS attacks.  
6. Enables Session Persistence  
   - Routes a user’s session to the same backend instance if needed.  

---

40. Types of AWS Load Balancers
| Load Balancer Type | Layer | Key Features |
|--------------------|-------|--------------|
| Classic Load Balancer (CLB) | L4 (TCP/HTTP) | Basic legacy load balancing, no advanced features. |
| Application Load Balancer (ALB) | L7 (HTTP/HTTPS) | Advanced routing, host-based & path-based routing, microservices-friendly. |
| Network Load Balancer (NLB) | L4 (TCP/UDP) | Handles millions of requests/sec, low latency, optimized for TCP/UDP workloads. |
| Gateway Load Balancer (GLB) | L3/L4 | Load balancing for security appliances (firewalls, intrusion detection). |

---

41. Application Load Balancer (ALB) Creation
- Step 1: Open AWS EC2 → Load Balancers → Create Load Balancer.  
- Step 2: Choose Application Load Balancer (ALB).  
- Step 3: Configure Listeners (HTTP/HTTPS).  
- Step 4: Choose Availability Zones & VPC.  
- Step 5: Create a Target Group (EC2 instances to forward traffic to).  
- Step 6: Register EC2 instances to the Target Group.  
- Step 7: Set up Health Checks (to remove unhealthy instances).  
- Step 8: Configure Security Group & Routing.  
- Step 9: Review & create the ALB.  

---

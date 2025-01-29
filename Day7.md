35. Elastic Load Balancing 
        Scalability :
            That an application/system can handle greater loads by adapting 
            There are two kinds of Scalability :
                (I) Vertical
                    Increasing the Size of the instance 
                    Ex : if you're application is running on t2.micro , Scaling that application means running it on t2.large
                    Its very common for non-distributed systems, such as data bases
                    There's usually a limit to how much you can verticallu scale (Hardware limit)
                (II)Horizontal = Elasticity
                    Increasing the number of instances/systems for your applications
                    Horizontal Scaling implies distributed systems
                    This is very common for web / modern applications
                    Its easy to horizontally scale

        High - Availability :
            High availability is a quality of a system or component that assures a high level of operational performance for a given period of time.
            High availability means running your application/system in atleast 2 availability zones
            Goal is to survive the data centre loss

36. High availability & Scalability for EC2 Instance :
        Vertical Scaling : Increase instance size (Scale up / dowm)
        Horizontal Scaling : Increase the instance size (Scale out / in)
            ASG
            Load Balancer
        High availability : Run instances for the application across multi AZ's
            ASG Multi AZ
            Load Balancer Multi AZ

37. Scalability vs Elasticity 
        Scalability : Ability to accomdate a larger load by making the hardware stronger (Scale up) or by adding nodes (Scale out)
        Elasticity : Once a system is scalable , elasticity means that there will be some "auto-scaling" so that the system can scale based on the load. This is cloud-friendly: Pay per use , match demand, optimize costs

38. What is Load Balancing ?
        An AWS load balancer is a service that distributes incoming traffic from clients to 

39. Why use load balancer?
        A Load Balancer is used to distribute incoming traffic across multiple servers to registered targets, such as EC2 instances. improve performance, availability, and reliability. 
        Here’s why it's important:

            1. Distributes Traffic Efficiently
               - Spreads user requests across multiple backend servers (instances), preventing any single server from being overwhelmed.

            2. Improves Application Availability & Fault Tolerance
               - If one server fails, the load balancer redirects traffic to healthy instances, ensuring high availability.

            3. Enhances Performance & Scalability
               - Load balancers can direct traffic based on factors like server health, geographic location, and response time, improving user experience.

            4. Supports Auto Scaling
               - Works with Auto Scaling Groups to dynamically add or remove instances based on traffic demand.

            5. Increases Security
               - Can terminate SSL/TLS connections, offloading encryption and decryption from backend servers.
               - Protects applications from DDoS attacks by controlling traffic.

            6. Enables Session Persistence
               - Directs a user’s requests to the same server during a session (useful for applications requiring stateful connections).

40. Types of AWS Load Balancers
    - Classic Load Balancer (CLB) → Basic L4 (TCP/HTTP) balancing.
    - Application Load Balancer (ALB) → L7 (HTTP/HTTPS) with advanced routing.
    - Network Load Balancer (NLB) → High-performance L4 (TCP/UDP) balancing.
    - Gateway Load Balancer (GLB) → Load balancing for firewalls and security appliances.



41. Application Load Balancer creation 
# AWS Elastic Load Balancing

This section documents my learning journey with Elastic Load Balancing (ELB).
Elastic Load Balancing distributes incoming application traffic across
multiple targets, such as EC2 instances, in one or more Availability Zones.

A load balancer improves availability, scalability, and fault tolerance. It
acts as a proxy between users and application servers and sends requests only
to healthy targets.

## Why use a load balancer?

Without a load balancer, users send requests directly to the IP address of an
individual server. If traffic is too high, that server can become slow or
unavailable.

With a load balancer:

- Users connect to the load balancer's DNS name instead of an individual server.
- The load balancer receives requests and distributes them across available
  servers.
- Requests are sent only to healthy targets.
- Additional servers can handle increased traffic.
- The application can continue operating if one server becomes unavailable.

## Types of Elastic Load Balancing

AWS provides several types of load balancers for different network and
application requirements.

| Load balancer type | OSI layer | Common use |
| --- | --- | --- |
| Application Load Balancer | Layer 7 | HTTP and HTTPS application traffic |
| Network Load Balancer | Layer 4 | High-performance TCP, UDP, and TLS traffic |
| Gateway Load Balancer | Layer 3 | Deploying and scaling third-party virtual appliances |
| Classic Load Balancer | Layer 4 or 7 | Legacy applications |

### Application Load Balancer

An Application Load Balancer operates at **Layer 7**, the application layer.
It is best suited for HTTP and HTTPS web traffic.

It can route requests based on application content, such as:

- Host name
- URL path
- HTTP headers
- Query parameters

### Network Load Balancer

A Network Load Balancer operates at **Layer 4**, the transport layer.

It is designed for:

- Low latency
- High throughput
- Millions of requests per second
- Static or Elastic IP addresses
- TCP, UDP, and TLS traffic

Network Load Balancers are commonly used for applications that require
consistent network performance.

### Gateway Load Balancer

A Gateway Load Balancer operates at **Layer 3**, the network layer.

It helps deploy, scale, and manage virtual appliances, including:

- Firewalls
- Intrusion detection systems
- Intrusion prevention systems
- Deep packet inspection systems

The Gateway Load Balancer sends traffic through a security appliance before
forwarding it to its destination.

### Classic Load Balancer

A Classic Load Balancer is the original AWS Elastic Load Balancing option.
It supports basic Layer 4 and Layer 7 routing for legacy applications.

For example, it can receive HTTPS traffic on port `443` and forward it to
HTTP servers on port `80`.

AWS recommends using an Application Load Balancer or Network Load Balancer for
new applications. Classic Load Balancers are mainly used for existing legacy
architectures.

## Summary

Elastic Load Balancing improves application availability and scalability. By
distributing traffic across multiple healthy servers, it reduces the risk of
failure caused by traffic spikes or a server outage.

The load balancer type should match the application's protocol and routing
requirements:

- Use an Application Load Balancer for HTTP and HTTPS content-based routing.
- Use a Network Load Balancer for high-performance TCP or UDP traffic.
- Use a Gateway Load Balancer for virtual network appliances.
- Use a Classic Load Balancer only for supported legacy applications.

## Additional resources

- [Elastic Load Balancing documentation](https://docs.aws.amazon.com/elasticloadbalancing/)
- [Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Network Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html)
- [Gateway Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/introduction.html)
- [Classic Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/introduction.html)

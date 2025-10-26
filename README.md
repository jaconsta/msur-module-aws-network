# OpenTofu (Terraform) configuration of network

From the book Microservices up and running

It creates a vpc in 2 availability zones. Each with one 1 private subnet and a public subnet.

The public subnet holds a load balancer internet facing.
While the private subnet holds a Kubernetes cluster.

```
VPC                 Internet
     --------------------------------------
     | Public subnet A  | Public subnet B  | 
     |------------------+------------------|
     | Private Subnet A | Private subnet B |
     |------------------+------------------|
       availability       availability 
       zone 1             zone 2
```


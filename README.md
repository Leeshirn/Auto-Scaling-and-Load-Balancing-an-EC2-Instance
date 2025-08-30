# Auto-Scaling-and-Load-Balancing-an-EC2-Instance
Autoscaling is a feature that allows you to maintain availability of your ec2 instance by automatically adding or removing instances based on policies that you define.
Load balancing on the other hand is a feature that automatically distributes your incoming application traffic across all the EC2 intances that you are running.

## Create AutoSaling group and Load balancer for the group 
1. A launch template serves as a blueprint that determines the configuration of each new EC2 instance launched. Give your launch template a name, choose an AMI suitable for your uses, select an instane type compatible with the AMI specified, You can create a key pair if you have to connect via SSH, configure the network settings then choose create launch tempalate once the configuratio  is done.
2. Enter an autoscaling group name then choose next. In the network section you can keep the default vpc or configure your own vpc to be used. Choose a subnet from each availability zone that you want to include. Choose a subnet from each availability zone that you want to include. Choose Next
3. Go to the configure advanced options page. Choose attach to an existing load balancer that you have created
     * How to create a load balancer: In the navigation pane of EC2 console choose load balancers, choose create load balancer, under application load balancer choose create. Set the basic configuration such as name, scheme and load balancer IP address type. For VPC select the VPC that you prepared for your load balancer and if you don't have one create it.Secure the listener settings and routing traffic for the load balancer and finally create the load balancer.
4.  You can optionally turn on elastic load balancing health checks in the additional helath check types.
5.  When you have finishe dconfiguring  the autoscaling group choose Create Auto Scaling Group
6.  To verify that your load balancer is attached on the details tab load balancing shows any attached loa dbalancer target groups or classic load balancers.
7.  To verify your autoscaling group is working, terminate all the instances and wait for a few minutes tehn refresh your page, the minimum of intances required should be intitialized and get to the running state.

N/B: Detailed instruction on how to create the autoscaling groups and load balancers are available on the aws official documentation. Remember to clean up if it's for learning purposes to avoid additional charges.

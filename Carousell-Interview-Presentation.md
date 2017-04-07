# Microservice In Trend Micro Project

## Why do we use Microservice?
The project  I'm working on is an IoT(Internet Of Things) Security solution, (I'll call it PJ for the rest of this presentation) There are many features in PJ, for example we have a function that after the SDK in the device scans the whole file system and upload their library list to the server, we’ll scan these libraries and find corresponding vulnerabilities. 

Since PJ is still developing, there will be more and more feature request coming in. The scope of PJ is pretty huge, so we’d like to leverage the extensibility, scalability and flexibility of Microservice. There are also other reasons such as Microservice somehow had become a technical trend, Microservice makes task assignment easier (We also have DevOps team, which means application development and deployment can be totally separated.)

[[https://github.com/skylying/carousell_interview/blob/master/atom.png]]

This is our current backend structure, few things I’d like to highlight : 

- All external traffic goes through Nginx first, then will be dispatched as internal traffic
- Nginx is the only public API endpoint
- Each blue rectangle represents 1 Microservice, as 1 docker container
- AUTH stands for authentication service, where OAUTH 2.0 is implemented.
- CMS stands for Certificate Manage Service, where 2 way SSL certificate was issued

## Application Deployment Flow
#### 1. Application Development
Coding task

#### 2. Build docker image
We run docker build script, then upload to our docker image cloud storage

#### 3. Change Image Tag
After docker images were uploaded, we will login to our dev machine, change the docker image version tag

#### 4. Deploy

(Currently we integrate all above steps into `Jenkins`)

## The benefits of Microservice based on my experience. 
### Scalability
It’s really easy to scale our service up, we change the replica configuration in kubernete and it will do the rest for us. 
### Independence
I can deploy only 1 service at a time. It’s a great way for me to focus only on the service I’m updating now. I don’t have to worry too much about side effect of other services. 
### Extensibility
As I mentioned before, every time we want a new feature, we’ll just create a new service container and put it online, that’s it. Simple as cake. 
### Variety
Since docker container is a close sandbox, we can run whatever application inside of it. The majority of our service are written in python, we also have Node.js , Ruby on Rail, React applications. 

## The Drawbacks of Microservice based on my experience
### Waste of computing resources
Since every service shares pretty much the same application structure, there are a lot of duplicated part of application running on same instance. 

> Solution 

We try to minimize necessary application resource in each docker container, for example in Nginx service, we use `Alpine Linux` based docker image to reduce the cost of computing resource.

### Version Control
Since each service has its own version tag, it’s very difficult to determine an overall version combined every service. Plus we have database schema dependency every time we upgrade a individual service.

> Solution

We try to store all the service version tags and database schema status in separate database. This is extremely useful when it comes to situation like sudden DEMO request, we can roll back our service status to particular overall version. 

### Replica Issue
Replica issue is not only for Microservice, but since scaling services up is way too easy, we’ve encountered replica issue very often.  For example we have a cron-job task triggered every hour in one service A. Once service A is scaled up, cron-job also scales to 2 replica, then frequency of cron-job is suddenly doubled.

> Solution

We use Redis to lock all Async, cron-job like tasks. In some service we leverage `Celery Beat` and `Celery Single Beat` to handle replica issue for us.

### Redis Connection issue
There are many services in PJ relies on Redis. In Redis official document there is a maximum clients connection numbers set to 100,000. Unfortunately due to the characteristic of kubernete , every time we deploy a service it will delete the pod and create a new one, therefore causing a pending connection left in redis, eventually Redis will crash due to too many client connection. 

> Solution

It’s relatively easy, we only need to set `Redis` timeout to kill the idled connection. We can also add an application hook to close `Redis` connection when application was killed (We haven’t tried this yet.)

### Multiple Internal Connection Issue
For example, if I want to get user information from User Service. The work flow should be Login in A Service => Check member status in B Service  => Get Info from C Service. 
If the series of request failed at B service, should we rollback the A request? or should we proceed to C service ? 

> Solution

I think this is by far the most complicated issue we’ve encountered. Since it’s very much depending on our business logic, we usually solve these asynchronous request issues in application layer. We’re now studying `Kafka` and `RabbitMQ`, hoping one of them can be implemented in our next release. 
 
### Too Many Requests
One of our service is web console, and it gathers information from almost every single other services. It ends up that in dashboard page we have to fires dozens of APIs to get all the information we want, causing the series performance issue. 

> Solution 

We use our `API Gateway` written in `Node.js`. It provides the capability of request composition so that we don’t have to fire that many APIs from Front-end. In the future we’re going to add functions like Cache, Firewall, Payload Mapping and Traffic Control to our own API Gateway.
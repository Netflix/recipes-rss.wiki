RSS Edge service uses Hystrix to communicate with RSS Middle tier service. Install the [Hystrix dashboard](https://github.com/Netflix/Hystrix/tree/master/hystrix-dashboard) to display the latency, success and failure metrics for the Edge service calls. 

After a successful build, http://localhost:7979/hystrix-dashboard
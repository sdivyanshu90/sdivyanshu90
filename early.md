<p><a href="./README.md">← Divanshu Sharma</a></p>
<h2>Provider B takes over</h2>
<p>A disconnects while the gateway is waiting for its first chunk. In this example B is healthy, so the gateway opens a stream with B and forwards its answer.</p>
<img width="100%" src="./assets/early.svg" alt="Provider B takes over. A disconnects while the gateway is waiting for its first chunk. In this example B is healthy, so the gateway opens a stream with B and forwards its answer.">
<p><a href="./late.md">Move the disconnect later →</a> · <a href="https://github.com/sdivyanshu90/build-your-own-ai-gateway/blob/main/docs/reliability.md">Inspect the gateway’s failover rules</a></p>
<!-- Margin note: prepareStream awaits iterator.next() inside the failover loop. That first successful read commits the gateway to its upstream. -->

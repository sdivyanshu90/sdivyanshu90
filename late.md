<p><a href="./README.md">← Divanshu Sharma</a></p>
<h2>The partial answer ends here</h2>
<p>A has sent a chunk and the client has received it. When A disconnects, the stream ends without the final [DONE] event. The request log records “stream interrupted”.</p>
<img width="100%" src="./assets/late.svg" alt="The partial answer ends here. A has sent a chunk and the client has received it. When A disconnects, the stream ends without the final [DONE] event. The request log records “stream interrupted”.">
<p><a href="./early.md">Move the disconnect earlier →</a> · <a href="https://github.com/sdivyanshu90/build-your-own-ai-gateway/blob/main/docs/reliability.md">Inspect the gateway’s failover rules</a></p>
<!-- Margin note: prepareStream awaits iterator.next() inside the failover loop. That first successful read commits the gateway to its upstream. -->

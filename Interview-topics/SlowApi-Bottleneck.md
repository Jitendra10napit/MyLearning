# **How to identify, trace and fix bottlenecks in a .NET application**

A **bottleneck** occurs when one component of an application cannot process requests as quickly as the rest of the system. It limits the overall performance of the application.

For example, your healthcare application may have:

- 10,000 patients accessing the application.
- 5,000 appointment requests arriving at the same time.
- APIs running across multiple Azure App Service instances.
- A database that can process only a limited number of concurrent queries.

Even if your API servers are scalable, a slow database can become the bottleneck.

The key principle for a Solution Architect is:

**Don't optimize based on assumptions. Measure → Identify → Analyze → Fix → Validate.**

## **1. How does a bottleneck occur?**

Consider this appointment-booking request:

\#chatgpt-mermaid-\_r_7dr\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_7dr\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_7dr\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_7dr\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_7dr\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7dr\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_7dr\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_7dr\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_7dr\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_7dr\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_7dr\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_7dr\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_7dr\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_7dr\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_7dr\_ p{margin:0;}#chatgpt-mermaid-\_r_7dr\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7dr\_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7dr\_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7dr\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_7dr\_ .label text,#chatgpt-mermaid-\_r_7dr\_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7dr\_ .node rect,#chatgpt-mermaid-\_r_7dr\_ .node circle,#chatgpt-mermaid-\_r_7dr\_ .node ellipse,#chatgpt-mermaid-\_r_7dr\_ .node polygon,#chatgpt-mermaid-\_r_7dr\_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-\_r_7dr\_ .rough-node .label text,#chatgpt-mermaid-\_r_7dr\_ .node .label text,#chatgpt-mermaid-\_r_7dr\_ .image-shape .label,#chatgpt-mermaid-\_r_7dr\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_7dr\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_7dr\_ .rough-node .label,#chatgpt-mermaid-\_r_7dr\_ .node .label,#chatgpt-mermaid-\_r_7dr\_ .image-shape .label,#chatgpt-mermaid-\_r_7dr\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_7dr\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_7dr\_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_7dr\_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_7dr\_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-\_r_7dr\_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-\_r_7dr\_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_7dr\_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_7dr\_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_7dr\_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-\_r_7dr\_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_7dr\_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7dr\_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7dr\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_7dr\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7dr\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_7dr\_ .icon-shape,#chatgpt-mermaid-\_r_7dr\_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_7dr\_ .icon-shape p,#chatgpt-mermaid-\_r_7dr\_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-\_r_7dr\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_7dr\_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_7dr\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_7dr\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_7dr\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_7dr\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_7dr\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_7dr\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_7dr\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_7dr\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_7dr\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_7dr\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_7dr\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_7dr\_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r_7dr\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_7dr\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_7dr\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_7dr\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_7dr\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_7dr\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_7dr\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_7dr\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_7dr\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_7dr\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_7dr\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_7dr\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-\_r_7dr\_ .node rect,#chatgpt-mermaid-\_r_7dr\_ .node circle,#chatgpt-mermaid-\_r_7dr\_ .node ellipse,#chatgpt-mermaid-\_r_7dr\_ .node polygon,#chatgpt-mermaid-\_r_7dr\_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_7dr\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_7dr\_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_7dr\_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_7dr\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_7dr\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Angular ClientAPI Gateway.NET Web APIBusiness LogicSQL DatabaseResponse

Suppose the average processing time is:

| Component              | Processing time |
| ---------------------- | --------------- |
| API Gateway            | 20 ms           |
| .NET API               | 50 ms           |
| Business logic         | 30 ms           |
| SQL query              | 1,500 ms        |
| Response serialization | 20 ms           |
| **Total**              | **1,620 ms**    |

**Database is the bottleneck**

# **1,500 ms**

SQL query duration

Approximately 92.6% of total request time is spent in SQL.

In this scenario, optimizing C# code by 10 ms will have very little impact. We should investigate the database first.

## **2. Different types of bottlenecks**

| Bottleneck      | Symptoms                            | Possible reason                          |
| --------------- | ----------------------------------- | ---------------------------------------- |
| CPU             | CPU utilization consistently high   | Heavy calculations, inefficient loops    |
| Memory          | Memory usage keeps increasing       | Memory leaks, large object allocations   |
| Database        | Slow API responses                  | Missing indexes, locks, slow queries     |
| Network         | High response latency               | Network latency, external API delays     |
| Thread pool     | Requests queued, thread starvation  | Blocking calls, sync-over-async          |
| Connection pool | Requests wait for connections       | Connections not disposed, pool exhausted |
| Cache           | Database receives too many requests | Low cache hit ratio                      |
| Messaging       | Queue backlog increases             | Consumers process messages too slowly    |

## **3. How do we trace a bottleneck?**

For a .NET application deployed on Azure, I would use these tools:

[Azure Application Insights Icon & Logo | Dashboard Icons & Logos](https://images.openai.com/static-rsc-4/D2PQ9uBnCOnwPJIdIVV8BN61G6GBKIGLzV5iVeXXWNiLo_O6_yoJ2v9s_8ZSgeyZN9vn_3yLtI4fKpxqBTfDK_gU9_B5k7lY0vqUazmTf9m0db58s73imagtzDqcpQUpSUtanh0WJQMNbLHXcqkbdDLoLseMyiF9h2W_Zcsim2k?purpose=inline)

**Application Insights**

Request duration, dependencies, exceptions, distributed traces

[bigdoorsolutions](https://images.openai.com/static-rsc-4/oi8XM71RkZG4mH1SggRmK9eVEv49lTry-B24wwY8iXVBac8u2ZRNDIB_gghosJ9NzFhiWz_uG3GukkGsUL20LdBwlE09AvcCVpifsFL06grhKTZt63-bRSxZ3TUk--9nF5MGgMxV1Y48W9vPeFzqAf29CnjZ24Z6WOJD8ZYsI5M?purpose=inline)

**Azure Monitor**

CPU, memory, HTTP traffic, autoscaling and infrastructure metrics

[Microsoft SQL Server 2016 Standard](https://images.openai.com/static-rsc-4/F5lNkGBnLvdOwTN2IaD6-9CZe7OidElUzJQ5tmwHCNAQR0aKOTLZnEcyBXI5d2RSOgXq9jq1AnkCMTowSyfZMf3Mjjw_GL23d5ml_EWamUYegZ-C5ncLZGUNDeOZ0xdGBmiDApk7hOosDqtshUxwnV8tYMIaTaliYiNs0On01LE?purpose=inline)

**SQL Query Store**

Slow queries, execution plans, regressions and query statistics

[Profil oluşturma araçlarına genel bakış - Visual Studio (Windows) | Microsoft Learn](https://images.openai.com/static-rsc-4/vUYT6W1n117lY9V7deMR6m-QKBJQKf-4vQ2D_9o-Jrh77rrjSgYCDmbNWWVH9vU3vojdDMDzVWmF44SRLaDa61cyFi-sgJ1PWD44Li19whcw4IZn5GKCqkQOZowcMT8XXoeK9YiuSPoqvihIzr8Lxm6eXwO6vxC78izR4K1gfYo?purpose=inline)

**Visual Studio Profiler / dotnet-trace**

CPU hotspots, allocations and runtime performance

### **Step 1: Check API performance**

In Application Insights, open:

- Performance → Operations
- Investigate requests with high duration.
- Check request failure rate.
- Compare average duration with p95 and p99 latency.
- Identify which endpoint is slow.

Example:

| API              | Average  | P95      |
| ---------------- | -------- | -------- |
| Get Patients     | 100 ms   | 250 ms   |
| Book Appointment | 1,800 ms | 3,200 ms |
| Get Doctors      | 80 ms    | 120 ms   |
| Get Reports      | 2,500 ms | 5,000 ms |

Here, appointment booking and report retrieval need investigation.

Average latency alone can hide problems affecting a smaller number of users. P95 means 95% of requests complete within that duration.

### **Step 2: Trace the complete request**

Application Insights distributed tracing lets you follow a request across multiple services.

For example:

\#chatgpt-mermaid-\_r_7ek\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_7ek\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_7ek\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_7ek\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_7ek\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7ek\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_7ek\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_7ek\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_7ek\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_7ek\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_7ek\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_7ek\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_7ek\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_7ek\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_7ek\_ p{margin:0;}#chatgpt-mermaid-\_r_7ek\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7ek\_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7ek\_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7ek\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_7ek\_ .label text,#chatgpt-mermaid-\_r_7ek\_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7ek\_ .node rect,#chatgpt-mermaid-\_r_7ek\_ .node circle,#chatgpt-mermaid-\_r_7ek\_ .node ellipse,#chatgpt-mermaid-\_r_7ek\_ .node polygon,#chatgpt-mermaid-\_r_7ek\_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-\_r_7ek\_ .rough-node .label text,#chatgpt-mermaid-\_r_7ek\_ .node .label text,#chatgpt-mermaid-\_r_7ek\_ .image-shape .label,#chatgpt-mermaid-\_r_7ek\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_7ek\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_7ek\_ .rough-node .label,#chatgpt-mermaid-\_r_7ek\_ .node .label,#chatgpt-mermaid-\_r_7ek\_ .image-shape .label,#chatgpt-mermaid-\_r_7ek\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_7ek\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_7ek\_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_7ek\_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_7ek\_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-\_r_7ek\_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-\_r_7ek\_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_7ek\_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_7ek\_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_7ek\_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-\_r_7ek\_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_7ek\_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7ek\_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7ek\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_7ek\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7ek\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_7ek\_ .icon-shape,#chatgpt-mermaid-\_r_7ek\_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_7ek\_ .icon-shape p,#chatgpt-mermaid-\_r_7ek\_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-\_r_7ek\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_7ek\_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_7ek\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_7ek\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_7ek\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_7ek\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_7ek\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_7ek\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_7ek\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_7ek\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_7ek\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_7ek\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_7ek\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_7ek\_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r_7ek\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_7ek\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_7ek\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_7ek\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_7ek\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_7ek\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_7ek\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_7ek\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_7ek\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_7ek\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_7ek\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_7ek\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-\_r_7ek\_ .node rect,#chatgpt-mermaid-\_r_7ek\_ .node circle,#chatgpt-mermaid-\_r_7ek\_ .node ellipse,#chatgpt-mermaid-\_r_7ek\_ .node polygon,#chatgpt-mermaid-\_r_7ek\_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_7ek\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_7ek\_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_7ek\_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_7ek\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_7ek\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Appointment API: 1800 msPatient Service: 100 msDoctor Service: 150 msSQL Database: 1400 msNotification: 100 ms

Now we know the SQL dependency is taking most of the time.

Check:

- SQL dependency duration.
- Query execution plan.
- Number of rows scanned.
- Blocking and deadlocks.
- Database CPU and DTU/vCore utilization.
- Connection pool waiting time.

### **Step 3: Investigate the root cause**

Suppose the SQL query is:

```
SELECT *
FROM Appointments
WHERE PatientId = @PatientId
ORDER BY AppointmentDate DESC;
```

Possible problems:

- The `Appointments` table contains millions of records.
- No suitable index exists on `PatientId` and `AppointmentDate`.
- `SELECT *` retrieves unnecessary columns.
- SQL is performing a table scan.
- Another transaction is holding locks.

Check the execution plan and Query Store before deciding what to change.

For this query, an index might help:

```
CREATE INDEX IX_Appointments_Patient_Date
ON Appointments (PatientId, AppointmentDate DESC);
```

But validate the execution plan and workload first. Indexes also add write overhead and consume storage.

## **4. How to fix different bottlenecks**

### **A. Database bottleneck**

**Problem:** API is slow because queries take too long.

Solutions:

- Add appropriate indexes.
- Avoid N+1 queries in Entity Framework Core.
- Use pagination.
- Select only required columns.
- Optimize joins and execution plans.
- Use caching for frequently accessed, relatively static data.
- Investigate blocking and deadlocks.

Bad EF Core example:

```
var patients = await db.Patients.ToListAsync();

foreach (var patient in patients)
{
    patient.Appointments =
        await db.Appointments
            .Where(x => x.PatientId == patient.Id)
            .ToListAsync();
}
```

This can generate one query for patients and additional queries for each patient's appointments.

Better approach:

```
var patients = await db.Patients
    .Include(x => x.Appointments)
    .AsNoTracking()
    .ToListAsync();
```

For large datasets, project only the required fields and use pagination rather than loading every related record.

### **B. CPU bottleneck**

**Problem:** CPU utilization is consistently high.

Example: A healthcare report API performs intensive calculations on millions of records.

Solutions:

- Profile the code to find expensive methods.
- Optimize algorithms and loops.
- Avoid unnecessary object allocations.
- Use background processing for expensive report generation.
- Use parallel processing only when the work is independent and CPU-bound.

Example:

```
var results = await Task.Run(() =>
{
    return CalculateLargeReport(data);
});
```

This moves CPU work to a ThreadPool thread; it does not reduce the CPU work itself. For long-running report generation, a background worker is usually a better design.

### **C. Memory bottleneck**

**Problem:** Memory usage continuously increases, eventually causing garbage collection pressure or out-of-memory failures.

Common reasons:

- Keeping large collections in memory.
- Memory leaks caused by long-lived references.
- Incorrect singleton service design.
- Large object allocations.
- Reading entire files into memory.

Bad example:

```
var allRecords = await db.MedicalRecords.ToListAsync();
```

Better:

```
await foreach (var record in db.MedicalRecords
    .AsNoTracking()
    .AsAsyncEnumerable())
{
    await ProcessRecordAsync(record);
}
```

Use pagination or streaming appropriately, and profile memory to identify retained objects.

### **D. Thread pool starvation**

**Problem:** Requests are waiting even though the application isn't necessarily using all its CPU capacity.

A common mistake is blocking asynchronous operations:

```
public IActionResult GetPatient()
{
    var patient = _service.GetPatientAsync().Result;
    return Ok(patient);
}
```

Better:

```
public async Task<IActionResult> GetPatient()
{
    var patient = await _service.GetPatientAsync();
    return Ok(patient);
}
```

Avoid `.Result`, `.Wait()` and unnecessary `Task.Run()` in ASP.NET Core request processing.

### **E. External API or network bottleneck**

**Problem:** Appointment booking waits for an external insurance or laboratory API.

Instead of making a non-critical operation block the user request:

1. Save the appointment.
2. Publish an event to Azure Service Bus.
3. Process insurance verification asynchronously.
4. Retry transient failures.
5. Send failed messages to the dead-letter queue after the retry policy is exhausted.
6. Update the verification status when processing completes.

The user can receive an immediate booking confirmation while the non-critical integration continues in the background.

### **F. Connection pool bottleneck**

**Problem:** Requests wait to obtain a SQL connection.

Check:

- Whether connections and readers are disposed correctly.
- Whether long-running transactions are holding connections.
- Whether too many concurrent database operations are being executed.
- Whether the connection pool is saturated.

With EF Core, use short-lived `DbContext` instances through `AddDbContext` and avoid holding them across long-running work.

Increasing the connection pool size without investigating database capacity can make the problem worse.

## **5. How to trace using Application Insights**

For a .NET application, you can configure Application Insights:

```
dotnet add package Microsoft.ApplicationInsights.AspNetCore
```

In `Program.cs`:

```
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddApplicationInsightsTelemetry();

builder.Services.AddControllers();

var app = builder.Build();

app.MapControllers();

app.Run();
```

Configure the Application Insights connection string using application configuration or environment variables.

You can then inspect requests, dependencies, exceptions and distributed traces in Azure.

**Example KQL: Find slow API requests**

```
requests
| where timestamp > ago(1h)
| summarize
    TotalRequests = count(),
    AvgDuration = avg(duration),
    P95Duration = percentile(duration, 95)
    by name
| order by P95Duration desc
```

**Find slow dependencies**

```
dependencies
| where timestamp > ago(1h)
| summarize
    Calls = count(),
    AvgDuration = avg(duration),
    P95Duration = percentile(duration, 95)
    by target, name
| order by P95Duration desc
```

**Find failed requests**

```
requests
| where timestamp > ago(1h)
| where success == false
| project timestamp, name, resultCode,
          duration, operation_Id
| order by timestamp desc
```

`operation_Id` helps correlate requests and their dependencies in the same distributed operation.

Note: Application Insights can collect useful telemetry automatically, but custom spans and dependency instrumentation may be needed to see internal business-operation timings.

## **6. Real-world example: Healthcare application under heavy load**

Suppose 5,000 patients try to book appointments during a morning rush.

**Initial production symptoms**

# **4.5 sec**

API P95 latency

# **95%**

Database CPU

# **70%**

API CPU

# **500**

Requests waiting / failing (illustrative)

**Investigation findings**

1. Appointment API makes multiple database queries.
2. Missing indexes cause expensive scans.
3. Multiple requests compete for the same appointment slot.
4. Notification API calls are happening synchronously.
5. Database CPU and connection waits increase under load.

   **Fixes implemented**

- Optimize SQL queries and indexes.
- Use transactions and unique constraints for booking.
- Move notifications to Azure Service Bus.
- Add Redis caching for doctor availability where appropriate.
- Introduce pagination and reduce unnecessary database calls.
- Scale API instances and database resources based on measured demand.

  Expected outcome

  Lower API latency, fewer database calls, better throughput and more reliable booking.

*These are illustrative numbers and improvements, not measured benchmark results.*

## **7. What is your systematic approach as a Solution Architect?**

\#chatgpt-mermaid-\_r_7h1\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_7h1\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_7h1\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_7h1\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_7h1\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7h1\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_7h1\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_7h1\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_7h1\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_7h1\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_7h1\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_7h1\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_7h1\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_7h1\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_7h1\_ p{margin:0;}#chatgpt-mermaid-\_r_7h1\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7h1\_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7h1\_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7h1\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_7h1\_ .label text,#chatgpt-mermaid-\_r_7h1\_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7h1\_ .node rect,#chatgpt-mermaid-\_r_7h1\_ .node circle,#chatgpt-mermaid-\_r_7h1\_ .node ellipse,#chatgpt-mermaid-\_r_7h1\_ .node polygon,#chatgpt-mermaid-\_r_7h1\_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-\_r_7h1\_ .rough-node .label text,#chatgpt-mermaid-\_r_7h1\_ .node .label text,#chatgpt-mermaid-\_r_7h1\_ .image-shape .label,#chatgpt-mermaid-\_r_7h1\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_7h1\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_7h1\_ .rough-node .label,#chatgpt-mermaid-\_r_7h1\_ .node .label,#chatgpt-mermaid-\_r_7h1\_ .image-shape .label,#chatgpt-mermaid-\_r_7h1\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_7h1\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_7h1\_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_7h1\_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_7h1\_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-\_r_7h1\_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-\_r_7h1\_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_7h1\_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_7h1\_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_7h1\_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-\_r_7h1\_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_7h1\_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7h1\_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7h1\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_7h1\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_7h1\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_7h1\_ .icon-shape,#chatgpt-mermaid-\_r_7h1\_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_7h1\_ .icon-shape p,#chatgpt-mermaid-\_r_7h1\_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-\_r_7h1\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_7h1\_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_7h1\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_7h1\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_7h1\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_7h1\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_7h1\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_7h1\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_7h1\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_7h1\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_7h1\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_7h1\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_7h1\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_7h1\_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r_7h1\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_7h1\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_7h1\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_7h1\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_7h1\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_7h1\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_7h1\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_7h1\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_7h1\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_7h1\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_7h1\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_7h1\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-\_r_7h1\_ .node rect,#chatgpt-mermaid-\_r_7h1\_ .node circle,#chatgpt-mermaid-\_r_7h1\_ .node ellipse,#chatgpt-mermaid-\_r_7h1\_ .node polygon,#chatgpt-mermaid-\_r_7h1\_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_7h1\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_7h1\_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_7h1\_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_7h1\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_7h1\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Users report slow applicationCheck Azure MonitorIdentify affected APITrace request in ApplicationInsightsFind slow dependency orcodeAnalyze root causeImplement optimizationLoad testPerformance improved?Deploy and monitorYesNo

I would follow these steps:

1. **Measure:** Establish baseline latency, throughput, error rate, CPU and memory.
2. **Locate:** Identify the slow endpoint and affected dependency.
3. **Trace:** Follow the request using correlation IDs and distributed tracing.
4. **Analyze:** Determine the actual root cause.
5. **Optimize:** Fix the component responsible for the bottleneck.
6. **Validate:** Run load tests and compare p95/p99 latency, throughput and error rate.
7. **Monitor:** Verify that the improvement remains stable in production.

## **8. Interview questions to prepare**

| Interviewer asks                       | Key point to explain                                           |
| -------------------------------------- | -------------------------------------------------------------- |
| How do you identify a bottleneck?      | Application Insights, Azure Monitor and profiling              |
| How do you find a slow SQL query?      | Query Store and execution plans                                |
| What if CPU is high?                   | CPU profiling and algorithm optimization                       |
| What if memory increases continuously? | Memory profiling and GC analysis                               |
| What if API requests are queued?       | Thread pool starvation, connection pool, downstream latency    |
| What if one microservice is slow?      | Distributed tracing, timeout and circuit breaker               |
| What if database is overloaded?        | Query optimization, caching, scaling and read/write separation |
| How do you verify a fix?               | Load testing and before/after metrics                          |

## **9. A strong interview answer**

> In my application, I follow a systematic approach to identify performance bottlenecks.
>
> First, I monitor the application using Azure Monitor and Application Insights to identify slow APIs, high CPU, memory consumption and failed requests.
>
> Next, I use distributed tracing to identify which component is consuming more time, whether it is application logic, SQL database, Redis or an external API.
>
> Once I identify the bottleneck, I investigate its root cause. For example, if SQL is slow, I analyze execution plans, indexes, blocking and query performance.
>
> Based on the findings, I optimize the component. I might introduce caching, asynchronous processing, query optimization, pagination or horizontal scaling.
>
> Finally, I perform load testing and compare the results against the baseline before deploying the changes to production.

## **10. Test your understanding**

**Bottleneck troubleshooting quiz**

0/3 answered

**1. Your API takes 2 seconds. Application Insights shows SQL dependency taking 1.8 seconds. What should you investigate first?**

Increase API instances

SQL execution plan, indexes and blocking

Rewrite the API in another language

**2. CPU is low, but requests are waiting and ThreadPool queue length is increasing. What could be the issue?**

Thread pool starvation

Missing database index only

High CPU calculations

**3. An external laboratory API is slow, but appointment booking should remain responsive. What would you do?**

Wait synchronously for the lab API

Move the integration to asynchronous messaging

Increase SQL indexes

Check answers

**One important architect-level concept:** Scaling does not always fix a bottleneck. If 10 API instances are all waiting for the same overloaded database, adding more API instances can actually increase database pressure. Always identify the constrained resource before scaling.

<html>
<body>
<!--StartFragment--><h1 data-start="201" data-end="248"><strong data-start="203" data-end="248">Software Design Document (SDD) — The Hive</strong></h1>
<h2 data-start="250" data-end="268"><strong data-start="253" data-end="268">1. Overview</strong></h2>
<p data-start="269" data-end="617"><strong data-start="269" data-end="281">The Hive</strong> is a community-oriented service exchange platform based on a <em data-start="343" data-end="353">TimeBank</em> model, where users trade skills and favors using credits called <strong data-start="418" data-end="430">beellars</strong> (1 hour = 1 beellar).<br data-start="452" data-end="455">
Members can create and browse <strong data-start="485" data-end="495">Offers</strong> and <strong data-start="500" data-end="509">Needs</strong>, connect through a <strong data-start="529" data-end="542">Handshake</strong> mechanism, and manage their activities via an interactive <strong data-start="601" data-end="616">Service Map</strong>.</p>
<hr data-start="619" data-end="622">
<h2 data-start="624" data-end="653"><strong data-start="627" data-end="653">2. System Architecture</strong></h2>
<h3 data-start="655" data-end="687"><strong data-start="659" data-end="687">2.1 Layered Architecture</strong></h3>
<p data-start="688" data-end="761">The Hive follows a <strong data-start="707" data-end="724">client–server</strong> architecture with three main layers:</p>
<ul data-start="763" data-end="1336">
<li data-start="763" data-end="952">
<p data-start="765" data-end="790"><strong data-start="765" data-end="788">Frontend (React.js)</strong></p>
<ul data-start="793" data-end="952">
<li data-start="793" data-end="835">
<p data-start="795" data-end="835">Built with React Router for navigation</p>
</li>
<li data-start="838" data-end="893">
<p data-start="840" data-end="893">Displays Offers/Needs on an interactive Leaflet map</p>
</li>
<li data-start="896" data-end="952">
<p data-start="898" data-end="952">Communicates with backend APIs via RESTful endpoints</p>
</li>
</ul>
</li>
<li data-start="954" data-end="1192">
<p data-start="956" data-end="993"><strong data-start="956" data-end="991">Backend (Django REST Framework)</strong></p>
<ul data-start="996" data-end="1192">
<li data-start="996" data-end="1075">
<p data-start="998" data-end="1075">Handles authentication (JWT tokens), Offer/Need creation, and user profiles</p>
</li>
<li data-start="1078" data-end="1138">
<p data-start="1080" data-end="1138">Implements the TimeBank logic and transaction management</p>
</li>
<li data-start="1141" data-end="1192">
<p data-start="1143" data-end="1192">Provides RESTful APIs for all data interactions</p>
</li>
</ul>
</li>
<li data-start="1194" data-end="1336">
<p data-start="1196" data-end="1223"><strong data-start="1196" data-end="1221">Database (PostgreSQL)</strong></p>
<ul data-start="1226" data-end="1336">
<li data-start="1226" data-end="1291">
<p data-start="1228" data-end="1291">Stores users, offers, needs, handshakes, and transaction logs</p>
</li>
<li data-start="1294" data-end="1336">
<p data-start="1296" data-end="1336">Uses Django ORM for relational mapping</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1338" data-end="1341">
<h2 data-start="1343" data-end="1370"><strong data-start="1346" data-end="1370">3. Component Diagram</strong></h2>
<pre class="overflow-visible!" data-start="1372" data-end="2267"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>+</span><span><span class="hljs-comment">---------------------+        REST API        +---------------------+</span></span><span>
|     React Frontend  | &lt;</span><span><span class="hljs-comment">--------------------&gt; |  Django REST Backend |</span></span><span>
|  - Home, </span><span><span class="hljs-keyword">Login</span></span><span>, Map |                       |  - Offers/Needs API  |
|  - </span><span><span class="hljs-keyword">Create</span></span><span> Offer UI  |                       |  - Auth (JWT)        |
+</span><span><span class="hljs-comment">---------------------+                       +----------+-----------+</span></span><span>
                                                         |
                                                         |
                                                +</span><span><span class="hljs-comment">------------------+</span></span><span>
                                                |   PostgreSQL DB  |
                                                |  - Users </span><span><span class="hljs-keyword">Table</span></span><span>   |
                                                |  - Offers/Needs  |
                                                |  - Handshakes    |
                                                +</span><span><span class="hljs-comment">------------------+</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2269" data-end="2272">
<h2 data-start="2274" data-end="2295"><strong data-start="2277" data-end="2295">4. Data Design</strong></h2>
<h3 data-start="2297" data-end="2318"><strong data-start="2301" data-end="2318">Main Entities</strong></h3>
<ul data-start="2319" data-end="2719">
<li data-start="2319" data-end="2384">
<p data-start="2321" data-end="2384"><strong data-start="2321" data-end="2329">User</strong><br data-start="2329" data-end="2332">
<code data-start="2334" data-end="2338">id</code>, <code data-start="2340" data-end="2350">username</code>, <code data-start="2352" data-end="2359">email</code>, <code data-start="2361" data-end="2366">bio</code>, <code data-start="2368" data-end="2384">total_beellars</code></p>
</li>
<li data-start="2385" data-end="2468">
<p data-start="2387" data-end="2468"><strong data-start="2387" data-end="2396">Offer</strong><br data-start="2396" data-end="2399">
<code data-start="2401" data-end="2405">id</code>, <code data-start="2407" data-end="2420">provider_id</code>, <code data-start="2422" data-end="2429">title</code>, <code data-start="2431" data-end="2444">description</code>, <code data-start="2446" data-end="2456">location</code>, <code data-start="2458" data-end="2468">duration</code></p>
</li>
<li data-start="2469" data-end="2552">
<p data-start="2471" data-end="2552"><strong data-start="2471" data-end="2479">Need</strong><br data-start="2479" data-end="2482">
<code data-start="2484" data-end="2488">id</code>, <code data-start="2490" data-end="2504">requester_id</code>, <code data-start="2506" data-end="2513">title</code>, <code data-start="2515" data-end="2528">description</code>, <code data-start="2530" data-end="2540">location</code>, <code data-start="2542" data-end="2552">duration</code></p>
</li>
<li data-start="2553" data-end="2641">
<p data-start="2555" data-end="2641"><strong data-start="2555" data-end="2568">Handshake</strong><br data-start="2568" data-end="2571">
<code data-start="2573" data-end="2577">id</code>, <code data-start="2579" data-end="2589">offer_id</code>, <code data-start="2591" data-end="2600">need_id</code>, <code data-start="2602" data-end="2610">status</code> (pending, accepted, completed)</p>
</li>
<li data-start="2642" data-end="2719">
<p data-start="2644" data-end="2719"><strong data-start="2644" data-end="2659">Transaction</strong><br data-start="2659" data-end="2662">
<code data-start="2664" data-end="2668">id</code>, <code data-start="2670" data-end="2681">sender_id</code>, <code data-start="2683" data-end="2696">receiver_id</code>, <code data-start="2698" data-end="2706">amount</code>, <code data-start="2708" data-end="2719">timestamp</code></p>
</li>
</ul>
<hr data-start="2721" data-end="2724">
<h2 data-start="2726" data-end="2751"><strong data-start="2729" data-end="2751">5. Functional Flow</strong></h2>
<ol data-start="2753" data-end="3245">
<li data-start="2753" data-end="2853">
<p data-start="2756" data-end="2853"><strong data-start="2756" data-end="2779">User Authentication</strong><br data-start="2779" data-end="2782">
Users register or log in; JWT tokens are issued for secure access.</p>
</li>
<li data-start="2854" data-end="2955">
<p data-start="2857" data-end="2955"><strong data-start="2857" data-end="2882">Creating Offers/Needs</strong><br data-start="2882" data-end="2885">
Authenticated users post services or requests via frontend forms.</p>
</li>
<li data-start="2956" data-end="3054">
<p data-start="2959" data-end="3054"><strong data-start="2959" data-end="2976">Map Rendering</strong><br data-start="2976" data-end="2979">
Leaflet loads all Offers/Needs near user’s coordinates using MapTiler.</p>
</li>
<li data-start="3055" data-end="3147">
<p data-start="3058" data-end="3147"><strong data-start="3058" data-end="3071">Handshake</strong><br data-start="3071" data-end="3074">
When two users agree, a handshake record is created in the database.</p>
</li>
<li data-start="3148" data-end="3245">
<p data-start="3151" data-end="3245"><strong data-start="3151" data-end="3171">Beellar Transfer</strong><br data-start="3171" data-end="3174">
Upon completion, backend updates balances in both users’ profiles.</p>
</li>
</ol>
<hr data-start="3247" data-end="3250">
<h2 data-start="3252" data-end="3278"><strong data-start="3255" data-end="3278">6. Technology Stack</strong></h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Layer | Technology
-- | --
Frontend | React.js, Leaflet.js, MapTiler
Backend | Django + Django REST Framework
Database | PostgreSQL
Deployment | Docker Compose + Render Cloud
Version Control | GitHub (SWE573-Kenan-s-Repo)

</div></div>
<hr data-start="3543" data-end="3546">
<h2 data-start="3548" data-end="3580"><strong data-start="3551" data-end="3580">7. Security &amp; Scalability</strong></h2>
<ul data-start="3581" data-end="3737">
<li data-start="3581" data-end="3627">
<p data-start="3583" data-end="3627">JWT-based authentication for API endpoints</p>
</li>
<li data-start="3628" data-end="3669">
<p data-start="3630" data-end="3669">Role-based permissions (admin / user)</p>
</li>
<li data-start="3670" data-end="3737">
<p data-start="3672" data-end="3737">Containerized deployment for easy scaling and CI/CD integration</p></li></ul><!--EndFragment-->
</body>
</html>
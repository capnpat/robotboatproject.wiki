<h1 data-start="303" data-end="342">IndiVoyager Satellite Command Guide</h1>
<p data-start="343" data-end="372"><strong data-start="343" data-end="372">(RockBLOCK / Iridium SBD)</strong></p>
<p data-start="374" data-end="626">This document defines <strong data-start="396" data-end="418">all valid commands</strong> that can be sent to the IndiVoyager autonomous surface vessel via satellite once it is at sea. It explains <strong data-start="526" data-end="552">how to format commands</strong>, what <strong data-start="559" data-end="569">uplink</strong> and <strong data-start="574" data-end="581">ACK</strong> messages mean, and what responses to expect.</p>
<p data-start="628" data-end="730">All commands are designed to be <strong data-start="660" data-end="687">short, robust, and safe</strong> for use over an unreliable satellite link.</p>
<hr data-start="732" data-end="735">
<h2 data-start="737" data-end="755">1. Key Concepts</h2>
<h3 data-start="757" data-end="774">Uplink vs ACK</h3>
<ul data-start="775" data-end="1012">
<li data-start="775" data-end="884">
<p data-start="777" data-end="884"><strong data-start="777" data-end="813">Uplink (MT – Mobile Terminated):</strong><br data-start="813" data-end="816">
A message sent <strong data-start="833" data-end="848">to the boat</strong> via the RockBLOCK satellite system.</p>
</li>
<li data-start="885" data-end="1012">
<p data-start="887" data-end="1012"><strong data-start="887" data-end="920">ACK (MO – Mobile Originated):</strong><br data-start="920" data-end="923">
A message sent <strong data-start="940" data-end="969">from the boat back to you</strong>, confirming success or reporting an error.</p>
</li>
</ul>
<p data-start="1014" data-end="1040">Satellite messages may be:</p>
<ul data-start="1041" data-end="1088">
<li data-start="1041" data-end="1050">
<p data-start="1043" data-end="1050">delayed</p>
</li>
<li data-start="1051" data-end="1063">
<p data-start="1053" data-end="1063">duplicated</p>
</li>
<li data-start="1064" data-end="1088">
<p data-start="1066" data-end="1088">delivered out of order</p>
</li>
</ul>
<p data-start="1090" data-end="1182">Because of this, every command includes a <strong data-start="1132" data-end="1146">Command ID</strong> so replies can be matched reliably.</p>
<hr data-start="1184" data-end="1187">
<h2 data-start="1189" data-end="1233">2. Message Length Limits (RockBLOCK 9603)</h2>
<ul data-start="1235" data-end="1325">
<li data-start="1235" data-end="1276">
<p data-start="1237" data-end="1276"><strong data-start="1237" data-end="1258">Uplink (to boat):</strong> max <strong data-start="1263" data-end="1276">270 bytes</strong></p>
</li>
<li data-start="1277" data-end="1325">
<p data-start="1279" data-end="1325"><strong data-start="1279" data-end="1307">ACK / reply (from boat):</strong> max <strong data-start="1312" data-end="1325">340 bytes</strong></p>
</li>
</ul>
<p data-start="1327" data-end="1397">All commands in this guide are designed to be <strong data-start="1373" data-end="1396">well under 50 bytes</strong>.</p>
<hr data-start="1399" data-end="1402">
<h2 data-start="1404" data-end="1433">3. Command Format (Uplink)</h2>
<h3 data-start="1435" data-end="1454">Required syntax</h3>
<pre class="overflow-visible! px-0!" data-start="1455" data-end="1498"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="language-xml"><span class="hljs-tag">&lt;<span class="hljs-name">ID</span></span></span></span><span>&gt;:</span><span><span class="hljs-tag">&lt;<span class="hljs-name">COMMAND</span></span></span><span>&gt;[,</span><span><span class="hljs-tag">&lt;<span class="hljs-name">ARG1</span></span></span><span>&gt;[,</span><span><span class="hljs-tag">&lt;<span class="hljs-name">ARG2</span></span></span><span>&gt;...]]
</span></span></code></div></div></pre>
<h3 data-start="1500" data-end="1509">Rules</h3>
<ul data-start="1510" data-end="1653">
<li data-start="1510" data-end="1542">
<p data-start="1512" data-end="1542"><code data-start="1512" data-end="1518">&lt;ID&gt;</code> is an integer <strong data-start="1533" data-end="1542">0–255</strong></p>
</li>
<li data-start="1543" data-end="1554">
<p data-start="1545" data-end="1554">No spaces</p>
</li>
<li data-start="1555" data-end="1590">
<p data-start="1557" data-end="1590">Arguments are <strong data-start="1571" data-end="1590">comma-separated</strong></p>
</li>
<li data-start="1591" data-end="1627">
<p data-start="1593" data-end="1627">Use decimal numbers where required</p>
</li>
<li data-start="1628" data-end="1653">
<p data-start="1630" data-end="1653">One command per message</p>
</li>
</ul>
<h3 data-start="1655" data-end="1667">Examples</h3>
<pre class="overflow-visible! px-0!" data-start="1668" data-end="1739"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-section">12:STOP</span></span><span>
</span><span><span class="hljs-section">31:PWR,DRIFT</span></span><span>
</span><span><span class="hljs-section">44:WPSET,3,-31.9316,115.90158,10</span></span><span>
</span><span><span class="hljs-section">70:STATUS</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1741" data-end="1744">
<h2 data-start="1746" data-end="1782">4. ACK Format (Downlink Response)</h2>
<h3 data-start="1784" data-end="1795">Success</h3>
<pre class="overflow-visible! px-0!" data-start="1796" data-end="1850"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-selector-tag">A</span></span><span>,&lt;ID&gt;,&lt;CMD&gt;,OK</span><span><span class="hljs-selector-attr">[,&lt;KEY=VALUE&gt;[,&lt;KEY=VALUE&gt;...]</span></span><span>]
</span></span></code></div></div></pre>
<h3 data-start="1852" data-end="1861">Error</h3>
<pre class="overflow-visible! px-0!" data-start="1862" data-end="1904"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="language-xml">A,<span class="hljs-tag">&lt;<span class="hljs-name">ID</span></span></span></span><span>&gt;,</span><span><span class="hljs-tag">&lt;<span class="hljs-name">CMD</span></span></span><span>&gt;,ER,</span><span><span class="hljs-tag">&lt;<span class="hljs-name">ECODE</span></span></span><span>&gt;[,</span><span><span class="hljs-tag">&lt;<span class="hljs-name">DETAIL</span></span></span><span>&gt;]
</span></span></code></div></div></pre>
<h3 data-start="1906" data-end="1918">Examples</h3>
<pre class="overflow-visible! px-0!" data-start="1919" data-end="1984"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>A,31,PWR,OK,MODE=DRIFT,ESC=90
A,44,WPSET,ER,BADIDX,MAX=10
</span></span></code></div></div></pre>
<hr data-start="1986" data-end="1989">
<h2 data-start="1991" data-end="2008">5. Error Codes</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Code | Meaning
-- | --
BADFMT | Message could not be parsed
BADCMD | Unknown command
BADARG | Wrong argument count or type
BADRNG | Value out of allowed range
BADIDX | Waypoint index invalid
LOCKED | Blocked by safety lockout
DENY | Not allowed in current mode
FAIL | Internal failure

</div></div>
<hr data-start="6210" data-end="6213">
<h2 data-start="6215" data-end="6259">7. Recommended Minimal At-Sea Command Set</h2>
<p data-start="6260" data-end="6299">For early missions, this is sufficient:</p>
<ul data-start="6301" data-end="6431">
<li data-start="6301" data-end="6337">
<p data-start="6303" data-end="6337"><code data-start="6303" data-end="6309">STOP</code>, <code data-start="6311" data-end="6317">KILL</code>, <code data-start="6319" data-end="6327">UNLOCK</code>, <code data-start="6329" data-end="6337">RESUME</code></p>
</li>
<li data-start="6338" data-end="6367">
<p data-start="6340" data-end="6367"><code data-start="6340" data-end="6350">PWR,AUTO</code>, <strong data-start="6352" data-end="6367"><code data-start="6354" data-end="6365">PWR,DRIFT</code></strong></p>
</li>
<li data-start="6368" data-end="6394">
<p data-start="6370" data-end="6394"><code data-start="6370" data-end="6381">MODE,AUTO</code>, <code data-start="6383" data-end="6394">MODE,SAFE</code></p>
</li>
<li data-start="6395" data-end="6413">
<p data-start="6397" data-end="6413"><code data-start="6397" data-end="6404">WPSET</code>, <code data-start="6406" data-end="6413">WPCUR</code></p>
</li>
<li data-start="6414" data-end="6431">
<p data-start="6416" data-end="6431"><code data-start="6416" data-end="6424">STATUS</code>, <code data-start="6426" data-end="6431">POS</code></p></li></ul>
<!-- START doctoc -->
<!-- END doctoc -->

# BTI
<h1>1.  Physics behind</h1>
<p1><tab>The gate oxide forms trap with minority charge carrier when it remains on for prolonged periods under high temperature</tab></p1>
<p1><tab>As a result the threshold voltage Vt changes</tab></p1>
<p1><tab>for PMOS- NBTI</tab></p1>
<p1><tab>for NMOS- PBTI</tab></p1>

<h1>2.  Mitigation steps</h1>
<li><tab><h3>2.1 Keep the transistor in cut off mode when off</h3></tab></li>
<li><tab><h3>2.2 Keep the transistor on-off cycle balanced so that there is recovery</h3></tab></li>
<li><tab><h3>2.3 Prevent junction temperature rise</h3></tab></li>

<h1>3. BTI Detection</h1>
<li><tab><h3>3.1 Ring Oscillator deviation (RO) </h3></tab></li>
<li><tab><h3>3.2 Canary / Slack-Monitoring Flip-Flops </h3></tab></li>

<h1>4.  Testing</h1>
<tab><h3>4.1  what is burn-in</h3></tab>
<tab><p1>burn-in test is a reliability screening process that accelerates the failure mechanisms behind early field failures ("infant mortality") by stressing integrated circuits under elevated operating temperatures and voltages.</p1></tab>
<tab><p1>In short, most production test steps verify whether a chip works right now (functionality and performance), whereas burn-in tries to predict and force failures in chips that work now but would die early later.</p1></tab>

<h1>5.Asynchronous signal generating and consuming logic that suffer BTI</h1>
<tab><h3>5.1 Why Asynchronous signals suffer most</h3></tab>
<p1><tab><li>Signals that cross voltage and clock domain often are held without a clock and can remain in that logic state for longer, the logic fed by this signal, when it holds a gate for long enough can be subject to BTI</li></tab></p1>
<p1><tab><li>These signals are powerup, reset, enable, FIFO full, FIFO empty pointer</li></tab></p1>

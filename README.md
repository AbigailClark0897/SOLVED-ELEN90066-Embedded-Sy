Download Link: https://assignmentchef.com/product/SOLVED-ELEN90066-Embedded-Sy

<p></p>
<p>
	<span><strong>Department&nbsp;of&nbsp;Electrical&nbsp;and&nbsp;Electronic&nbsp;Engineering</strong></span> 
</p>
<p>
	<span><strong>ELEN90066&nbsp;Embedded&nbsp;System&nbsp;Design</strong></span> 
</p>
<p>
	<span><strong>Kobuki</strong></span><span><strong> </strong></span><span><strong>Obstacle</strong></span><span><strong> </strong></span><span><strong>Course</strong></span><span><strong> </strong></span><span><strong>Project</strong></span> 
</p>

	<p>
		<b>Overview</b> 
	</p>
	<p align="justify">
		The&nbsp;first&nbsp;SIX&nbsp;workshops (Workshops &nbsp;1—6) for &nbsp;the&nbsp;subject&nbsp;comprised&nbsp;a&nbsp;structured&nbsp;sequence&nbsp;of&nbsp;laboratory&nbsp;exercises&nbsp;designed&nbsp;to&nbsp;give&nbsp;you&nbsp;experience and&nbsp;develop&nbsp;competency&nbsp;in &nbsp;a&nbsp;real-life&nbsp;embedded&nbsp;system,&nbsp;a&nbsp;Kobuki&nbsp;robot&nbsp;platform,&nbsp;and&nbsp;the&nbsp;tools&nbsp;used&nbsp;to&nbsp;program&nbsp;it. The&nbsp;next&nbsp;THREE workshop sessions&nbsp;(Workshops 7—9) are devoted&nbsp;to optimising&nbsp;the&nbsp;design&nbsp;of the&nbsp;Kobuki&nbsp;in&nbsp;order&nbsp;to&nbsp;navigate&nbsp;an&nbsp;obstacle&nbsp;course&nbsp;in&nbsp;the&nbsp;final&nbsp;workshop&nbsp;in&nbsp;Week 12 of&nbsp;the semester.&nbsp;There&nbsp;are&nbsp;no&nbsp;in-class&nbsp;tasks&nbsp;to&nbsp;be&nbsp;performed&nbsp;so&nbsp;it&nbsp;is&nbsp;up&nbsp;to&nbsp;your&nbsp;team&nbsp;to&nbsp;determine&nbsp;how&nbsp;to&nbsp;best&nbsp;spend your workshop time.&nbsp;You will&nbsp;be&nbsp;writing&nbsp;a&nbsp;team&nbsp;report&nbsp;that&nbsp;documents&nbsp;your&nbsp;design&nbsp;and testing&nbsp;procedure&nbsp;so&nbsp;it&nbsp;is&nbsp;important&nbsp;that&nbsp;you&nbsp;document&nbsp;your&nbsp;design, implementation&nbsp;and&nbsp;testing&nbsp;procedure&nbsp;as you go. Your&nbsp;Kobuki obstacle&nbsp;course&nbsp;algorithm&nbsp;MUST be&nbsp;coded&nbsp;as&nbsp;a&nbsp;Finite&nbsp;State&nbsp;Machine&nbsp;(FSM)&nbsp;in&nbsp;either&nbsp;C&nbsp;or&nbsp;LabView.
	</p>
	<p>
		<b>Obstacle</b><b> </b><b>Course</b><b> </b><b>Design</b><b> </b><b>Requirements</b> 
	</p>
	<p align="justify">
		The&nbsp;“B0”&nbsp;button&nbsp;on&nbsp;the&nbsp;Kobuki&nbsp;is&nbsp;referred&nbsp;to&nbsp;as&nbsp;the&nbsp;“Play”&nbsp;button.&nbsp;For&nbsp;CyberSim,&nbsp;a&nbsp;separate&nbsp;“Play”&nbsp;button&nbsp;has&nbsp;been&nbsp;added&nbsp;on&nbsp;top&nbsp;of&nbsp;the&nbsp;Kobuki&nbsp;top&nbsp;view&nbsp;which&nbsp;maps&nbsp;to&nbsp;the <span>“B0”</span> button.&nbsp;The&nbsp;following&nbsp;are&nbsp;the&nbsp;design&nbsp;requirements&nbsp;for&nbsp;the&nbsp;obstacle&nbsp;course&nbsp;navigation&nbsp;of the&nbsp;robot.
	</p>
	<p>
		1. <b>Startup</b>:&nbsp;When&nbsp;powered&nbsp;on&nbsp;or&nbsp;reset, the&nbsp;robot&nbsp;shall&nbsp;not&nbsp;move&nbsp;until&nbsp;the <span>“</span>Play”&nbsp;button&nbsp;is pressed.
	</p>
	<p>
		2. <b>Run</b>: &nbsp;The&nbsp;robot&nbsp;shall&nbsp;begin&nbsp;movement&nbsp;the&nbsp;first&nbsp;time&nbsp;the&nbsp;“Play” &nbsp;button&nbsp;is&nbsp;pressed&nbsp;and&nbsp;continue&nbsp;running&nbsp;until&nbsp;paused&nbsp;or&nbsp;stopped.
	</p>
	<p>
		(a) <b>Ground</b><b> </b><b>Orientation</b>: &nbsp;The&nbsp;ground&nbsp;orientation&nbsp;of&nbsp;your&nbsp;robot&nbsp;is&nbsp;the&nbsp;direction&nbsp;the&nbsp;front&nbsp;of&nbsp;the&nbsp;robot&nbsp;is&nbsp;pointing&nbsp;when&nbsp;it&nbsp;first&nbsp;runs. &nbsp;The&nbsp;ground&nbsp;orientation&nbsp;does&nbsp;not&nbsp;change&nbsp;after&nbsp;subsequent&nbsp;pausing/resuming;&nbsp;only&nbsp;after&nbsp;a&nbsp;power&nbsp;cycle,&nbsp;reprogram&nbsp;or&nbsp;restart&nbsp;of the&nbsp;robot&nbsp;or&nbsp;its&nbsp;embedded&nbsp;controller.
	</p>
	<p>
		(b) <b>Drive</b>: &nbsp;Your&nbsp;robot&nbsp;shall&nbsp;maintain&nbsp;ground&nbsp;orientation&nbsp;and&nbsp;drive&nbsp;forward&nbsp;while&nbsp;on level&nbsp;ground&nbsp;and&nbsp;clear&nbsp;of obstacles.
	</p>
	<p>
		(c) <b>Obstacle</b><b> </b><b>Avoidance</b>:&nbsp;Your&nbsp;robot&nbsp;shall&nbsp;avoid&nbsp;obstacles.
	</p>
	<p>
		i. <b>Cliff</b><b> </b><b>Avoidance</b>:&nbsp;Your&nbsp;robot&nbsp;shall&nbsp;not&nbsp;fall&nbsp;off&nbsp;of&nbsp;cliffs&nbsp;or&nbsp;edges.
	</p>
	<p>
		ii. <b>Wheel</b><b> </b><b>Hazard</b><b> </b><b>Avoidance</b>:&nbsp;Your&nbsp;robot&nbsp;shall&nbsp;avoid&nbsp;one&nbsp;or&nbsp;more&nbsp;wheels&nbsp;losing contact&nbsp;with&nbsp;the&nbsp;ground. &nbsp;If&nbsp;a&nbsp;wheel&nbsp;loses&nbsp;contact&nbsp;with&nbsp;the&nbsp;ground,&nbsp;your&nbsp;robot&nbsp;shall&nbsp;attempt&nbsp;to&nbsp;recover&nbsp;and&nbsp;move&nbsp;around&nbsp;the&nbsp;incident&nbsp;hazard.
	</p>

<p>
	iii. <b>Object</b><b> </b><b>Avoidance</b>:&nbsp;Your&nbsp;robot&nbsp;shall&nbsp;avoid&nbsp;objects&nbsp;in&nbsp;its&nbsp;path. &nbsp;It&nbsp;is&nbsp;acceptable for&nbsp;your&nbsp;robot&nbsp;to&nbsp;touch&nbsp;objects&nbsp;as&nbsp;long&nbsp;as&nbsp;it&nbsp;immediately&nbsp;changes&nbsp;course&nbsp;in&nbsp;an&nbsp;attempt&nbsp;to&nbsp;avoid.
</p>
<p>
	iv. <b>Avoid</b><b>ance</b><b> </b><b>Robustness</b>:&nbsp;Obstacle&nbsp;avoidance&nbsp;must&nbsp;always&nbsp;be&nbsp;satisfied,&nbsp;even&nbsp;if&nbsp;multiple&nbsp;obstacles&nbsp;are&nbsp;encountered&nbsp;simultaneously&nbsp;or&nbsp;in&nbsp;short&nbsp;succession.
</p>
<p>
	v. <b>Reorientaton</b>:&nbsp;After&nbsp;avoiding&nbsp;an&nbsp;obstacle, your&nbsp;robot&nbsp;shall&nbsp;eventually&nbsp;reorient to&nbsp;ground&nbsp;orientation.
</p>
<p>
	(d) <b>Hill</b><b> </b><b>Climb</b>:&nbsp;Your&nbsp;robot&nbsp;shall&nbsp;have&nbsp;a&nbsp;Hill&nbsp;Climb&nbsp;ability.
</p>
<p>
	i. <b>Hill</b><b> </b><b>Climb</b>: When an&nbsp;incline&nbsp;is&nbsp;encountered, &nbsp;your&nbsp;robot&nbsp;shall&nbsp;drive&nbsp;uphill towards&nbsp;the&nbsp;top&nbsp;of the&nbsp;incline.&nbsp;It&nbsp;must&nbsp;not&nbsp;go&nbsp;over&nbsp;any&nbsp;edge&nbsp;of the&nbsp;incline.
</p>
<p>
	ii. <b>Hill</b><b> </b><b>Plateau</b>: &nbsp;When&nbsp;the&nbsp;top&nbsp;of&nbsp;an&nbsp;incline&nbsp;is&nbsp;reached&nbsp;your&nbsp;robot&nbsp;shall&nbsp;remain&nbsp;driving&nbsp;forwards&nbsp;along&nbsp;the&nbsp;plateau&nbsp;(top&nbsp;flat&nbsp;section)&nbsp;of&nbsp;the&nbsp;hill.
</p>
<p>
	iii. <b>Hill</b><b> </b><b>Descend</b>:&nbsp;When&nbsp;an&nbsp;downward&nbsp;slope&nbsp;is&nbsp;encountered,&nbsp;your&nbsp;robot&nbsp;shall&nbsp;drive downhill&nbsp;towards&nbsp;the&nbsp;bottom&nbsp;of the&nbsp;slope. &nbsp;It&nbsp;must&nbsp;not&nbsp;go&nbsp;over&nbsp;any&nbsp;edge&nbsp;of the&nbsp;slope.
</p>
<p>
	iv. <b>Ground</b><b> </b><b>Stop</b>: &nbsp;After&nbsp;climbing&nbsp;and&nbsp;descending,&nbsp;when&nbsp;the&nbsp;bottom&nbsp;of&nbsp;the&nbsp;slope is&nbsp;reached,&nbsp;your&nbsp;robot&nbsp;shall&nbsp;stop&nbsp;and&nbsp;terminate&nbsp;execution&nbsp;within&nbsp;a&nbsp;set&nbsp;distance&nbsp;of the&nbsp;bottom&nbsp;(40cm)&nbsp;as&nbsp;its&nbsp;final&nbsp;goal&nbsp;has&nbsp;been&nbsp;achieved.
</p>
<p>
	3. <b>Pause</b><b>/</b><b>Resume</b>:&nbsp;The <span>“</span>Play”&nbsp;button&nbsp;on&nbsp;the&nbsp;top&nbsp;of&nbsp;the&nbsp;robot&nbsp;shall&nbsp;start/resume&nbsp;or&nbsp;pause movement&nbsp;of&nbsp;the&nbsp;robot.&nbsp;At&nbsp;any&nbsp;point&nbsp;the&nbsp;robot&nbsp;is&nbsp;moving, the <span>“</span>Play”&nbsp;button&nbsp;shall&nbsp;cause&nbsp;it to immediately and completely stop. &nbsp;Subsequently pressing&nbsp;the “Play”&nbsp;button&nbsp;shall&nbsp;cause&nbsp;the&nbsp;robot&nbsp;to&nbsp;resume&nbsp;operation.
</p>
<p>
	4. <b>Performance</b>: &nbsp;When&nbsp;moving,&nbsp;your&nbsp;robot&nbsp;must&nbsp;satisfy&nbsp;the&nbsp;following&nbsp;performance&nbsp;char- acteristics:
</p>
<p>
	(a) <b>Turnabout</b>:&nbsp;Your&nbsp;robot&nbsp;shall&nbsp;never&nbsp;rotate&nbsp;in&nbsp;place&nbsp;more&nbsp;than 180◦
.
</p>
<p>
	(b) <b>Chattering</b>:&nbsp;Your&nbsp;robot&nbsp;shall&nbsp;not&nbsp;move&nbsp;erratically&nbsp;or&nbsp;exhibit&nbsp;chattering.
</p>
<p>
	(c) <b>Abnormal</b><b> </b><b>Termination</b>: &nbsp;Your&nbsp;robot&nbsp;shall&nbsp;not&nbsp;abnormally&nbsp;terminate&nbsp;execution,&nbsp;with&nbsp;the&nbsp;exception&nbsp;of power&nbsp;or&nbsp;mechanical&nbsp;failure.
</p>
<p>
	(d) <b>Obstacle</b><b> </b><b>Hugging</b>:&nbsp;Your&nbsp;robot&nbsp;shall&nbsp;not&nbsp;repeatedly&nbsp;encounter&nbsp;(“hug”)&nbsp;an&nbsp;obstacle&nbsp;for&nbsp;the&nbsp;purpose&nbsp;of navigation.
</p>
<p>
	(e) <b>Timeliness</b>:&nbsp;Your&nbsp;robot&nbsp;shall&nbsp;achieve&nbsp;its&nbsp;goals&nbsp;in&nbsp;a&nbsp;timely&nbsp;manner.
</p>
<p align="justify">
	<b>Hint</b>:&nbsp;Your&nbsp;robot&nbsp;does&nbsp;not&nbsp;need&nbsp;to&nbsp;follow&nbsp;a&nbsp;specific&nbsp;path&nbsp;or&nbsp;trajectory,&nbsp;or&nbsp;return&nbsp;to&nbsp;a&nbsp;specific&nbsp;path or trajectory following obstacle avoidance — it need only eventually&nbsp;return&nbsp;to&nbsp;and&nbsp;maintain&nbsp;its&nbsp;original&nbsp;ground&nbsp;orientation.
</p>
<p>
	<b>Note</b>:&nbsp;The&nbsp;Hill&nbsp;Climb&nbsp;section&nbsp;of the&nbsp;course&nbsp;will&nbsp;NOT&nbsp;have&nbsp;any&nbsp;obstacles&nbsp;present.
</p>
<p>
	<b>Workshop</b><b> </b><b>10</b><b> </b><b>(Week</b><b> </b><b>12)</b><b> </b><b>-</b><b> </b><b>Robot</b><b> </b><b>Obstacle</b><b> </b><b>Course</b> 
</p>
<p align="justify">
	In&nbsp;your&nbsp;final&nbsp;scheduled&nbsp;workshop&nbsp;for&nbsp;the&nbsp;subject&nbsp;in&nbsp;Week&nbsp;12,&nbsp;your&nbsp;team&nbsp;will&nbsp;be&nbsp;running&nbsp;the&nbsp;Kobuki&nbsp;robot&nbsp;on&nbsp;an&nbsp;obstacle&nbsp;course&nbsp;in&nbsp;order&nbsp;to&nbsp;determine&nbsp;if your&nbsp;navigation&nbsp;and&nbsp;hill&nbsp;climbing&nbsp;algorithm&nbsp;is&nbsp;successful.&nbsp;&nbsp;The&nbsp;following&nbsp;subsections&nbsp;will&nbsp;provide&nbsp;details&nbsp;on&nbsp;the&nbsp;course&nbsp;set&nbsp;up,&nbsp;workshop&nbsp;schedule&nbsp;and&nbsp;logistics&nbsp;for&nbsp;the&nbsp;final&nbsp;workshop.
</p>
<p align="justify">
	 
</p>
<p align="justify">
	Figure&nbsp;1: &nbsp;&nbsp;Obstacle&nbsp;course&nbsp;layout. &nbsp;Note&nbsp;that&nbsp;items&nbsp;are&nbsp;not&nbsp;to&nbsp;scale.
</p>

	<p>
		<b>The</b><b> </b><b>course</b> 
	</p>
	<p>
		The&nbsp;course&nbsp;will&nbsp;consist&nbsp;of an&nbsp;area&nbsp;approximately&nbsp;5m <span>×3m</span> that&nbsp;will&nbsp;contain&nbsp;the&nbsp;following:
	</p>
	<p>
		• &nbsp;Barriers&nbsp;(walls)&nbsp;that&nbsp;mark&nbsp;the&nbsp;edges&nbsp;of&nbsp;the&nbsp;course. &nbsp;These&nbsp;may&nbsp;be&nbsp;bumped&nbsp;into&nbsp;by&nbsp;the&nbsp;Kobuki&nbsp;but&nbsp;not <span>“</span>hugged”;
	</p>
	<p>
		• &nbsp;Several&nbsp;shaped&nbsp;obstacles&nbsp;(e.g. &nbsp;rectangular,&nbsp;triangular)&nbsp;that&nbsp;will&nbsp;be&nbsp;in&nbsp;random&nbsp;positions&nbsp;on&nbsp;the&nbsp;course;
	</p>
	<p>
		•&nbsp;A&nbsp;hill&nbsp;section&nbsp;that&nbsp;comprises&nbsp;of&nbsp;an&nbsp;upward&nbsp;sloping&nbsp;incline,&nbsp;a&nbsp;flat&nbsp;top,&nbsp;and&nbsp;a&nbsp;downward&nbsp;sloping&nbsp;ramp.&nbsp;The&nbsp;Kobuki&nbsp;is&nbsp;not&nbsp;to&nbsp;drive&nbsp;off&nbsp;the&nbsp;side&nbsp;of&nbsp;the&nbsp;hill.
	</p>
	<p align="justify">
		An&nbsp;example&nbsp;course&nbsp;layout&nbsp;is&nbsp;shown&nbsp;in&nbsp;Figure 1. &nbsp;Note&nbsp;that&nbsp;this&nbsp;course&nbsp;does&nbsp;NOT&nbsp;correspond&nbsp;to the&nbsp;precise&nbsp;layout that your&nbsp;robot&nbsp;will&nbsp;be&nbsp;tested&nbsp;on —&nbsp;you&nbsp;will&nbsp;not&nbsp;know&nbsp;the&nbsp;locations&nbsp;of&nbsp;the&nbsp;objects&nbsp;on&nbsp;the&nbsp;course&nbsp;before&nbsp;you&nbsp;run&nbsp;your&nbsp;robot&nbsp;on&nbsp;it.&nbsp;The&nbsp;only&nbsp;information&nbsp;known&nbsp;about&nbsp;the&nbsp;course is that it will&nbsp;narrow towards&nbsp;the&nbsp;hill,&nbsp;which&nbsp;will&nbsp;be&nbsp;at&nbsp;the&nbsp;end&nbsp;of the&nbsp;course&nbsp;as&nbsp;shown&nbsp;in&nbsp;Figure 1.&nbsp;Your&nbsp;robot&nbsp;MUST&nbsp;stop <b>within</b><b> </b><b>40</b><b>cm</b><b> </b>of&nbsp;reaching&nbsp;the&nbsp;bottom&nbsp;of&nbsp;the&nbsp;far&nbsp;side&nbsp;of&nbsp;the hill.
	</p>
	<p>
		<b>Course</b><b> </b><b>location</b> 
	</p>
	<p align="justify">
		The obstacle course will be either located in the Telstra Creator Space Test Bed or the workshop&nbsp;locations&nbsp;PAR-173-L1-124-EDS&nbsp;1.&nbsp;You&nbsp;will&nbsp;NOT&nbsp;be&nbsp;able&nbsp;to&nbsp;access&nbsp;the&nbsp;course&nbsp;until&nbsp;your&nbsp;final&nbsp;workshop.&nbsp;&nbsp;NO&nbsp;testing&nbsp;may&nbsp;be&nbsp;done&nbsp;on&nbsp;the&nbsp;actual&nbsp;course&nbsp;before&nbsp;the&nbsp;trial,&nbsp;even&nbsp;during&nbsp;class&nbsp;time.&nbsp;You team must make sure that&nbsp;you&nbsp;have&nbsp;simulated&nbsp;and&nbsp;tested&nbsp;the&nbsp;robot&nbsp;enough&nbsp;that&nbsp;you&nbsp;are&nbsp;confident&nbsp;it&nbsp;can&nbsp;handle&nbsp;any&nbsp;configuration&nbsp;of&nbsp;the&nbsp;course.
	</p>

<p>
	<b>Week</b><b> </b><b>12</b><b> </b><b>Workshop</b><b> </b><b>Logistics</b> 
</p>
<p>
	The&nbsp;class&nbsp;schedule&nbsp;for&nbsp;the&nbsp;final&nbsp;workshop&nbsp;will&nbsp;be&nbsp;as&nbsp;follows:
</p>
<p>
	<span>• &nbsp;0:00</span> -&nbsp;arrive&nbsp;at&nbsp;normal&nbsp;workshop&nbsp;room;
</p>
<p>
	<span>• &nbsp;0:05</span> -&nbsp;robots&nbsp;handed&nbsp;out&nbsp;to&nbsp;teams;
</p>
<p>
	• &nbsp;0:10 - demonstrators will check the&nbsp;myRIO&nbsp;file&nbsp;systems to&nbsp;ensure&nbsp;all&nbsp;prior&nbsp;code&nbsp;is&nbsp;deleted;
</p>
<p>
	• &nbsp;0:15&nbsp;-&nbsp;myRIOs&nbsp;are&nbsp;to&nbsp;be&nbsp;programmed&nbsp;by&nbsp;teams.&nbsp;&nbsp;Once&nbsp;programmed,&nbsp;robots&nbsp;are&nbsp;to&nbsp;left&nbsp;ON&nbsp;and&nbsp;in&nbsp;the&nbsp;PAUSED&nbsp;state;
</p>
<p>
	• &nbsp;0:30&nbsp;-&nbsp;class&nbsp;heads&nbsp;to&nbsp;arena&nbsp;to&nbsp;run&nbsp;the&nbsp;robots&nbsp;on&nbsp;the&nbsp;course. &nbsp;NO&nbsp;alterations&nbsp;to&nbsp;the&nbsp;code&nbsp;are&nbsp;allowed&nbsp;from&nbsp;the&nbsp;moment&nbsp;the&nbsp;class&nbsp;leaves&nbsp;the&nbsp;workshop&nbsp;room;
</p>
<p>
	<span>• &nbsp;1:30</span> -&nbsp;class&nbsp;returns&nbsp;robots&nbsp;and&nbsp;all&nbsp;equipment.
</p>
<p>
	At&nbsp;the&nbsp;obstacle&nbsp;course,&nbsp;the&nbsp;robots&nbsp;will&nbsp;be&nbsp;tested&nbsp;with&nbsp;the&nbsp;following&nbsp;procedure:
</p>
<p>
	<span>•</span> A&nbsp;team&nbsp;will&nbsp;be&nbsp;selected&nbsp;at&nbsp;random;
</p>
<p>
	•&nbsp;The&nbsp;team&nbsp;will&nbsp;place&nbsp;their&nbsp;robot&nbsp;in&nbsp;the&nbsp;marked&nbsp;starting&nbsp;position,&nbsp;which&nbsp;is&nbsp;referred&nbsp;to&nbsp;as the <b>ground</b><b> </b><b>orientation</b>;
</p>
<p>
	•&nbsp;The&nbsp;demonstrator&nbsp;will&nbsp;signal&nbsp;when&nbsp;to&nbsp;press&nbsp;the&nbsp;“Play”&nbsp;button&nbsp;on&nbsp;the&nbsp;Kobuki&nbsp;and&nbsp;will start&nbsp;a&nbsp;timer&nbsp;once&nbsp;the&nbsp;button&nbsp;has&nbsp;been&nbsp;pressed;
</p>
<p>
	<span>•</span> The&nbsp;attempt&nbsp;is&nbsp;considered&nbsp;complete&nbsp;if any&nbsp;of the&nbsp;following&nbsp;occur:
</p>
<p>
	1.&nbsp;the&nbsp;robot&nbsp;completes&nbsp;the&nbsp;course&nbsp;by&nbsp;successfully&nbsp;avoiding&nbsp;all&nbsp;obstacles,&nbsp;ascending&nbsp;and&nbsp;descending&nbsp;the&nbsp;hill&nbsp;and&nbsp;then&nbsp;stopping&nbsp;within&nbsp;40cm&nbsp;of the&nbsp;bottom&nbsp;of the&nbsp;downwards&nbsp;sloping&nbsp;section;
</p>
<p>
	2.&nbsp;the&nbsp;robot&nbsp;breaks&nbsp;any&nbsp;of&nbsp;the&nbsp;rules&nbsp;in&nbsp;the&nbsp;‘Obstacle&nbsp;Course&nbsp;Design&nbsp;Requirements’&nbsp;section;
</p>
<p>
	3. &nbsp;the&nbsp;elapsed&nbsp;time&nbsp;is&nbsp;greater&nbsp;than&nbsp;120&nbsp;seconds;
</p>
<p>
	4.&nbsp;the&nbsp;robot&nbsp;is&nbsp;interfered&nbsp;with&nbsp;in&nbsp;any&nbsp;way.
</p>
<p>
	<b>Assessment</b><b> </b><b>(20%)</b> 
</p>
<p>
	The&nbsp;assessment&nbsp;for the&nbsp;Kobuki&nbsp;Project&nbsp;is worth&nbsp;20%&nbsp;of the final&nbsp;mark&nbsp;for the&nbsp;subject. &nbsp;Of this,&nbsp;the&nbsp;report&nbsp;itself is&nbsp;worth&nbsp;18%&nbsp;and&nbsp;the&nbsp;project&nbsp;outcome&nbsp;worth&nbsp;2%.
</p>
<p>
	<b>Project</b><b> </b><b>Outcome</b><b> </b><b>(2%)</b> 
</p>
<p align="justify">
	Your team will be graded on how&nbsp;successful the&nbsp;robot&nbsp;was&nbsp;in&nbsp;achieving&nbsp;the&nbsp;objective&nbsp;of navigat-&nbsp;ing&nbsp;the&nbsp;obstacle&nbsp;course.&nbsp;The&nbsp;marking&nbsp;rubric&nbsp;for&nbsp;this&nbsp;component&nbsp;is&nbsp;integrated&nbsp;into&nbsp;the&nbsp;marking&nbsp;rubric&nbsp;for&nbsp;the&nbsp;report&nbsp;on&nbsp;LMS.
</p>
<p>
	<b>Project</b><b> </b><b>Final</b><b> </b><b>Report</b><b> </b><b>(18%)</b> 
</p>
<p>
	The&nbsp;report&nbsp;must&nbsp;contain&nbsp;(but&nbsp;is&nbsp;not&nbsp;limited&nbsp;to):
</p>
<p>
	• &nbsp;a&nbsp;complete&nbsp;FSM&nbsp;diagram&nbsp;(including&nbsp;pause&nbsp;states)&nbsp;of the&nbsp;robot&nbsp;algorithm&nbsp;using the&nbsp;nota-&nbsp;tion&nbsp;covered&nbsp;in&nbsp;the&nbsp;lectures.&nbsp;If you&nbsp;use&nbsp;an&nbsp;Extended&nbsp;state&nbsp;machine,&nbsp;or&nbsp;state&nbsp;refinements,&nbsp;you&nbsp;must&nbsp;show&nbsp;all&nbsp;states,&nbsp;variables&nbsp;and&nbsp;transitions.
</p>
<p>
	• &nbsp;a basic description of the sensor data&nbsp;available&nbsp;to&nbsp;the&nbsp;myRIO&nbsp;and&nbsp;how&nbsp;it&nbsp;was&nbsp;used&nbsp;in&nbsp;your&nbsp;algorithm.
</p>
<p>
	<span>•</span> your&nbsp;design&nbsp;procedure&nbsp;(this&nbsp;could&nbsp;include&nbsp;work&nbsp;from&nbsp;earlier&nbsp;workshops).
</p>
<p>
	<span>•</span> your&nbsp;testing&nbsp;procedure&nbsp;(this&nbsp;could&nbsp;include&nbsp;simulation&nbsp;data&nbsp;or&nbsp;screenshots).
</p>
<p>
	<span>•</span> your&nbsp;validation&nbsp;procedure&nbsp;(this&nbsp;could&nbsp;include&nbsp;reliability&nbsp;or&nbsp;reachability&nbsp;analyses).
</p>
<p>
	•&nbsp;the&nbsp;outcome&nbsp;of&nbsp;the&nbsp;run&nbsp;in&nbsp;the&nbsp;final&nbsp;workshop. &nbsp;&nbsp;Make sure&nbsp;to &nbsp;record&nbsp;this&nbsp;in&nbsp;the&nbsp;final&nbsp;workshop.&nbsp;You&nbsp;do&nbsp;not&nbsp;get&nbsp;a&nbsp;second&nbsp;chance&nbsp;at&nbsp;this.
</p>
<p>
	• &nbsp;a&nbsp;discussion&nbsp;section&nbsp;(how&nbsp;you&nbsp;applied&nbsp;knowledge&nbsp;from&nbsp;the&nbsp;lectures,&nbsp;what&nbsp;you&nbsp;would&nbsp;im-&nbsp;prove&nbsp;in&nbsp;the&nbsp;future).
</p>
<p>
	The&nbsp;report&nbsp;is&nbsp;to&nbsp;be&nbsp;no&nbsp;more&nbsp;than <b>20</b><b> </b><b>pages</b><b> </b><b>in</b><b> </b><b>length</b>.&nbsp;&nbsp;A&nbsp;marking&nbsp;rubric&nbsp;for&nbsp;the&nbsp;report&nbsp;is available&nbsp;on&nbsp;LMS.
</p>
<p>
	<b>Submission</b><b> </b><b>Details</b> 
</p>
<p>
	Requirements&nbsp;for&nbsp;submitting&nbsp;the&nbsp;report:
</p>
<p>
	<span>• &nbsp;Submission</span> is&nbsp;via&nbsp;the&nbsp;LMS.
</p>
<p>
	<span>• &nbsp;Submissions</span> must&nbsp;be&nbsp;in&nbsp;PDF&nbsp;format.
</p>
<p>
	<span>• &nbsp;ONE</span> submission&nbsp;per&nbsp;team.
</p>
<p>
	<span>•</span> The&nbsp;report&nbsp;is&nbsp;to&nbsp;be&nbsp;no&nbsp;more&nbsp;than <b>20</b><b> </b><b>pages</b><b> </b><b>in</b><b> </b><b>length</b>,&nbsp;not&nbsp;including&nbsp;any&nbsp;appendices.
</p>
<p>
	<span>• &nbsp;Late</span> submissions&nbsp;will&nbsp;be&nbsp;penalised&nbsp;at&nbsp;the&nbsp;rate&nbsp;of&nbsp;10%&nbsp;per&nbsp;day.
</p>
<p>
	• <b>Submission</b><b> </b><b>date</b>: <u>Monday</u><u> </u><u>Nov</u><u> </u><u>3</u><u> </u><u>at</u><u> </u><u>23:59</u>.
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com
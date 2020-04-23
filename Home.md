<h1>Remote Robot</h1>

<p>This is simple library consists of Java Robot functionalities through handling the remote machine and consists of running external programs by invoking the Runtime class's exec() method.</p>

<h3>Using RemoteRobot</h3>
* Export poroject as JAR<br>
* Start RemoteRobot server on a remote machine<br><br>
<code><strong>java -jar RemoteRobot.jar (Default port 4445) OR java -jar RemoteRobot.jar 8888</strong></code>
<h3>Configure RemoteRobot in project</h3>
* Add RemoteRobot jar in the project<br>
* Create RemoteRobot object<br>

<code> RemoteRobot robot = new RemoteRobot("localhost",4445);</code><br>
<h3>Screenshot Capturing</h3>
<code>Rectangle capture = new Rectangle(Toolkit.getDefaultToolkit().getScreenSize());</code>
<code>robot.getRobotImpl().createScreenCapture(capture,"D://My Projects");</code>
<h3>Invoking external events</h3>
<code>robot.getRobotImpl().exec("notepad");</code>
<h3>Robot functionalities can be handled in selenium project for remote machines.</h3>


Analyzing Hi-C Experiments with Amazon Web Services
#Launching an Instance#

You'll first need to create an account with <a href="https://aws.amazon.com/">Amazon Web Services</a>.<br><br>

					Log in to your acount by clicking on the <strong>Sign in to the AWS Console</strong> button.<br>
					Click on <strong>EC2 - Virtual Servers in the Cloud</strong>.<br><br>
					<center><img width="70%" src="aws_jpegs/ec2.jpeg"/></center><br><br>
					Click the <strong>Launch Instance</strong> button.
					<center><img width="70%" src="aws_jpegs/instance.jpeg"/></center><br><br>
					Click the <strong>Community AMIs</strong> link and search for <strong>ami-458fc22f</strong>. Then press the <strong>Select</strong> button.<br><br>
					<center><img width="70%" src="aws_jpegs/comm_ami.jpeg"/></center><br><br>
					You'll now need to choose an instance type. We recommend an instance with at least 8 vCPUs. Processing times will depend on the number of vCPUs and amount of memory. At minimum, we suggest the <strong>m3.2xlarge</strong>, though any instance with 8+ vCPUs will be fine. To fully utilize Juicer, including post-processed loop calling (HiCCUPS), a GPU node is required. As such, we recommend the <strong>g2.8xlarge</strong>.<br><br>
					<code>Disclaimer: Running EC2 has a cost by the hour - as long as the instance is running, you will be charged. Please make sure you understand <a href="http://aws.amazon.com/ec2/pricing/">Amazon's pricing policies</a> before you start working with AWS.</code><br><br>
					Click <strong>Next: Configure Instance Details</strong> to continue.<br><br>
					<center><img width="70%" src="aws_jpegs/instance_type.jpeg"/></center><br><br>
					You now have the option to configure the instance. The defaults here are fine. Continue by clicking <strong>Next: Add Storage</strong>.<br><br>
					<center><img width="70%" src="aws_jpegs/config_instance.jpeg"/></center><br><br>
					Unless you have a specific library size in mind, you should keep defaults for storage options. As a general guide, 1B PE reads will require about 5TB of storage.  Continue by clicking <strong>Next: Tag Instance</strong>.<br><br>
					<center><img width="70%" src="aws_jpegs/storage.jpeg"/></center><br><br>
					Name your instance (e.g. "Juicer_AWS").  Continue by clicking <strong>Next: Configure Security Group</strong>.<br><br>
					<center><img width="70%" src="aws_jpegs/tag.jpeg"/></center><br><br>
					The default security rules are fine for now (although you can/should edit them later).  Continue by clicking <strong>Review and Launch</strong>.<br><br>
					<center><img width="70%" src="aws_jpegs/security.jpeg"/></center><br><br>
					Review the settings, then click <strong>Launch</strong>.<br><br>
					<center><img width="70%" src="aws_jpegs/launch.jpeg"/></center><br><br>
					Now you'll need to create a new key (e.g. "juicer_aws"). Download the key pair, and it should save the file to your <strong>Downloads</strong> folder. If the file is saved as a <em>.pem.txt</em> file, you can remove the <em>.txt</em> extension to make it a <em>.pem</em> file.<br><br>
					<code>This file will act as a password of sorts, and should be saved in a secure location on your computer.</code><br><br>
					<center><img width="70%" src="aws_jpegs/key.jpeg"/></center><br><br>
					You should now click <strong>Launch Instances</strong> and see something like this:<br><br>
					<center><img width="70%" src="aws_jpegs/launched.jpeg"/></center><br><br>
					Click <strong>View Instances</strong> to see details regarding your new instance.<br><br>
					<center><img width="70%" src="aws_jpegs/new_instance.jpeg"/></center>
					
#Connecting to the Instance#
					<code>Note: get the public IP address from the <strong>View Instances</strong> page (50.16.4.165 in the example here).</code><br>
					AWS has <a href="http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstances.html">detailed instructions</a> for how to connect to your instance. We will briefly summarize them below.<br><br>
##UNIX (OS X/Linux)##
					Open Terminal and go to the folder containing the private key (.pem file).
					<pre align="left">cd /path/to/folder</pre>
					Update the permissions for the private key.
					<pre align="left">chmod 600 juicer_aws.pem</pre>
					Connect with the AWS instance (ssh via public IP).
					<pre align="left">ssh -i juicer_aws.pem ubuntu@50.16.4.165</pre>
					
##Windows##
					Source: <a href="http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html">AWS Instructions</a><br><br>
					Download <a href="http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html">PuTTY and PuTTYgen</a>. Run PuTTYgen. Under <strong>Load an existing private key file</strong>, select the existing .pem file that was created above (e.g. <strong>juicer_aws.pem</strong>). <code>Do not select "Generate a public/private key pair".</code> A pop-up will appear saying you have imported a key. You'll then have the option to <strong>Save private key</strong>. Save it without a passphrase as <strong>juicer_aws.ppk</strong>.<br>
					Launch PuTTY. Expand the tabs under <strong>Connection>SSH>Auth</strong>. On the <strong>Auth</strong> page, there's an option to browse/load a private key file for authentication. Load the <strong>juicer_aws.ppk</strong> file here. Then go to the main session page. Use <strong>ubuntu@&lt;public_ip></strong> as the host name. Select <strong>Open</strong>.
		
# First-time Tweaks #

					The very first time that you log into the instance (or if you ever stop and restart an instance), you'll need to configure LSF. First, find your <strong><strong>internal</strong> IP address</strong>. <code>This is different from your public IP address</code>.
					<pre align="left">/sbin/ifconfig | grep "inet addr" | awk -F: '{print $2}' | awk '{print $1}' |head -1</pre>
					Now change the last line in the hosts file to list the internal IP address
					<pre align="left">sudo vim /etc/hosts</pre>
					Then set the hostname and restart the services
					<pre align="left">sudo hostname HEADNODE
sudo service openlava restart
sudo /etc/init.d/networking restart</pre>
						You should also update your password (default is <strong>aidenlab2015</strong>)
						<pre align="left">sudo passwd ubuntu</pre>
						Before running Juicer for the first time, you should also update to the lastest scripts from Github by running the following
						<pre align="left">cd ~
wget https://github.com/theaidenlab/juicer/archive/master.zip
unzip master.zip
sudo cp -TR juicer-master/AWS/scripts /opt/juicer/scripts</pre><br><br>

# Running the Juicer Pipeline #
							Switch to the working directory
							<pre align="left">cd /opt/juicer/work</pre>
							Create a new directory for each experiment. Also create a fastq folder in each experiment's directory.
							<pre align="left">mkdir -p EXP1/fastq</pre>
							Copy all your fastq files into the appropriate fastq folder (e.g. <code>/opt/juicer/work/EXP1/fastq</code>).<br>
							Switch to the experiment's directory (outside of the fastq folder)
							<pre align="left">cd /opt/juicer/work/EXP1/</pre>
							And issue the juicer command (default assumes <em>-g hg19 -s MboI</em>)
							<pre align="left">/opt/juicer/scripts/juicer.sh</pre>
							Wait for script to finish. Once all jobs have been submitted, you can check on their status
							<pre align="left">bjobs</pre>
							LSF will eventually report 
							<pre align="left">No unfinished job found</pre>
							The output file (e.g. <code>/opt/juicer/work/EXP1/lsf.out</code>) should end with the line
							<pre align="left">Pipeline successfully completed</pre>
							Results will be available in the <strong>aligned</strong> folder under your work directory (e.g. <code>/opt/juicer/work/EXP1/aligned</code>).<br>
							Download the <em>.hic</em>, loop, and contact domain files from the <strong>aligned</strong> directory and view them with Juicebox!<br><br>
							<code>Juicer is currently in its alpha release. For general questions, please use the <a href="https://groups.google.com/forum/#!forum/3d-genomics">forum</a>. If you have further difficulties using Juicer, please do not hesitate to <a href="mailto:theaidenlab@gmail.com">contact us</a>.</code>

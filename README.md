# Linux_Fundamentals
Darey.io project tests

## INTRODUCTION TO LINUX ##

In the dynamic landscape of technology, mastering the fundamentals is essential for anyone aspiring to excel in fields such as DevOps, Cloud Computing, Software Development, Cybersecurity. Data Analysis/Science, AI ans QA Testing. This project is designed to equip you with a solid foundation in Linux. Understanding the tech from the basics lays the groundwork for success in various tech-centric careers.

### What is Linux? ###
Linux is a free, open-source operating system similar to Windows or macOS, but it's more widely used for servers and supercomputers. It's known for its stability, security, and flexibility, allowing users to modify and distribute their versions. Linux runs on a wide range of devices, from desktops to smartphones, and powers much of the internet's infrastructure. It's supported by a global community of developers who contribute to its many distributions, each tailored for specific needs or preferences.

### Linux Distributions ###

Linux distributions, often referred to as '_distros_', are different flavours of the Linux operating systems built using the Linux kernel. These distros package the Linux kernel with a range of software, libraries, and tools to provide a functional computing environment. They offer different configurations, desktop environments, package managers, and software repositories, and then they are branded. Some of the Linux distributions are;

<strong>Ubuntu</strong>: Ubuntu is one of the most widely recognized Linux distributions, known for its user-friendliness and ease of installation. It's an excellent choice for those new to Linux, as well as for everyday desktop computing. Ubuntu has server editions for web hosting and cloud deployments

</p>
<p><img src="https://darey-io-pbl-projects-images-latest.s3.eu-west-2.amazonaws.com/linux-foundations-with-shell-scripting/distro-ubuntu.png" alt="Alt text"></p>

<strong>CentOS</strong>: CentOS is favored in enterprise and server environments due to its stability and long-term support. It is essentially a free and open-source version of Red Hat Enterprise Linux (RHEL) which is another distro itself, but requires paid license. System administrators often choose CentOS because its free, reliability and robust.</p>
<p><img src="https://darey-io-pbl-projects-images-latest.s3.eu-west-2.amazonaws.com/linux-foundations-with-shell-scripting/distro-centos.png" alt="Alt text">

<strong>Debian</strong>: Debian is also known for its commitment to free and open-source software principles. Makes Linux available for free, provides a wide range of software packages and supports multiple hardware architectures.</p>
<p><img src="https://darey-io-pbl-projects-images-latest.s3.eu-west-2.amazonaws.com/linux-foundations-with-shell-scripting/distro-debian.png" alt="Alt text">

<strong>Fedora</strong>: Fedora is a cutting-edge distribution that focuses on integrating the latest software and technologies. It's a great choice for those who want to experiment with new features and applications. Fedora also serves as a testing ground for Red Hat's Enterprise Linux products.
<img src="https://darey-io-pbl-projects-images-latest.s3.eu-west-2.amazonaws.com/linux-foundations-with-shell-scripting/distro-fedora.png" alt="Alt text">

### Installation and Initial Setup ###
In this section, we will create a server in the cloud, and gain access to it from our local environment. When we say "Local environment" we are referring to your laptop, or the desktop PC you are using to work or learn. Which would have either Windows, or Mac operating system in most cases. Then you will connect to that server in the cloud, remotely straight from your laptop.
The setup will look like this:
<img src="https://darey-io-pbl-projects-images-latest.s3.eu-west-2.amazonaws.com/linux-foundations-with-shell-scripting/laptop-to-server.png" alt="Alt text">

We will use AWS, a public cloud provider to create the server in the cloud. For now, do not worry about trying to learn AWS because there is a complete course on that, and plenty of projects ahead that focuses on that.</p>
<p>Right now, all you need to know is that AWS can provide us with a free virtual server called EC2 <a href="https://aws.amazon.com/ec2/features/">Elastic Compute Cloud</a>.</p>

### Let us create an EC2 instance, i.e a Linux Server ###

<p>You can either Watch the videos below to get yourself set up.</p>
<ul>
<li>
<p><a href="https://youtu.be/xxKuB9kJoYM?si=eo8ySDNmoi3_9JZu">AWS account setup and Provisioning an Ubuntu Server</a></p>
</li>
<li>
<p><a href="https://youtu.be/TxT6PNJts-s?si=OWV8I_y3IV2R-EMe">Connecting to your EC2 Instance</a></p>
</li>
</ul>
<p>Or follow the guideline below.</p>
<p>You can either Watch the videos below to get yourself set up.</p>
<ul>
<li>
<p><a href="https://youtu.be/xxKuB9kJoYM?si=eo8ySDNmoi3_9JZu">AWS account setup and Provisioning an Ubuntu Server</a></p>
</li>
<li>
<p><a href="https://youtu.be/TxT6PNJts-s?si=OWV8I_y3IV2R-EMe">Connecting to your EC2 Instance</a></p>
</li>
</ul>
<p>Or follow the guideline below.</p>
<p><strong>i. Register a new AWS account following <a href="https://repost.aws/knowledge-center/create-and-activate-aws-account">this instruction</a></strong>.</p>
<ul>
<li><strong>ii. Sign in to your AWS account</strong></li>
<li><strong>iii. On the top left select services and search for Elastic Cloud Compute (EC2).</strong></li>
<li><strong>iV. From the menu on the left side, select instances</strong>.</li>
<li><strong>v. Select launch instance on the top right side</strong>.</li>
<li><strong>vi. Follow the image below to finish lauching an instance</strong>.</li>
</ul>
<p><img src="https://darey-io-pbl-projects-images-latest.s3.eu-west-2.amazonaws.com/linux-foundations-with-shell-scripting/ec2-gif.gif" alt="AWS EC2"></p>

### Connecting to the Server ###

<p>Now it's time to get onto the server you have just created in the cloud. You will need a number of things setup depending on your operating system.</p>
<ol>
<li>
<p><strong>A client tool</strong>: A client tool, is a program on your computer that lets you communicate and give commands to a remote server. Imagine it as a doorway on your laptop that allows you to speak to a far-off computer as if it were right in front of you. By typing commands into a terminal, you can ask the remote server to perform tasks, retrieve data, or even run programs, all without being physically present near the server. This is especially useful for managing websites, running software, or accessing files from anywhere in the world, just by using simple text commands</p>
</li>
<li>
<p><strong>A secure protocol</strong>: A secure protocol is like a protected path over the internet that ensures the information you send from your computer to a remote server is safe from prying eyes. Imagine sending a secret letter through a series of locked, armored vehicles instead of a regular open road; that's what a secure protocol does for your data. It encrypts, or scrambles, your information so that only the intended recipient, the remote server, can understand it. The popular protocol for this purpose is called <strong>SSH (Secure Shell)</strong></p>
</li>
</ol>

### Client tools to install ###

<p>If you are on windows, you will need to have tools such as <a href="https://mobaxterm.mobatek.net/">MobaXterm</a>
installed. There are many other options such as:</p>
<ul>
<li><a href="https://www.ssh.com/academy/ssh/putty/download">PuTTY</a></li>
<li><a href="https://git-scm.com/">GitBash</a> which is available by default when you install Git on Windows.</li>
<li>Powershell - This is available by default on every Windows computer. Even though you can use it to access Linux computers remotely, it is more optimised for Microsoft Windows.</li>
</ul>
<p>for simplicity, you should focus only on <strong>MobaXterm</strong> which is perfect for all you need throughout this program.</p>
<p>For MacOs users, client terminal is already available so you don't have to do anything. Simply open up the terminal by navigating to the Applications folder --&gt; Open up the Utilities folder --&gt; And locate "Terminal"</p>
<p><img src="https://darey-io-pbl-projects-images-latest.s3.eu-west-2.amazonaws.com/linux-foundations-with-shell-scripting/Mac-Terminal.png" alt="Alt text"></p>

### Connecting using SSH ###

<p>Now that you have the terminal open, it is time to connect to the remote server you created earlier.</p>
<p>Most client tools already have SSH installed, so you literally don't have to do anything other than simply typing the command "ssh" on the terminal.</p>
<ol>
<li>
<p>Open up the terminal</p>
</li>
<li>
<p>Locate the "<strong>pem key</strong>" you downloaded when you provisioned the cloud server.</p>
<ol>
<li>Assuming it got downloaded in the "Downloads" folder</li>
<li>Use Linux command to navigate into that folder

![downloads](./img/cd%20downloads.png)

Lets quickly break down this command:

cd: Stands for "change directory," which is a command used to navigate between folders in the terminal.</li>
~: Represents the home directory of the current user. It's a shortcut to refer to the user's primary directory without having to type out the full path.</li>
Downloads: Specifies the Downloads folder, which is a common directory where files are saved when downloaded from the internet.</li>
</ul>
</li>
<li>
<p>Assuming that the name of the pem key is <code>ubuntu.pem</code>. You can run 'ls -l' command and it will show you the list of files in the "Downloads" folder, and you should be able to see your "ubuntu.pem" file listed in there.</p>
</li>
<li>
<p>Extract the public IP address of the server you created from AWS</p>
<p><img src="https://darey-io-pbl-projects-images-latest.s3.eu-west-2.amazonaws.com/linux-foundations-with-shell-scripting/public-ip.png" alt="Alt text"></p>
</li>
<li>
<p>Connecting to the server using <strong>SSH</strong>. Simply run the command below.</p>

![pem](./img/pem.png)

<p>Lets break down the command:</p>
<p><code>ssh</code>: This is the command to initiate an SSH connection. SSH is a protocol used to securely access and manage a remote system over an unsecured network (The Internet is an unsecured network).</p>
<p><code>-i "ubuntu.pem"</code>: The -i option specifies the path to a private key file used for authentication. In this case, "ubuntu.pem" is the private key file. This file is essential for proving your identity to the server without needing a password. The .pem file is often used when connecting to servers, for example, those hosted on AWS (Amazon Web Services).</p>
<p><code>ubuntu@public_ip_address</code>: This part specifies the user and the server you're trying to connect to. <code>ubuntu</code> is the username on the remote server that you're logging in as, and <code>public_ip_address</code> should be replaced with the actual public IP address (or hostname) of the server you're trying to access. The <code>@</code> symbol separates the username from the server's address.</p>
</li>
</ol>
<p>Once you establish a successful connection, you should see an output like the below which proves that you have successfully connected to your remote server.</p>
<p><img src="https://darey-io-pbl-projects-images-latest.s3.eu-west-2.amazonaws.com/linux-foundations-with-shell-scripting/connect-instance.PNG" alt="SSH"></p>
<h3>Package Managers</h3>
<p>Most of the time, when working on linux, there will be the need to install tools. Think about it, the servers are used to host websites, and there has to be a tool that will help in the rendering of the web ages. A commonly used tool is called "<a href="https://www.nginx.com/">Nginx</a>".</p>
<p>Since the servers are not your regular computers where you can go to a browser to click and download, there is the need to have package managers that can help achieve this.</p>
<p>Package managers in Linux are tools that automate the process of installing, updating, configuring, and removing software packages on a Linux server. They simplify the management of software by handling dependencies, versioning, and installation procedures. There are several package managers used in various Linux distributions.</p>
<p><strong>Commonly Used Package Managers</strong>
<strong>APT (Advanced Package Tool)</strong>: Used by Debian-based distributions such as Debian, Ubuntu, and derivatives. Commands include <code>apt-get</code> and <code>apt</code>. You will get to use this a lot very soon.</p>
<p><strong>YUM (Yellowdog Updater Modified)</strong>: Originally used by Red Hat and CentOS, <code>YUM</code> is now largely replaced by <code>dnf</code> in modern Red Hat-based distributions. It simplifies package management by resolving dependencies just like <code>apt</code>.</p>
<p><strong>DNF (Dandified YUM)</strong>: Used in modern versions of Red Hat-based distributions as a replacement for YUM. It provides improved performance and resolves some of the limitations of the older YUM tool.</p>

<h2> Installing, Updating and Removing Software</h2>
<p>Since we are already on an Ubuntu based server, lets explore how to install tools on a linux server.</p>
<ol>
<li>
<p><strong>Updating Package Lists</strong>
Before installing new software or updating existing packages, it's important to refresh the package lists.</p>
<pre class="relative"><button type="button" class="absolute right-2 top-1.5 flex items-center gap-1 rounded-md border border-blue-300 bg-inherit px-2 py-1.5 text-sm font-medium text-blue-300"><svg width="21" height="21" viewBox="0 0 21 21" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M15.3677 8.03125L17.3677 8.03125C17.92 8.03125 18.3677 8.47896 18.3677 9.03125L18.3677 16.0312C18.3677 17.1358 17.4722 18.0312 16.3677 18.0312L9.36768 18.0312C8.81539 18.0312 8.36768 17.5835 8.36768 17.0312L8.36768 15.0312M10.3677 2.03125L4.36768 2.03125C3.26311 2.03125 2.36768 2.92668 2.36768 4.03125L2.36768 10.0312C2.36768 11.1358 3.26311 12.0312 4.36768 12.0312L10.3677 12.0312C11.4722 12.0312 12.3677 11.1358 12.3677 10.0312L12.3677 4.03125C12.3677 2.92668 11.4722 2.03125 10.3677 2.03125Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"></path></svg><span>Copy</span></button><code>sudo apt update      # For Debian/Ubuntu-based systems
</code></pre>
<pre class="relative"><button type="button" class="absolute right-2 top-1.5 flex items-center gap-1 rounded-md border border-blue-300 bg-inherit px-2 py-1.5 text-sm font-medium text-blue-300"><svg width="21" height="21" viewBox="0 0 21 21" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M15.3677 8.03125L17.3677 8.03125C17.92 8.03125 18.3677 8.47896 18.3677 9.03125L18.3677 16.0312C18.3677 17.1358 17.4722 18.0312 16.3677 18.0312L9.36768 18.0312C8.81539 18.0312 8.36768 17.5835 8.36768 17.0312L8.36768 15.0312M10.3677 2.03125L4.36768 2.03125C3.26311 2.03125 2.36768 2.92668 2.36768 4.03125L2.36768 10.0312C2.36768 11.1358 3.26311 12.0312 4.36768 12.0312L10.3677 12.0312C11.4722 12.0312 12.3677 11.1358 12.3677 10.0312L12.3677 4.03125C12.3677 2.92668 11.4722 2.03125 10.3677 2.03125Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"></path></svg><span>Copy</span></button><code>sudo yum update      # For Red Hat/Fedora-based systems
</code></pre>
</li>
</ol>
<p>Note: Ignore <code>sudo</code> for now. We will explain that soon.</p>
<p><img src="https://darey-io-pbl-projects-images-latest.s3.eu-west-2.amazonaws.com/linux-foundations-with-shell-scripting/apt-update.PNG" alt="Linux Update"></p>
<ol start="2">
<li><strong>Installing Software Packages</strong></li>
</ol>
<p>Lets try to install a command called <code>tree</code></p>
<p>The <code>tree</code> command is commonly used to visually see the file system structure on a linux server. So let's install it with the command below.</p>
<p>Debian/Ubuntu</p>
<pre class="relative"><button type="button" class="absolute right-2 top-1.5 flex items-center gap-1 rounded-md border border-blue-300 bg-inherit px-2 py-1.5 text-sm font-medium text-blue-300"><svg width="21" height="21" viewBox="0 0 21 21" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M15.3677 8.03125L17.3677 8.03125C17.92 8.03125 18.3677 8.47896 18.3677 9.03125L18.3677 16.0312C18.3677 17.1358 17.4722 18.0312 16.3677 18.0312L9.36768 18.0312C8.81539 18.0312 8.36768 17.5835 8.36768 17.0312L8.36768 15.0312M10.3677 2.03125L4.36768 2.03125C3.26311 2.03125 2.36768 2.92668 2.36768 4.03125L2.36768 10.0312C2.36768 11.1358 3.26311 12.0312 4.36768 12.0312L10.3677 12.0312C11.4722 12.0312 12.3677 11.1358 12.3677 10.0312L12.3677 4.03125C12.3677 2.92668 11.4722 2.03125 10.3677 2.03125Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"></path></svg><span>Copy</span></button><code>sudo apt install tree
</code></pre>
<p>If you were on other other Linux distribution using <code>yum</code>, the command would look like this.</p>
<p>Red Hat/Fedora</p>
<pre class="relative"><button type="button" class="absolute right-2 top-1.5 flex items-center gap-1 rounded-md border border-blue-300 bg-inherit px-2 py-1.5 text-sm font-medium text-blue-300"><svg width="21" height="21" viewBox="0 0 21 21" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M15.3677 8.03125L17.3677 8.03125C17.92 8.03125 18.3677 8.47896 18.3677 9.03125L18.3677 16.0312C18.3677 17.1358 17.4722 18.0312 16.3677 18.0312L9.36768 18.0312C8.81539 18.0312 8.36768 17.5835 8.36768 17.0312L8.36768 15.0312M10.3677 2.03125L4.36768 2.03125C3.26311 2.03125 2.36768 2.92668 2.36768 4.03125L2.36768 10.0312C2.36768 11.1358 3.26311 12.0312 4.36768 12.0312L10.3677 12.0312C11.4722 12.0312 12.3677 11.1358 12.3677 10.0312L12.3677 4.03125C12.3677 2.92668 11.4722 2.03125 10.3677 2.03125Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"></path></svg><span>Copy</span></button><code>sudo yum install tree
</code></pre>
<p><img src="https://darey-io-pbl-projects-images-latest.s3.eu-west-2.amazonaws.com/linux-foundations-with-shell-scripting/apt-install.PNG" alt="Install Package"></p>
<ol start="3">
<li>
<p><strong>Verifying Installed Packages</strong>
To confirm that the desired package or software has been successfully installed, simply run the <code>tree</code> command, and specify the path you want to see the tree structure.</p>
<p>For example;</p>
<pre class="relative"><button type="button" class="absolute right-2 top-1.5 flex items-center gap-1 rounded-md border border-blue-300 bg-inherit px-2 py-1.5 text-sm font-medium text-blue-300"><svg width="21" height="21" viewBox="0 0 21 21" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M15.3677 8.03125L17.3677 8.03125C17.92 8.03125 18.3677 8.47896 18.3677 9.03125L18.3677 16.0312C18.3677 17.1358 17.4722 18.0312 16.3677 18.0312L9.36768 18.0312C8.81539 18.0312 8.36768 17.5835 8.36768 17.0312L8.36768 15.0312M10.3677 2.03125L4.36768 2.03125C3.26311 2.03125 2.36768 2.92668 2.36768 4.03125L2.36768 10.0312C2.36768 11.1358 3.26311 12.0312 4.36768 12.0312L10.3677 12.0312C11.4722 12.0312 12.3677 11.1358 12.3677 10.0312L12.3677 4.03125C12.3677 2.92668 11.4722 2.03125 10.3677 2.03125Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"></path></svg><span>Copy</span></button><code>tree ~/Downloads
</code></pre>
<p>Play around with this tree tool and specify different folders on the server.</p>
</li>
<li>
<p><strong>Updating Installed Packages</strong>
Keep your system up-to-date by updating installed packages.</p>
</li>
</ol>
<pre class="relative"><button type="button" class="absolute right-2 top-1.5 flex items-center gap-1 rounded-md border border-blue-300 bg-inherit px-2 py-1.5 text-sm font-medium text-blue-300"><svg width="21" height="21" viewBox="0 0 21 21" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M15.3677 8.03125L17.3677 8.03125C17.92 8.03125 18.3677 8.47896 18.3677 9.03125L18.3677 16.0312C18.3677 17.1358 17.4722 18.0312 16.3677 18.0312L9.36768 18.0312C8.81539 18.0312 8.36768 17.5835 8.36768 17.0312L8.36768 15.0312M10.3677 2.03125L4.36768 2.03125C3.26311 2.03125 2.36768 2.92668 2.36768 4.03125L2.36768 10.0312C2.36768 11.1358 3.26311 12.0312 4.36768 12.0312L10.3677 12.0312C11.4722 12.0312 12.3677 11.1358 12.3677 10.0312L12.3677 4.03125C12.3677 2.92668 11.4722 2.03125 10.3677 2.03125Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"></path></svg><span>Copy</span></button><code>sudo apt upgrade
</code></pre>
<ol start="5">
<li>
<p><strong>Removing Software Package</strong>
To remove the <code>tree</code> package we installed earlier, run the  below command</p>
<pre class="relative"><button type="button" class="absolute right-2 top-1.5 flex items-center gap-1 rounded-md border border-blue-300 bg-inherit px-2 py-1.5 text-sm font-medium text-blue-300"><svg width="21" height="21" viewBox="0 0 21 21" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M15.3677 8.03125L17.3677 8.03125C17.92 8.03125 18.3677 8.47896 18.3677 9.03125L18.3677 16.0312C18.3677 17.1358 17.4722 18.0312 16.3677 18.0312L9.36768 18.0312C8.81539 18.0312 8.36768 17.5835 8.36768 17.0312L8.36768 15.0312M10.3677 2.03125L4.36768 2.03125C3.26311 2.03125 2.36768 2.92668 2.36768 4.03125L2.36768 10.0312C2.36768 11.1358 3.26311 12.0312 4.36768 12.0312L10.3677 12.0312C11.4722 12.0312 12.3677 11.1358 12.3677 10.0312L12.3677 4.03125C12.3677 2.92668 11.4722 2.03125 10.3677 2.03125Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"></path></svg><span>Copy</span></button><code>sudo apt remove tree
</code></pre>
<p><img src="https://darey-io-pbl-projects-images-latest.s3.eu-west-2.amazonaws.com/linux-foundations-with-shell-scripting/apt-remove.PNG" alt="Remove Package"></p>
</li>
</ol>
<p>Practice: Explore other tools you can install on a Linux server and practice everything again. For example, install the tol <code>nginx</code></p>
<p>In the next step, we would be engaging in more hands on project that involve using commands on a Linux system. Working with Linux commands typically includes tasks such as navigating the file system, managing files and directories and manipulating permissions.</p>
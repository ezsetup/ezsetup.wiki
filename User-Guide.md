   * [Introduction](#introduction)
      * [System Design](#system-design)
         * [The Frontend](#the-frontend)
         * [Scenarios](#scenarios)
         * [The Backend](#the-backend)
   * [Deploying EZSetup](#deploying-ezsetup)
      * [Basic Requirements](#basic-requirements)
      * [Deploying the Database Server](#deploying-the-database-server)
      * [Deploying the Application Server](#deploying-the-application-server)
      * [Go to EZSetup](#go-to-ezsetup)
   * [Logging In](#logging-in)
   * [Labs](#labs)
      * [New Lab](#new-lab)
      * [Manage Existing Lab](#manage-existing-lab)
         * [Deploying on OpenStack](#deploying-on-openstack)
         * [Deploying on AWS](#deploying-on-aws)
   * [Scenarios](#scenarios-1)
      * [New Scenario](#new-scenario)
         * [Canvas](#canvas)
         * [Tools](#tools)
            * [Select](#select)
            * [Instance](#instance)
            * [Router](#router)
            * [Network](#network)
            * [Link](#link)
         * [Backup / Restore](#backup--restore)
         * [Properties](#properties)
            * [Instance Properties](#instance-properties)
            * [Router Properties](#router-properties)
            * [Network Properties](#network-properties)
            * [Link Properties](#link-properties)
         * [Publishing Information](#publishing-information)
      * [Edit Existing Scenario](#edit-existing-scenario)
   * [Users](#users)
   * [Workspace](#workspace)
      * [Instance / Router Properties](#instance--router-properties)
      * [Network Properties](#network-properties-1)
      * [Link Properties](#link-properties-1)


# Introduction

EZSetup is a novel Web application capable of creating a variety of user-defined cybersecurity practice environments (e.g., labs and competition scenarios) in one or more computing clouds (e.g., OpenStack or Amazon AWS).  Distinct from previous cloud-based solutions, EZSetup does not rely on a particular cloud platform or technology.  It can interact with multiple clouds and instantiate virtual environments for security practices within them simultaneously, making EZSetup flexible and scalable. EZSetup provides a Web user interface for practice designers to visually create a practice scenario by dragging and dropping icons and the links between them, and it separates the Web interface for practice designers—the admin panel—from the one for practice executors—the user panel.  By doing so, EZSetup allows for customization and significantly reduces overhead in creating and using practice environments.  Completely spared from the complexity in creating practice environments, end users can jump right in and fully concentrate on cybersecurity practice.

EZSetup is among the latest in cloud-based platforms, a new trend in virtualization wherein complex networks and labs can be created at scale using public or private cloud resources.  One way EZSetup is unique is that it supports not only private clouds but also public clouds, which is not available in other security practice tools and systems.  In addition, the capability of working with multiple clouds and on-demand lab creation and server auto-configuration features make it highly flexible and scalable.

EZSetup was proposed by Yanyan Li, Dung Nguyen, and Mengjun Xie, Ph.D., in a paper published in the Proceedings of the 18th ACM Annual Conference on Information Technology Education (SIGITE'17).  You can view the full paper [here](https://mengjunxie.org/papers/SIGITE_2017.pdf) (DOI 10.1145/3125659.3125699).  The goal is to provide an easy and user-friendly mechanism to create virtual environments for cybersecurity practice on demand and at scale.  EZSetup can be applied to both academic curriculum (e.g., security labs) and extracurricular activities (e.g., cyber defense competitions).  With EZSetup, the authors hope to further lower the barriers in promoting hands-on cybersecurity practices and help address projected shortages of cybersecurity professionals.

## System Design

This is the overview of EZSetup.

It consists of a frontend (Web-based user interface (UI)) and a backend (the internal database not shown in here).  EZSetup is a Web application.  It can be deployed on a physical or virtual Web server.  In order to use EZSetup to create a virtual cybersecurity practice environment in a computing cloud (e.g., an OpenStack cloud), a user is required to have access to the target cloud and have necessary cloud resources (such as computing, networking, and storage resources) for the environment.

EZSetup aims to make it easy to create and deploy cybersecurity practice scenarios (e.g., labs or competitions) in a cloud by providing a user-friendly frontend and hiding all the technical complexity in the backend.  A lab instructor/manager or a competition creator only needs to fill in the cloud access credentials and a few parameters (e.g., a specific practice scenario and the specific users to whom it will be deployed) to instantiate a scenario.  EZSetup automates the deployment process by utilizing the specified cloud resources.  Once the deployment is finished, people seeking practice can log into EZSetup and select a scenario (called a lab in the prototype) to join.  By doing so, complexity in configuring a cybersecurity practice environment (e.g., setting virtual networks, routers and servers) is hidden to EZSetup users, whose interest is in security practice instead of environment setup.  In addition, the burden for instructors or managers is also significantly reduced.  EZSetup is designed to provide the following features:

* **Scalable and on-demand service.**  EZSetup can deploy security practice scenarios at scale (e.g., creating labs for only a few students or for hundreds of students) by leveraging the elasticity of computing clouds.  Moreover, EZSetup deployment is on demand, making it flexible and cost effective.

* **Customizable scenarios.**  EZSetup uses YAML-based scenario templates, in which the network topology and system configurations can be clearly defined.  With the Web-based visualization UI, a scenario can be easily created by dragging and dropping network and server icons onto a canvas and setting specific settings on them.

* **Multi-cloud support.**  EZSetup is not designed for any one particular cloud. Instead, it can work with multiple cloud providers; e.g., OpenStack, Amazon AWS, and Google Cloud Platform.  Lab managers and competition organizers can choose the most appropriate cloud for their needs.

* **Open source.**  EZSetup is an open source tool, aiming to benefit the cybersecurity education community and everyone else interested in cybersecurity.

* **Portability.**  EZSetup is a Web application and supports all major Web browsers.

* **Flexible user management.**  EZSetup adopts a multi-layer user management scheme.  All users can be divided into three categories:  EZSetup manager, lab manager, and lab user (lab here refers to a general practice scenario).  Lab managers and lab users are managed by a EZSetup manager.  For example, the instructor of a computer security course can add and manage all registered students as lab users and add a teaching assistant to manage the labs.  A lab manager is able to create, modify, and delete labs.  A lab user can only join existing labs and cannot create any.  The EZSetup manager is able to create, modify, and delete lab managers and lab users in addition to the labs themselves.  For a cyber defense competition scenario, competition organizers can act as the lab manager, and each participating team joins as a lab user, with all team members sharing the same lab user account.  In addition, a lab user can be given access to labs created by multiple lab managers, say if he or she registers for multiple courses.  Similarly, a single person can serve as lab manager under any number of EZSetup Managers (e.g., as a TA for multiple courses).

### The Frontend

The frontend UI contains two different webpages:  the admin panel and the user panel.  The admin panel is for EZSetup manager and lab managers where they can manage users and labs.  Several components are used in the admin panel including scenario designer, deployment management, and lab management.  The Scenario designer component helps a lab manager design lab scenarios through a visualization UI (i.e., via drag and drop on a canvas).  The deployment management UI helps deploy labs onto a cloud by providing a webpage for deployment parameters and interacting with the specified cloud.  The lab management UI receives network and server status information from the target cloud and displays the status of each created slice in EZSetup.  A slice is a collection of resources dedicated to single a user account.  The number of slices in a lab depends on the number of user accounts that need to access that lab.

EZSetup also provides a user panel that aims to provide only the information necessary for users so that they do not have to focus on lab management. Two main components—the lab listing and the lab viewer—are included in the user panel.  The lab listing displays all the labs deployed to that user.  The user can then see the lab’s network topology as well as detailed network and server information through the lab viewer.

Like other Web applications, EZSetup is accessed through a web browser and a login page. Once logged in, the admin panel will be displayed for lab managers and administrators, and the user panel will be displayed for normal end users.  A lab manager on the admin panel can either choose an existing scenario from a drop-down list or create a new one on the scenario design canvas.  After that, they can create a lab based on the selected scenario and then deploy it to a cloud (e.g., OpenStack or Amazon AWS) by supplying their cloud credentials.  The last step is to specify the lab’s users; a separate slice will be created for each.  After logging in, regular lab users can find the labs to which they have been granted access and see the network topology information of their registered lab, such as IP addresses.  Console access and snapshot creation are realized via the compute APIs provided by the different cloud services.  The workflows for lab managers and lab users are illustrated here.

![image alt text](image_0.png)

### Scenarios

Scenarios are explained in further detail later in the guide; however, as a brief introduction, they describe different types of security exercises such as labs and competitions.  A scenario consists of a scenario template file describing necessary networking and computing resources and several server configuration files specifying the software packages to be installed and the system settings to be applied.  Scenario creation and customization is supported through EZSetup’s Web GUI to cater to the needs of different users and to encourage creation of new scenarios.  EZSetup is aimed to support a wide spectrum of security labs and competitions to save its users time when they build practice environments.  For instance, scenarios currently under development include network security labs (e.g., SYN Flooding attack and DNS attack scenarios), Web security labs (e.g., Cross-Site Scripting attack and SQL Injection attack scenarios), and a CCDC-style cyber defense competition scenario.  The list of scenarios is expected to grow quickly once EZSetup is officially released.

### The Backend

The main function of the backend is to parse the input specified on the admin panel by a lab manager and to interact with the target cloud through specific cloud API to instantiate the scenario(s) in the cloud.  The backend consists of three types of modules:  a command parser, environment builders, and a server configurator.

The command parser can not only select an appropriate environment builder based on the specified cloud provider—e.g., OpenStack or Amazon AWS—but also reconstruct the scenario template based on the specified number of users or teams (slices) so that the reconstructed scenario template defines all the resources required by users or teams.  Essentially, a scenario template created on EZSetup Web GUI only includes the resources needed for one slice.  The total resources that are actually needed are calculated by the command parser based on the slice information provided by a lab manager.

An environment builder generates the required networks and VM instances for the specified scenario.  Several environment builders are provided in EZSetup, each responsible for interacting with one particular cloud; for example, there is one builder for OpenStack and one for Amazon AWS.  Thus, they enable EZSetup to support multiple clouds.  A separate session is created and maintained for each lab deployment request, making multiple simultaneous deployments possible.  To fulfill a deployment request, one environment builder needs to employ at least three types of APIs provided by a cloud:  identity API, network API, and compute API.  The identity API is needed because the initiator’s identity must be verified before resources are granted.  The network and compute APIs are for requesting the networking and computing resources from the cloud.

The server configurator is mainly used to set up servers based on the specified configuration, e.g., installing a software package or adjusting an application or system setting.  The server configuration is conducted using Ansible playbooks, which define all the actions to be performed on the server so that the configuration is automated without human intervention.  Finally, a SQL database is internally employed in the backend to bookkeep user and system information including user and manager account information and lab settings.

# Deploying EZSetup

EZSetup is deployed in two parts:  a database server and an application server.  While these can be housed in the same computer, it is advised they be set up on two different ones.  These may be either physical computers or [virtual machines](https://en.wikipedia.org/wiki/Secure_Shell) (VMs).  We assume that if you are deploying EZSetup, you have some basic knowledge of and experience with [Linux operating systems](https://en.wikipedia.org/wiki/Linux)—particularly the command line—and [Secure Shell](https://en.wikipedia.org/wiki/Secure_Shell) (SSH).

If you are using Windows and do not already have an SSH client, you can download PuTTY [here](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html).  The easiest way to install it is to download the appropriate installer in the green "Package files" box.  If you are unsure whether your operating system is 32- or 64-bit, Western Digital has a succinct [guide](https://support.wdc.com/knowledgebase/answer.aspx?ID=9405) to help you find that information for different versions of Windows.

## Basic Requirements

Each of the servers described above must run on a Linux distribution.  Whichever distribution(s) you choose, it/they must be capable of running [Docker](https://en.wikipedia.org/wiki/Docker_(software)) Community Edition.  The Docker team maintains a [list of downloads](https://store.docker.com/search?offering=community&operating_system=linux&q=&type=edition) separated by distribution, and you can click on each to see installation instructions and basic prerequisites.  At the time of this writing (early November 2017), the following distributions support Docker.  (Note that the AWS and Azure downloads are meant to be deployed directly in Amazon’s and Microsoft’s cloud services, respectively.)

* **Fedora:**  24, 25 (both 64-bit)

* **CentOS:**  any currently maintained version (archived versions not supported)

* **Ubuntu:**  Zesty 17.04 (LTS), Yakkety 16.10, Xenial 16.04 (LTS), Trusty 14.04 (LTS) (all 64-bit)

* **Debian:**  Stretch (stable) / Raspian Stretch, Jessie 8.0 (LTS) / Raspian Jessie, Wheezy 7.7 (LTS) (all 64-bit)

The EZSetup development team currently uses Ubuntu 16.04 (LTS), which you can download [here](https://www.ubuntu.com/download/server/thank-you?country=US&version=16.04.3&architecture=amd64).  Using this will allow you to use the included install-docker.sh and install-compose.sh scripts to automate installing Docker Community Edition and [Docker Compose](https://docs.docker.com/compose/install/).  If you choose to download a distribution yourself, be sure that you download the server version, **not** the desktop version.

What are the minimum system requirements for these servers, other than that they be able to run Docker 17?

## Deploying the Database Server

1. Install your preferred Linux distribution on either a physical or virtual machine.  This machine must have network access to the application server and to the cloud on which you plan to deploy EZSetup labs.  (It may exist within the cloud you plan to use for labs.)

2. Log in to the server directly or via SSH.

3. Copy all included scripts to your home directory in the server and make them runnable with the following command:

chmod 755 ~/*.sh

4. Install [Docker Community Edition](https://store.docker.com/search?offering=community&operating_system=linux&q=&type=edition).  If you are using Ubuntu, you may run the included install-docker.sh script with the following command:

~/install-docker.sh

5. Log in to your GitLab Docker registry with the following command:

sudo docker login registry.gitlab.com

Then supply your GitLab username and password.

6. Add the following lines to your ~/.env file:

POSTGRES_USER=ezsetup

POSTGRES_PASSWORD=*[your database password]*

PG_IMAGE_VERSION=*[**Docker image version no.; WHAT IS THIS?**]*

PGDATA=/var/lib/postgresql/data/pgdata

export POSTGRES_USER

export POSTGRES_PASSWORD

export PG_IMAGE_VERSION

export PGDATA

7. Run the included start-db.sh with the following command:

~/start-db.sh

## Deploying the Application Server

The application server is a little more complicated.  It holds Docker containers for the proxy server as well as the frontend and backend APIs.  The EZSetup release notes are supposed to have the latest version numbers of these containers; what are these, and how does one find them?  Docker Compose is needed to allow the three containers to run together.

1. Install your preferred Linux distribution on either a physical or virtual machine.  This machine must have network access to the application server and to the cloud on which you plan to deploy EZSetup labs.  (It may exist within the cloud you plan to use for labs.)

2. Log in to the server directly or via SSH.

8. Copy all included scripts to your home directory in the server and make them runnable with the following command:

chmod 755 ~/*.sh

3. Install [Docker Community Edition](https://store.docker.com/search?offering=community&operating_system=linux&q=&type=edition) and [Docker Compose](https://docs.docker.com/compose/install/).  If you are using Ubuntu, you may run the included install-docker.sh and install-compose.sh scripts with the following command:

~/install-docker.sh && ~/install-compose.sh

4. Log in to your GitLab Docker registry with the following command:

sudo docker login registry.gitlab.com

Then supply your GitLab username and password.

5. Add the following lines to your ~/.env file:

WEBAPP_VUE_VERSION=0.9.3 *[or newer version]*

REVERSE_PROXY_VERSION=0.4.2 *[or newer version]*

API_SERVER_VERSION=0.9.6-rc1 *[or newer version]* #THERE IS NO v0.9.6-rc2

POSTGRES_USER=ezsetup

POSTGRES_PASSWORD=*[your database password]*

POSTGRES_HOST=*[your database server’s local IP address]*

export WEBAPP_VUE_VERSION

export REVERSE_PROXY_VERSION

export API_SERVER_VERSION

export POSTGRES_USER

export POSTGRES_PASSWORD

export POSTGRES_HOST

6. Ensure that docker-compose.yml, up-services.sh, and down-services.sh are in your home directory.  Then run the following command from your home directory:

bash up-services.sh all

7. If you have a firewall in place, allow incoming and outgoing network traffic on ports 80, 443, and 5002.  This permits communications with other computers for HTTP, HTTPS, and EZSetup, respectively.  Both TCP and UDP?

## Go to EZSetup

You can now navigate to your application server in a web browser.  Simply enter its public IP address (the same one you used for SSH) into the URL bar and press Enter.

# Logging In

1. Start OpenVPN GUI.  In the system tray at the right side of the taskbar, right-click the OpenVPN GUI icon and select "Connect."  Enter your username and password and wait for the connection to be established.

2. Open a web browser and navigate to your EZSetup login page.  If you do not know the URL, ask your EZSetup administrator.

3. Enter your registered email address and password.  Click "Sign In."

![image alt text](image_1.png)

Depending on your privileges, you will see between one and four tabs:  "Labs," “Scenarios,” “Users,” and “Workspace.”

![image alt text](image_2.png)

This user is the EZSetup Manager and has permissions to manage labs, scenarios, and other users but does not have any workspaces.  The "Workspace" tab only appears for users that this user creates, regardless of the permissions they have been given.

# Labs

This tab is used to create and maintain labs.  Each lab should be built from a scenario and provided to a number of users.  Any labs you have permission to manage will be listed numerically.  You can edit any of them or add a new one.

![image alt text](image_3.png)

## New Lab

Create a new lab by clicking the "New lab" button below the list of available labs.

![image alt text](image_4.png)

You will see the lab-creation page.

![image alt text](image_5.png)

The name and description assigned determine how the lab appears in the lab list upon creation; they are also visible to users the users you specify when managing the lab.  "Scenario type" is a dropdown list filled with scenarios created using the “Scenarios” tab; you may also click “New scenario” to create a new one.

![image alt text](image_6.png)

When you have finished setting the name, description, and scenario type, click the green "CREATE" button at the bottom of the page.

## Manage Existing Lab

To manage a lab you have created or been given permission to manage, click the blue "Manage" button to the right of its name in the lab list.

![image alt text](image_7.png)

You will see the deployment page, where you can set the users to whom the lab will be given, and you can select the details of how to deploy the lab using either OpenStack or Amazon Web Services (AWS):

![image alt text](image_8.png)

To select a user, enter all or part of their name or email address into the search field and click the blue "Search" button.  This will bring up a list of users whose names or email addresses match the search.

![image alt text](image_9.png)

Click the "Add" button next to a user to add them to the users list.

![image alt text](image_10.png)

Continue to add users in this way until you have selected all of the users you want.

![image alt text](image_11.png)

Note that you can also find multiple users at once.  To find all users with email addresses at ualr.edu, simply search for "ualr.edu":

![image alt text](image_12.png)

Once you have added users, select deployment details at the bottom of the page.  The layout is different depending on whether you plan to deploy on OpenStack or AWS:

![image alt text](image_13.png)

### Deploying on OpenStack

For OpenStack, "AuthURL" will automatically fill to http://keystone.maas:5000/v2.0, but you may need to adjust it to match your OpenStack platform.  To find the appropriate URL, log in to your OpenStack account and select Project › API Access in the lefthand menu.  When the API Access page loads, your AuthURL is listed next to the “Identity” service.

![image alt text](image_14.png)

If you have an account with [Chameleon Cloud](https://www.chameleoncloud.org/), you can use https://openstack.tacc.chameleoncloud.org:5000/v2.0; note that you need a Chameleon account for this to work.  The remaining fields are for your OpenStack username and password and the OpenStack project on which you wish to deploy the lab.

![image alt text](image_15.png)

To locate a project to which you have access, see either Identity › Projects in the lefthand menu or the dropdown menu at the top-left of the page:

![image alt text](image_16.png)

![image alt text](image_17.png)

When you click "DEPLOY," you will see a loading screen showing a slice of the lab for each user you added:

![image alt text](image_18.png)

If you check your OpenStack backend, you will notice some new instances.  Select Compute › Instances in the lefthand menu to view them.

![image alt text](image_19.png)

[Change images to new OS backend when available.]

If you look at Network › Network Topology in the lefthand menu, you can see the new network in the overall OpenStack architecture:

![image alt text](image_20.png)

The lavender grouping is the WAN with Charles:

![image alt text](image_21.png)

![image alt text](image_22.png)

The green grouping is the LAN with Alice and Bob:

![image alt text](image_23.png)

![image alt text](image_24.png)

![image alt text](image_25.png)

When all parts of each slice are finished deploying on OpenStack, you will see that the slices are active, and you will have the option to delete the lab with the "DESTROY" button.

![image alt text](image_26.png)

### Deploying on AWS

For AWS, you must specify your access key ID and secret access key and the AWS region in which you wish to deploy the lab.  !!I have lost my credentials for logging into AWS and won’t be able to show how to find Access Key ID and Secret Access Key!!

%ADD AWS EXAMPLE%

# Scenarios

This tab is used to create and maintain scenarios, which are templates from which you can build labs.  Any scenarios that you have permission to edit will be listed numerically.  You can edit any of them or add a new one.

![image alt text](image_27.png)

An example scenario is given in the image below, which represents two networks connected by a router.  The first network, a local area network, or LAN, has two computers, or instances, connected to it; these are labeled Alice and Bob.  The second network, a wide area network, or WAN, only has one instance, Charles, connected to it.  %EXPLAIN FURTHER%  ??Explain how this works on the cloud??  Part of intro.

![image alt text](image_28.png)

 

## New Scenario

To create a new scenario, click the "New scenario" button below the list of editable scenarios.

![image alt text](image_29.png)

You will see scenario-creation page.

![image alt text](image_30.png)

This top part of this page is separated into three gray sections:  the left one is for tools and the backup/restore utility; the middle one is the canvas, on which the scenario is laid out visually; and the right one is displays properties and options for items that are selected on the canvas.  The bottom part of the page is where you enter information about the scenario and publish it for use in labs.  Here is an example of what the page looks like after adding scenario items:

![image alt text](image_31.png)

### Canvas

The canvas is the middle area on the screen and visually represents the scenario’s topology.

![image alt text](image_32.png)

Hovering over any item on the canvas will highlight it with an aqua-colored glow:

![image alt text](image_33.png)

### Tools

Tools provide options for manipulating the topology represented on the canvas.  Use them by clicking inside the canvas.

![image alt text](image_34.png)

#### Select

The "Select" tool allows you to select items that you have placed on the canvas.

#### Instance

The "Instance" tool allows you to place instances, or VMs, onto the canvas.  Instances represent the computers in the scenario and can be set up with a variety of operating systems and functionalities (see Properties below).  Click within the canvas to add an instance to the topology.

![image alt text](image_35.png)

#### Router

The "Router" tool allows you to place routers onto the canvas.  Routers connect different networks, such as the LAN and the WAN in the example.  Click within the canvas to add one to the topology.

![image alt text](image_36.png)

#### Network

The "Network" tool allows you to place networks onto the canvas.  Networks connect individual instances and routers to one another, and all links within a network have IP addresses that fall within the limits specified by its CIDR property.  Click within the canvas to add a network to the topology.

![image alt text](image_37.png)

#### Link

The "Link" tool allows you to place links between instances, routers, and networks.  A link can only go from an instance to a network or from a router to a network, and it represents the IP address that the instance or router has within that network.  Two items cannot be connected by more than one link.  To place a link, click the item at one end and then the item at the other end.  Because of technical limitations, the final number in an IP address must be at least 3.  (Additionally, none of the four numbers in an IP address may exceed 255.  See the [Wikipedia article](https://en.wikipedia.org/wiki/IPv4) for more information.)

![image alt text](image_38.png)

### Backup / Restore

"Backup" is an export utility that allows you to download a JSON file containing information about your scenario.  This is how you can save your work on a scenario for use on other accounts or simply save it without publishing it.

"Restore" is an import utility that is currently not implemented.  It allows you to load a scenario from an exported JSON file.

![image alt text](image_39.png)

### Properties

The properties window contains information about the currently selected item on the canvas and allows you to delete it if you wish.

![image alt text](image_40.png)

#### Instance Properties

Instance properties include name, image, and options to enable password authentication and noVNC.

![image alt text](image_41.png)

"Name" helps you distinguish instances from one another; an instance’s name is displayed above it.  A single name may be used on multiple instances, but this practice is not recommended.  “Image” is the VM image from which you wish to boot the instance; you must enter the name of the image exactly as it is in OpenStack or AWS, which ever you intend to use.  “Enable password authentication” generates a random password for the instance’s default account; if this box is left unchecked, the password will be set to the default for that instance’s operating system.  “noVNC” provides a web-based GUI accessible via a link in the instance’s properties after you deploy the lab; leaving this box unchecked forces the user to connect using SSH.  ??Note that the “noVNC” option only works when deploying on OpenStack?? [I’m not sure why I put that there, but I had a reason at one point…]

#### Router Properties

Router properties include name and options to enable password authentication and noVNC.

![image alt text](image_42.png)

"Name" helps you distinguish instances from one another, though a router’s name is not displayed next to it.  As with instances, “Enable password authentication” generates a random password for the router’s default account; if this box is left unchecked, the password will be set to the default for that router’s operating system.  Also as with instances, “noVNC” provides a web-based GUI accessible via a link in the router’s properties after you deploy the lab; leaving this box unchecked forces the user to connect using SSH.  ??Note that the “noVNC” option only works when deploying on OpenStack?? [I’m not sure why I put that there, but I had a reason at one point…]

#### Network Properties

Network properties include name and CIDR configuration.

![image alt text](image_43.png)

"Name" distinguishes routers from one another; an instance’s name is displayed above it.  A single name may be used on multiple instances, but this practice is not recommended.  “CIDR” specifies the range of IP addresses on the network.  (See [CIDR](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing#CIDR_notation) on Wikipedia for more information.)

#### Link Properties

Links only contain IP addresses.  The address entered for a link must fall within the limits specified by its network’s CIDR property.

![image alt text](image_44.png)

### Publishing Information

The name and description assigned at the bottom of the page determine how the scenario appears in the scenario list upon publication.  The name will also show up in the list of available scenarios when creating labs.  "Publicly available" allows other lab administrators—users with lab permissions—to create labs based on the scenario; this designation may be given or revoked at any time.  [I still need to test what happens when a scenario is made publicly unavailable while another admin is using it to create a lab, but I currently don’t have access to two computers in order to do this.]

![image alt text](image_45.png)

## Edit Existing Scenario

To edit an existing scenario, click on the blue edit button to the right of its name in the scenario list.

![image alt text](image_46.png)

The edit page allows you to change the same properties and looks nearly identical.  The only difference is that the "Publish" button is now an “Update” button:

![image alt text](image_47.png)

# Users

Users that you have added are displayed in a list.

![image alt text](image_48.png)

To create a new user, click the "New User" button at the top of the list.

![image alt text](image_49.png)

This will take you to the new user page.

![image alt text](image_50.png)

Enter the user’s information and select the permissions they will have.  "Labs management" gives the user permission to create and manage labs, “Scenarios management” permission to create and edit scenarios, and “Users management” permission to add new users.

![image alt text](image_51.png)

Click the "SUBMIT" button to add the user, who will then show in the list of users:

![image alt text](image_52.png)

The user that was just added is an administrator because she has all three available permissions.  To add a standard user, such as a student, fill out the "Full name," “Email address,” and “Password” fields on the new user page, but do not select any of the permissions:

![image alt text](image_53.png)

Notice that the administrator has all four tabs—Labs, Scenarios, Users, and Workspace—whereas the standard user only has a single tab for his workspace:

![image alt text](image_54.png)

![image alt text](image_55.png)

# Workspace

The Workspace tab shows all of the labs that have been deployed for a user.  More specifically, it shows a list of the slice of each lab that has been allocated to that user.

![image alt text](image_56.png)

Click the blue "View" button next to the lab’s title to view its setup.  This mirrors the scenario on which the lab is based.

![image alt text](image_57.png)

Click on any item—instance, router, network, or link—to view its properties.

![image alt text](image_58.png)

## Instance / Router Properties

Instances and routers share the same types of properties:  name, public IP address, VNC access link, password, and status.

![image alt text](image_59.png)

"Name" describes the name of the instance or router.  Users will see this in the instance or router’s terminal; for example, when in the terminal for the instance represented above, the command line will show ubuntu@victim.  “Public IP” is the IP address that faces the public network, which is to say the one that you can use to access it directly via SSH.  “VNC” provides the link to open the instance or router’s web-based GUI; this option does not exist if the instance or router was deployed without the “noVNC” box checked in its scenario.

![image alt text](image_60.png)

![image alt text](image_61.png)

"Password" is the password you use to access the instance or router through either VNC or SSH.  To display it, click the “Show” button nest to the “Password” label:

![image alt text](image_62.png)			![image alt text](image_63.png)

"Status" indicates whether the instance or router is active and thus can be accessed.

## Network Properties

Network properties include name and CIDR notation.

![image alt text](image_64.png)

"Name" distinguishes networks from one another.  “CIDR” shows the CIDR notation for the range of IP addresses that the network covers.

## Link Properties

A link only has a single property:  its IP address.

![image alt text](image_65.png)

Bear in mind that this is the IP address of the instance or router at one end of the link within the network at the other end.


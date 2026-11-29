# Apache2 Web Server with Vagrant

I created this project to set up an Apache2 web server with a demo website using Vagrant and VirtualBox.

The idea is to make the setup simple and automated, so the server can be up and running with just one command.

### What You Need

- VirtualBox: https://www.virtualbox.org/
- Vagrant: https://developer.hashicorp.com/vagrant

### How to Run

**1.** Install VirtualBox and Vagrant.

**2.** Clone the repository to your computer:

```bash
git clone https://github.com/matbuha/vm-apache2.git
```

**3.** Open CMD or terminal and go to the project folder:

```bash
cd vm-apache2
```

**4.** Start the virtual machine:

```bash
vagrant up
```

Vagrant will set up the virtual machine and configure the Apache2 server.

**5.** Open your browser and go to:

http://192.168.33.10

You should now see the demo website running on your Apache2 server.

### Technologies
- Linux
- Apache2
- Vagrant
- VirtualBox

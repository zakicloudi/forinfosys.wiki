Welcome to the forinfosys wiki!
  Use the repository for the configuration and code that will:
a.       Spin up a Linux Vagrant box of your choice
			vagrant init ubuntu/xenial64
b.      Configure Vagrant to use Ansible/Chef  as the provisioner 
		config.vm.provision - is configured to make chef as provisioner.
        	   
c.       Configure the box with an IP address available to the hosting OS
		config.vm.network - does assign ip address to box, as mentioned in Vagrantfile.
		
d.      Write playbook/playbooks to:
i.            Install and start docker - chef recipie will install docker and pull nginx to listen on port 8080
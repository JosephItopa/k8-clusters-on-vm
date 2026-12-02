Vagrant.configure("2") do |config|
    config.vm.box = "ubuntu/jammy64"
    config.vm.hostname = "k3d-lab"

    # Forward Kubernetes API and app ports
    config.vm.network "forwarded_port", guest: 6443, host: 6443 # k8s API
    config.vm.network "forwarded_port", guest: 8080, host: 8080 # Apps
    config.vm.network "forwarded_port", guest: 8081, host: 8081 

    config.vm.provider "virtualbox" do |vb|
        vb.memory = "4096"
        vb.cpus = 2
        vb.name = "k3d-k8s-lab"
    end

    config.vm.provision "shell", path: "setup-k3d.sh"
end

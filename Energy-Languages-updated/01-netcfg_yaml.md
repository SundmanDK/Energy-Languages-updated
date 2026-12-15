network:

  version: 2
  
  renderer: networkd
  
  ethernets:
  
    enp0s31f6:
    
      dhcp4: no
      
      adresses: [192.168.50.??/24]
      gateway4: 192.168.50.1
      nameservers:
        adresses: [8.8.8.8,4,4,4,4]

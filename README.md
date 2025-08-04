## Mega Lab "CCNA" Practice Part 2 Topology ##
This is a simple hands-on project I created while studying for the CCNA certification.

## 📘 Scenario ## 
In this setup, the network consists of four separate segments, each in its own broadcast domain.
To enable communication between these isolated networks, Inter-VLAN Routing is implemented using the Router-on-a-Stick (ROAS) technique.

Although VLANs are configured, their purpose here is not to separate a single network into multiple domains — rather, 
they are used to allow routing between pre-existing isolated networks via sub-interfaces on the router.

In this lab, I simulate a network environment with four separate VLANs, each assigned to a different department . 
The main objective is to enable communication between them using Inter-VLAN Routing through a single router interface (Router-on-a-Stick configuration).

## ✍️ Step-by-step solution ##

1️⃣ VLAN Configuration (
  
- Switch 4  
  ```
  vlan 10
  name Accouting
  exit

  vlan 20
  name Sales
  exit

  vlan 30
  name IT
  exit

  vlan 40
  name HR
  exit

  NOTE: Repeat this VLAN configuration on all switches
  ```
2️⃣ Access Port Configuration

- Switch 3
  ```
  int range fa 0/2-3
  switchport mode access
  end
   ```

- Switch 2
    ```
    int ra fa 0/2-5
     swi mo acc
     swi mo acc vlan 20
     end
     ```
- Switch 1
  ```
     int ra fa 0/2-9
     swi mo acc
     swi mo acc vlan 30
     end
     ````
- Switch 0
  ```
      int ra fa 0/2-7
      swi mo acc
      swi mo acc vlan 40
      end
  ```
3️⃣ Trunk Port Configuration

- Switch 4
  ```
        int ra fa 0/1-5
        swi mo trunk
        end
  ```
4️⃣ Router Sub-interface Configuration

- Router 0
  ```
       int fa 0/0
        no sh
  ```
```
On interface 0/0, i configure four sub-interfaces, each associated with a different VLAN.
  Every sub-interface has its own IP address and is configured so that the VLANs
  are logically separated and cannot communicate with each other.
```
  ```
  
        int fa 0/0.10
        encapsulation dot 1 q  10
        ip add 192.168.1.161   255.255.255.240
        exit
        
        
        int fa 0/0.20
        encapsulation dot 1 q 20
        ip add 192.168.1.129   255.255.255.224
        exit
        
        
        int fa 0/0.30
        encapsulation dot 1 q 30
        ip add 192.168.1.1  255.255.255.192
  
        
        int fa 0/0.40
        encapsulation dot 1 q 40
        ip add 192.168.1.65    255.255.255.192
        end
  ```


5️⃣ OSPF Configuration


  
Given that there are four separate networks, each residing in a different broadcast domain,
OSPF is used to route between them.

  

 - Router 0
    ```
    router ospf 1
    net 192.168.1.160   0.0.0.15 area 0
    net 192.168.1.128   0.0.0.31 area 0
    net 192.168.1.0     0.0.0.63 area 0
    net 192.168..1.64   0.0.0.63 area 0
    end
    ```
-------------------------------------------------------------

6️⃣ End Device Configuration 

  - Switch 3
    
    * PC0
      
      IP = 192.168.1.162
      
      SM = 255.255.255.240
      
      GW = 192.168.1.161

    * PC2
      
      IP = 192.168.1.163
      
      SM = 255.255.255.240
      
      GW =192.168.1.161

- Switch 2
  
  * PC3
    
    IP = 192.168.1.130
    
    SM = 255.255.255.224
    
    GW = 192.168.1.129

  * PC4

    IP = 192.168.1.131
    
    SM = 255.255.255.224
    
    GW = 192.168.1.129
    
- Switch 1
  
  * PC7

    IP = 192.168.1.2
    
    SM = 255.255.255.192
    
    GW = 192.168.1.1


  * PC11

    IP = 192.168.1.3
    
    SM = 255.255.255.192
    
    GW = 192.168.1.1


- Switch 0

  * PC15
 
    IP = 192.168.1.66
    
    SM = 255.255.255.192
    
    GW = 192.168.1.65

  * PC16

    IP = 192.168.1.67
    
    SM = 255.255.255.192
    
    GW = 192.168.1.65


# 🖥️ End Devices Configuration #

| Switch   | Device | IP Address    | Subnet Mask     | Default Gateway |
| -------- | ------ | ------------- | --------------- | --------------- |
| Switch 3 | PC0    | 192.168.1.162 | 255.255.255.240 | 192.168.1.161   |
|          | PC2    | 192.168.1.163 | 255.255.255.240 | 192.168.1.161   |
| Switch 2 | PC3    | 192.168.1.130 | 255.255.255.224 | 192.168.1.129   |
|          | PC4    | 192.168.1.131 | 255.255.255.224 | 192.168.1.129   |
| Switch 1 | PC7    | 192.168.1.2   | 255.255.255.192 | 192.168.1.1     |
|          | PC11   | 192.168.1.3   | 255.255.255.192 | 192.168.1.1     |
| Switch 0 | PC15   | 192.168.1.66  | 255.255.255.192 | 192.168.1.65    |
|          | PC16   | 192.168.1.67  | 255.255.255.192 | 192.168.1.65    |
    

 
 
7️⃣ Router-to-Server Point-to-Point Link

 The network 172.16.1.0/30 will be used for the point-to-point connection between the router and the server, with the router assigned 172.16.1.
 A /30 subnet offers 4 IP addresses in total. Out of these, two are reserved — one as the network address and one as the broadcast address.
 The assignable IPs for hosts are 172.16.1.1 and 172.16.1.2.

- Router 0
  ```
  int fa 0/1
  ip add 172.16.1.1  255.255.255.252
  no sh
  exit
  router ospf 1
  net 172.16.1.1  0.0.0.3 area 0
  end
  ```
- Server
  
  IP = 172.16.1.2

  SM = 255.255.255.252

  GW = 172.16.1.1 

--------------------------------------------------

## 🔧 Technologies Used ##

VLANs

Sub-interfaces

Inter-VLAN routing using ROAS (Router on a Stick)

OSPF routing protocol

IP addressing and subnetting 

Router-to-server connection


















  


  











  
              
        



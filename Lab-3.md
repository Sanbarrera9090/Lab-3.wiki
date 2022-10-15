Welcome to the Lab-3 wiki!

**1. Monte la topología lógica en la sala de redes emulado (topología física) en CISCO Packet Tracer. Utilice los modelos de Switch CISCO Serie 2960 y Router Cisco 2811.**

<img width="924" alt="Capture d’écran 2022-10-14 à 23 02 52" src="https://user-images.githubusercontent.com/78422799/195967905-4793ff9a-5b00-42a9-950f-eb1bf4058dfc.png">

**2. El administrador de red dispone el espacio de direcciones IP 190.30+X.0.0/16 (donde X es su número de grupo de trabajo. Revisar la sección de Anexo del LA#2). El administrador le pide a Ud. y a su equipo plantear una propuesta de división de redes para las subredes presentadas en la topología de red (Figura 1), teniendo en cuenta la información de red de la Tabla 1 y que cada VLAN requiere 254 clientes.**

<img width="591" alt="Capture d’écran 2022-10-14 à 23 02 34" src="https://user-images.githubusercontent.com/78422799/195967916-116586db-f650-478c-9244-be758ffcab7d.png">

**3. Una vez planteada la división en subredes, construya la tabla de direccionamiento de toda la topología de red, teniendo en cuenta la siguiente estructura:**

<img width="473" alt="Capture d’écran 2022-10-14 à 23 01 20" src="https://user-images.githubusercontent.com/78422799/195967872-bd25a80a-9426-4d6d-a620-43e907b9e6c4.png">

**4.Realice la configuración básica de los switches y router CISCO de acuerdo con el procedimiento o lista de pasos propuestos en las lecturas recomendadas. Asigne manualmente a cada una de las interfaces de red las direcciones IP de acuerdo a la tabla de direccionamiento construida en el paso anterior.**



Switch>enable

Switch#configure terminal

Enter configuration commands, one per line. End with CNTL/Z.

Switch(config)#hostname Switch3

Switch3(config)#line console 0

Switch3(config-line)#password cisco

Switch3(config-line)#login

Switch3(config-line)#exit

Switch3(config)#line vty 0 15

Switch3(config-line)#password cisco

Switch3(config-line)#login

Switch3(config-line)#exit

Switch3(config)#ip default-gateway 10.6.99.1

Switch3(config)#banner motd #Buenos Dias Usuario#


Switch3(config)#interface range fa0/1-24

Switch3(config-if-range)#shutdown

Switch3(config-if-range)#exit

Switch3(config)#interface range Gi0/1-2

Switch3(config-if-range)#shutdown


Switch3(config-if-range)#exit

Switch3(config)#interface range fa0/2-6

Switch3(config-if-range)#switchport mode trunk

Switch3(config-if-range)#switchport trunk native vlan 99

Switch3(config-if-range)#no shutdown 


Switch3(config-if-range)#exit

Switch3(config)#vlan 35

Switch3(config-vlan)#name Tecnologia


Switch3(config-vlan)#vlan 20

Switch3(config-vlan)#name Tesoreria


Switch3(config-vlan)#vlan 40

Switch3(config-vlan)# name Marketing

Switch3(config-vlan)#vlan 55

Switch3(config-vlan)#name servicio-tecnico

Switch3(config-vlan)#exit

Switch3(config)#interface range fastEthernet0/7-10

Switch3(config-if-range)#Switchport access vlan 35

Switch3(config-if-range)#exit

Switch3(config)#interface range fa0/11-15

Switch3(config-if-range)#Switchport access vlan 20

Switch3(config-if-range)#exit

Switch3(config)#interface range fa0/16-20

Switch3(config-if-range)#switchport access vlan 40

Switch3(config-if-range)#exit

Switch3(config)#interface range fa0/21-24

Switch3(config-if-range)#switchport access vlan 55

Switch3(config-if-range)#exit

Switch3(config)#interface range fa0/2-6

Switch3(config-if-range)#switchport access vlan 99

Switch3(config-if-range)#exit

Switch3(config)#interface vlan 99

Switch3(config-if)#


%LINK-5-CHANGED: Interface Vlan99, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan99, changed state to up

Switch3(config-if)#ip address 190.34.99.1  255.255.255.0

Switch3(config-if)#exit

Switch3(config)#interface range fa0/6-24

Switch3(config-if-range)#no shutdown


Switch3(config-if-range)#exit

Switch3(config)#interface range Gi0/1-2

Switch3(config-if-range)#no shutdown

%LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to down

%LINK-5-CHANGED: Interface GigabitEthernet0/2, changed state to down

Switch3(config-if-range)#exit

Switch3(config)#enable password cisco

Switch3(config)#exit

Switch3#


%SYS-5-CONFIG_I: Configured from console by console

Switch3#copy running-config startup-config 

Destination filename [startup-config]? 

Building configuration...

[OK]



**5. Verifique que se haya asignado correctamente las direcciones IP a cada una de las interfaces NIC de los PCs. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.**

**6. Cree y configure las VLANs de acuerdo con el procedimiento desarrollado en clase y según la asignación de VLAN mostrada en la Tabla 1.**

**7. Verifique que se hayan creado y configurado correctamente las VLANs. ¿Qué comando CISCO debe utilizar? Capture la verificación realizada.**

**8. Configure la comunicación interVLANs en la topología de red. ¿En qué interface del router se debe configurar? ¿Cuántas subinterfaces se deben crear y configurar? ¿Qué protocolo de encapsulamiento se debe configurar?**

**9. Verifique que haya conectividad entre las PCs pertenecientes a la misma VLAN. ¿Qué comandos TCP/IP debe utilizar? ¿Los PCs tienen conectividad con su puerta de enlace? ¿Por qué? ¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué? Capture la verificación realizada.**

**10. Verifique que sea posible hacer Telnet desde un PC a los demás switches y al router. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.**

**11. Analice el tráfico generado en la LAN al verificar la conectividad de un PC a otro y de un PC al gateway. Adicionalmente, entre dos PCs pertenecientes a VLANs distintas. Justifique su análisis utilizando capturas con el simulador de Cisco Packet Tracer (vista simulación).**

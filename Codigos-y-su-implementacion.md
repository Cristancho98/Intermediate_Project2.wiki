## COMUNICACIÓN I2C
1. Iniciar la raspberry y acceder a la consola de comando
2. Configurar la raspberry
  * sudo raspi-config
  * selesccionar interfacing options
  * seleccionar i2c 
  * seleccionar si
  * seleccionar aceptar
  * seleccionar finish
  
3. Verificar la comunicación I2C usando sudo i2cdetect -y 1
4. Instalar python sudo apt-get install python-smbus
5. Instalar librerias usando sudo apt-get install rpi.gpio 
6. Crear el script de Python usando sudo nano NOMBREDELSCRIPT.py (Tener presente en que directorio se guardo)
7. Compilar el script usando python NOMBREDELSCRIPT.py

**DIAGRAMA DE CONEXIÓN I2C** //LISTO
![esque](https://github.com/Cristancho98/Intermediate_Project2/blob/master/Esquem%C3%A1ticos/I2C_esquematico.PNG?raw=true)


## PROCEDIMIENTO DE LA SOLUCIÓN
**DIAGRAMA DE CONEXIÓN** 
![](https://github.com/Cristancho98/Intermediate_Project2/blob/master/Diagramas/Conexi%C3%B3n.PNG?raw=true)


**CONFIGURACIÓN DE RASPBERRY COMO ACCESS POINT**
* sudo apt install dnsmasq hostapd
* sudo systemctl stop dnsmasq
* sudo systemctl stop hostapd
* sudo nano /etc/dhcpcd.conf

copiar en el final del archivo 

    interface wlan0
           static ip_address=192.168.4.1/24
           nohook wpa_supplicant
           
* sudo service dhcpcd restart
* sudo service dhcpcd restart
* sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.orig
* sudo nano /etc/dnsmasq.conf

COPIAR EN EL ARCHIVO

    interface=wlan0      # Use the require wireless interface - 
    usually wlan0
    dhcp-range=192.168.4.2,192.168.4.20,255.255.255.0,24h

**Configuración del software host del punto de acceso (hostapd)**

* sudo nano /etc/hostapd/hostapd.conf

AGREGAR ESTO

    interface=wlan0
    driver=nl80211
    ssid= NOMBREDELARED
    hw_mode=g
    channel=7
    wmm_enabled=0
    macaddr_acl=0
    auth_algs=1
    ignore_broadcast_ssid=0
    wpa=2
    wpa_passphrase=AardvarkBadgerHedgehog
    wpa_key_mgmt= CONTRASEÑADELARED
    wpa_pairwise=TKIP
    rsn_pairwise=CCMP

* sudo nano /etc/default/hostapd

reemplazar la linea #DAEMON_CONF 

    DAEMON_CONF="/etc/hostapd/hostapd.conf"

**PONERLO EN MARCHA**
* sudo systemctl unmask hostapd
* sudo systemctl enable hostapd
* sudo systemctl start hostapd
* sudo nano /etc/sysctl.conf

DESCOMENTE ESTA lÍNEA

    net.ipv4.ip_forward=1

* sudo iptables -t nat -A  POSTROUTING -o eth0 -j MASQUERADE
* sudo sh -c "iptables-save > /etc/iptables.ipv4.nat"

EDITAR /etc/rc.local y agregar justo antes de exit 0

    iptables-restore < /etc/iptables.ipv4.nat

* Reiniciar raspberry









**SCRIPT DE PYTHON** 
     
    import time
    import sqlite3
    import datetime
    import smbus
    from time import sleep
    import time
    import RPi.GPIO as GPIO

    bus = smbus.SMBus(1)
    address = 0x04
    GPIO.setmode(GPIO.BCM)
    GPIO.setup(18, GPIO.IN, pull_up_down=GPIO.PUD_DOWN)

    def InsertData(temp):
        ts = time.time()
        st = datetime.datetime.fromtimestamp(ts).strftime('%Y-%m-%d %H:%M:%S')
        conn=sqlite3.connect('/home/pi/iot4.db')
        curs=conn.cursor()
        ##curs.execute("INSERT INTO temperatura (temperatura,fecha) VALUES ((?),(?))",(temp,st))
        conn.commit()
    broker="iot.eclipse.org"

    def on_message(client, userdata, message):
        time.sleep(1)

    while(True):

            temp=bus.read_byte(address) #Recibo la temperatura desde el arduino


            if(temp>25):
                print('Alerta temperatura alta : ',temp)
                temp = bus.write_byte(address, 0)
                InsertData(temp)
                time.sleep(2)

            else:
                print(temp)
                time.sleep(1)
                led=bus.write_byte(address,1)
  

**SCRIPT DE ARDUINO** 

    #include <Wire.h>
    #include <OneWire.h>
    #include <DallasTemperature.h>

    OneWire ourWire(2);
    DallasTemperature sensors(&ourWire);

    #define SLAVE_ADDRESS 0X04
    int x=0;

    void setup(){
        pinMode(13, OUTPUT);
        Serial.begin(9600);
        Wire.begin(SLAVE_ADDRESS);
        Wire.onReceive(receiveData);
        Wire.onRequest(rpi);
        sensors.begin();
    }
    void loop(void){
      sensors.requestTemperatures();
      x=sensors.getTempCByIndex(0);
      Serial.print("envio : ");
      Serial.println(x);
      delay(1000);
      Wire.onRequest(rpi);
    }
    void receiveData(int byteCount){

        while(Wire.available()) {
             byteCount = Wire.read();
             Serial.println(byteCount);
             if( byteCount==0 ){
             digitalWrite(13,HIGH);
             }
             if( byteCount==1 ){
               digitalWrite(13,LOW);
             }        
         }
    }
    void rpi(){
      Wire.write(x); 
    }
    
## Frontend
el front en se planteo como un proyecto en entorno de desarrollo propio para su facil migracion y implementacion agil.
se planteo un modelo MVC modelo vista controlador en la cual se utiliza un script de phyton para la gestion y conmunicacion de la pagina html la cual cuenta con codigo javascript. y la base de datos sql ademas de la recepcion de datos del arduino.

### requerimientos
el proyecto esta basado en pyhton 3.8 y pip 19.3. 
sqlite3.

### pasos
1.  simplemente es necesaria descargar la carpeta flask-sqlite3-frontend-iot
2. ejecutar los siguientes comandos en la consola

**consola cmd** 

`pip install pipenv

cd ../flask-sqlite3-frontend-iot

pipenv shell`

ejecutara el script de phyton en su entorno de trabajo 1 vez y este creara las reglas y dependencias para su ejecion cuando el equipo se reinicie.

en caso de que la base de datos no se encuentre sera necesario crearla otra vez, con los siquientes comandos en consola.

   ` cd ../flask-sqlite3-frontend-iot

    sqlite3 database/Temp.db

    > .databases

    > .exit

     python

     >>>from app import db //importar el modelo de la db

     >>> db.create_all()  //crear la tabla en el archivo

    >>> exit()`

**SCRIPT DE PYTHON Frontend** 

`
from flask import Flask, render_template, request, url_for, redirect
from flask_sqlalchemy import SQLAlchemy
import datetime

app = Flask(__name__)

app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///database/Temp.db'

db = SQLAlchemy(app)

class Temp(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    temperature = db.Column(db.String(20))
    date = db.Column(db.String(20))

@app.route('/')
def home():
    while True:
        temps = Temp.query.all()
        actual = int(input("la temperatura es:"))
        return render_template('index.html', temps = temps, actual=actual)

@app.route('/create-temp', methods=['POST'])
def create():
    new_temp = Temp(content=request.form['content'], date= datetime.datetime.now())
    db.session.add(new_temp)
    db.session.commit()
    return redirect(url_for('home'))

@app.route('/done/<id>')
def done(id):
    temp = Temp.query.filter_by(id=int(id)).first()
    temp.done = not(temp.done)
    db.session.commit()
    return redirect(url_for('home'))

@app.route('/deleteall')
def delete():
    db.execute("DELETE FROM Temp")
    db.session.commit()
    return redirect(url_for('home'))

@app.route('/turnoff',methods=['POST'])
def turnoff():
    Temp.query.filter_by(id=int(id)).delete()
    db.session.commit()
    return redirect(url_for('home'))

    

if __name__ == '__main__':
    app.run(debug=True)

`

**dependencias ccs**
para el html


`
 body {
    background: #5D4157;  /* fallback for old browsers */
    background: -webkit-linear-gradient(to right, #A8CABA, #5D4157);  /* Chrome 10-25, Safari 5.1-6 */
    background: linear-gradient(to right, #A8CABA, #5D4157); /* W3C, IE 10+/ Edge, Firefox 16+, Chrome 26+, Opera 12+, 
 Safari 7+ */
    
 }

 .title {
    font-family: 'Anton', sans-serif;
 }

 .done {
    text-decoration: line-through;
    color: #cfcfcf;
 }
`
 

**pagina html con javascript**

`<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>IOT Dashboard</title>
    <!-- BOOTSTRAP 4 -->
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootswatch/4.3.1/lux/bootstrap.min.css">
    <!-- FONTS -->
    <link href="https://fonts.googleapis.com/css?family=Lobster&display=swap" rel="stylesheet">
    <!-- MAIN CSS -->
    <link rel="stylesheet" href="{{url_for('static', filename='main.css')}}">

</head>

<body>

    <main class="container p-4">
        <h1 class="display-4 text-center title mt-4">Gestor de Temperatura IOT</h1>
        <div class="row">

            <div class="col-md-9 offset-md-1 my-auto">

                <div class="card">
                    <div class="card-header">
                        <form >
                            <div class="form-group">
                                <h2>estado:</h2>
                                {% if actual < 25 %} <!-- revisar condicional -->
                                <p name="alarma">APAGADA</p>
                                {% else %}
                                <p name="alarma">ENCENDIDA</p>
                                {% endif %}
                            </div>
                            <button type="submit" class="btn btn-primary btn-block">Apagar Alarma</button>
                        </form>
                    </div>
                    <div class="card-body">

                    </div>
                    <div class="card-body">
                        <h4>Temperatura Actual</h4>
                        <p>{{actual}}</p>
                    </div>
                    <div class="card-body">
                        <h4>Registro historico de Temperatura</h4>
                        <a href="{{url_for('home')}}" class="btn btn-success btn-sm">Actualizar db</a>
                        <a href="/deleteall" class="btn btn-danger btn-sm">borrar db</a>
                        <table class="table">
                            <thead>
                                <tr>
                                    <th>#</th>
                                    <th>Temperatura</th>
                                    <th>fecha</th>
                                </tr>
                            </thead>
                            <tbody>
                                {% for temp in temps %}
                                <tr>
                                    <th>{{temp.id}}</th>
                                    <td>{{temp.temperature}}</td>
                                    <td>{{temp.date}}</td>
                                {% endfor %}
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>
    </main>
    
</body>

</html>`

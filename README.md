# 🛡️ Despliegue de Laboratorio SOC: Wazuh SIEM, MISP Threat Intelligence y VirusTotal

Guía paso a paso para implementar una arquitectura **SOC (Security Operations Center)** integrando **Wazuh** como plataforma SIEM/XDR, **MISP** para gestión de inteligencia de amenazas (CTI) mediante listas CDB y **VirusTotal** para análisis automático de integridad de archivos (FIM).

---

## 📋 Requisitos e Infraestructura

Puedes desplegar este laboratorio en **AWS EC2** o en un entorno de **virtualización local**:

| Entorno | Nodo / Rol | Sistema Operativo | Recursos Recomendados |
| :--- | :--- | :--- | :--- |
| **AWS EC2** | Wazuh Server / MISP | Ubuntu Server 24.04 LTS | Instancia `t3.large` (2 vCPU, 8 GB RAM) |
| **AWS EC2** | Agente Linux | Ubuntu Server 24.04 LTS | Instancia `t3.small` + SSD 20 GB |
| **Local (VMs)** | Wazuh Server / MISP | Ubuntu Server 24.04 LTS | 2 vCPU, 8 GB RAM, 100 GB almacenamiento |

> [!IMPORTANT]
> **Reglas de Red (Security Groups en AWS):** El grupo de seguridad del servidor **Wazuh SIEM** debe permitir todo el tráfico interno proveniente del segmento de la VPC (por defecto `172.31.0.0/16`) para la comunicación con los agentes y servicios asociados.

---

## 1. Instalación de Wazuh Server

Utilizamos el instalador automático oficial de la [documentación de Wazuh](https://documentation.wazuh.com/current/quickstart.html):

```bash
curl -sO [https://packages.wazuh.com/4.14/wazuh-install.sh](https://packages.wazuh.com/4.14/wazuh-install.sh) && sudo bash ./wazuh-install.sh -a
```

Al finalizar el despliegue, la terminal mostrará las credenciales y la URL de acceso al dashboard:

```text
INFO: --- Summary ---
INFO: You can access the web interface https://<WAZUH_DASHBOARD_IP_ADDRESS>
    User: admin
    Password: <ADMIN_PASSWORD>
INFO: Installation finished.
```

> [!NOTE]
> Guarda estas credenciales en un lugar seguro. El acceso a la interfaz web se realiza estrictamente mediante **HTTPS**.

---

## 2. Enrolamiento de Agentes

Para monitorear endpoints (por ejemplo, una instancia **Ubuntu 24.04** `t3.small` con 20 GB SSD y un equipo **Windows**):

1. Ingresa al **Wazuh Dashboard** y dirígete a la sección de despliegue de agentes (*Deploy new agent*).
2. En el campo **Assign a server address**, ingresa la **IP privada** del servidor Wazuh (ej. `172.31.47.95`).
3. Completa el sistema operativo, grupo (`default`) y nombre del agente (ej. `srv-linux01` o `linux-1`).

### Agente Linux (Ubuntu 24.04)

Copia y ejecuta en el endpoint el comando generado por la consola:

```bash
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.14.11-1_amd64.deb && sudo WAZUH_MANAGER='172.31.47.95' WAZUH_AGENT_GROUP='default' WAZUH_AGENT_NAME='linux-1' dpkg -i ./wazuh-agent_4.14.11-1_amd64.deb
```

Habilita e inicia el servicio del agente:

```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

### Agente Windows

El asistente de Wazuh generará un comando equivalente en **PowerShell**. Ejecútalo en una terminal de PowerShell con privilegios de **Administrador** e inicia el servicio `WazuhSvc`.

---

## 3. Instalación de MISP (Threat Intelligence)

Para desplegar **MISP** mediante contenedores seguimos el repositorio oficial [MISP/misp-docker](https://github.com/misp/misp-docker).

### 3.1. Instalar dependencias y clonar el proyecto

En la instancia destinada a MISP, ejecuta:

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2 git net-tools
sudo docker compose version

git clone https://github.com/MISP/misp-docker.git
cd misp-docker
```

### 3.2. Configurar variables de entorno (`BASE_URL`)

Copia la plantilla `.env` y define la URL base con la **IP pública** de tu instancia EC2 (es obligatorio utilizar `https://` para que funcionen los enlaces internos, la API y la sincronización):

```bash
sudo cp template.env .env
sudo nano .env
```

Edita la variable correspondiente:

```env
BASE_URL=https://<IP_PUBLICA_EC2>
```

### 3.3. Generar certificados X.509 y levantar contenedores

Desde la raíz del directorio `misp-docker`, crea la carpeta `ssl`, genera un certificado autofirmado y asigna los permisos requeridos por Nginx:

```bash
sudo mkdir -p ssl
sudo openssl req -x509 -nodes -newkey rsa:4096 -days 365 \
  -keyout ssl/key.pem -out ssl/cert.pem \
  -subj "/CN=<IP_PUBLICA_EC2>" \
  -addext "subjectAltName=IP:<IP_PUBLICA_EC2>"

sudo chgrp 101 ssl/key.pem
sudo chmod 640 ssl/key.pem
```

Descarga las imágenes e inicia los servicios en segundo plano:

```bash
sudo docker compose pull
sudo docker compose up -d
sudo docker ps
```

> [!NOTE]
> El primer arranque puede tardar varios minutos mientras se inicializa la base de datos. Cuando todos los contenedores aparezcan en estado `running` o `healthy`, la plataforma estará operativa.

#### Solución de problemas comunes en el arranque

Si el contenedor `misp-docker-misp-core-1` arroja error al iniciar, fuerza el `baseurl` manualmente, verifica los permisos del certificado y reinicia el proxy web:

```bash
sudo docker compose exec misp-core /var/www/MISP/app/Console/cake Admin setSetting MISP.baseurl "https://<IP_PUBLICA_EC2>"
sudo chgrp 101 ssl/key.pem
sudo chmod 640 ssl/key.pem
sudo docker compose restart misp-nginx
```

Verifica que los puertos web estén escuchando correctamente con:

```bash
sudo netstat -tnlp
```

### 3.4. Primer acceso y carga de Feeds de IoCs

1. Accede a `https://<IP_PUBLICA_EC2>` con las credenciales por defecto:
   * **Usuario:** `admin@admin.test`
   * **Contraseña:** `admin`
2. **Cambia la contraseña inmediatamente** por una clave robusta (obligatorio en el primer inicio de sesión).
3. Para importar feeds públicos de Indicadores de Compromiso (IoCs):
   * Copia el contenido del archivo oficial [defaults.json de MISP](https://github.com/MISP/MISP/blob/2.4/app/files/feed-metadata/defaults.json).
   * En MISP, ve a **Sync Actions > Import Feeds from JSON**, pega el contenido y haz clic en **Add**.
   * Habilita los feeds deseados y selecciona **Fetch and store all feed data**.
   * Puedes monitorear el progreso de descarga en **Administration > Jobs** y visualizar los eventos cargados en **Event Actions > List Events**.

---

## 4. Integración de MISP con Wazuh (Listas CDB)

Wazuh permite utilizar **listas CDB** (*Constant Database* en formato `clave:valor`) dentro de sus reglas de correlación. Exportaremos las direcciones IP maliciosas marcadas con `to_ids` en MISP hacia Wazuh para generar alertas automáticas.

### Paso 1: Crear el script de sincronización en `wazuh-server`

Crea el archivo `/usr/local/bin/misp2wazuh.sh`:

```bash
sudo nano /usr/local/bin/misp2wazuh.sh
```

Agrega el siguiente contenido (reemplazando `MISP_URL` con la IP de tu servidor MISP y `MISP_KEY` con tu *Authkey* generada en MISP):

```bash
#!/bin/bash
MISP_URL="https://<IP_SERVIDOR_MISP>"
MISP_KEY="TU_CLAVE_API_MISP"
LIST="/var/ossec/etc/lists/misp-ip"
TMP=$(mktemp)

curl -sk --fail -X POST "$MISP_URL/attributes/restSearch" \
  -H "Authorization: $MISP_KEY" -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"returnFormat":"text","type":["ip-src","ip-dst"],"to_ids":1}' \
  | sed '/^$/d; /:/ s/.*/"&"/; s/$/:misp/' | sort -u > "$TMP" || { echo "Error consultando MISP"; rm -f "$TMP"; exit 1; }

# Si MISP no devuelve resultados, evita sobrescribir la lista actual
[ -s "$TMP" ] || { echo "Respuesta vacía, no se actualiza"; rm -f "$TMP"; exit 1; }

# Reinicia el manager únicamente si hubo cambios en la lista
if ! cmp -s "$TMP" "$LIST"; then
  mv "$TMP" "$LIST"
  chown wazuh:wazuh "$LIST"; chmod 660 "$LIST"
  systemctl restart wazuh-manager
  echo "Lista actualizada: $(wc -l < "$LIST") IOC"
else
  rm -f "$TMP"; echo "Sin cambios"
fi
```

Inicializa el archivo de lista, otorga permisos de ejecución al script y ejecútalo:

```bash
sudo touch /var/ossec/etc/lists/misp-ip
sudo chown wazuh:wazuh /var/ossec/etc/lists/misp-ip
sudo chmod 700 /usr/local/bin/misp2wazuh.sh
sudo /usr/local/bin/misp2wazuh.sh
```

Verifica que el formato de salida de `/var/ossec/etc/lists/misp-ip` corresponda a `IP:misp`:

```text
84.11.146.62:misp
107.6.172.54:misp
107.6.181.116:misp
192.0.2.88:misp
203.0.113.222:misp
```

### Paso 2: Declarar la lista en `ossec.conf`

Edita `/var/ossec/etc/ossec.conf` en el **Wazuh Server** y, dentro del bloque `<ruleset>`, añade la referencia a la lista:

```xml
<ruleset>
  <!-- ... otras configuraciones ... -->
  <list>etc/lists/misp-ip</list>
</ruleset>
```

### Paso 3: Crear reglas de correlación en `local_rules.xml`

Edita `/var/ossec/etc/rules/local_rules.xml` y agrega las reglas para detectar intentos de autenticación fallidos o alertas de Suricata procedentes de una IP registrada en MISP:

```xml
<group name="misp,">
  <rule id="100630" level="12">
    <if_group>authentication_failed</if_group>
    <list field="srcip" lookup="address_match_key">etc/lists/misp-ip</list>
    <description>IOC de MISP: intento de autenticación desde $(srcip)</description>
  </rule>

  <rule id="100631" level="12">
    <if_sid>86601</if_sid>
    <list field="src_ip" lookup="address_match_key">etc/lists/misp-ip</list>
    <description>IOC de MISP detectado por Suricata: $(src_ip)</description>
  </rule>
</group>
```

### Paso 4: Reiniciar Wazuh Manager y probar detección

Aplica los cambios reiniciando el servicio:

```bash
sudo systemctl restart wazuh-manager
```

Desde un agente enrolado, simula un intento de acceso SSH desde una de las IPs presentes en tu lista `misp-ip` (por ejemplo, `84.11.146.62`):

```bash
logger -t sshd -p auth.warning "Failed password for invalid user test from 84.11.146.62 port 4444 ssh2"
```

En el dashboard de Wazuh debería dispararse la alerta de nivel 12:
> `IOC de MISP: intento de autenticación desde 84.11.146.62`

---

## 5. Integración con VirusTotal (FIM)

Wazuh dispone de una integración nativa con **VirusTotal**: cada vez que el módulo de monitoreo de integridad de archivos (**FIM / Syscheck**) detecta un archivo nuevo o modificado, el servidor consulta su hash automáticamente contra la API de VirusTotal.

> [!TIP]
> Puedes obtener una **API Key gratuita** registrándote en [virustotal.com](https://www.virustotal.com/). La cuota pública permite 4 consultas por minuto y 500 diarias, suficiente para entornos de laboratorio.

### Paso 1: Habilitar monitoreo FIM en tiempo real en el agente

En el agente Linux (`srv-linux01`), edita `/var/ossec/etc/ossec.conf` y dentro de la sección `<syscheck>` agrega el directorio a supervisar (por ejemplo, `/root`):

```xml
<syscheck>
  <!-- ... otras configuraciones ... -->
  <directories realtime="yes">/root</directories>
</syscheck>
```

Reinicia el agente para aplicar el cambio:

```bash
sudo systemctl restart wazuh-agent
```

### Paso 2: Configurar la integración en `wazuh-server`

En el **Wazuh Server**, edita `/var/ossec/etc/ossec.conf` y añade el siguiente bloque dentro de `<ossec_config>`:

```xml
<integration>
  <name>virustotal</name>
  <api_key>TU_API_KEY_VIRUSTOTAL</api_key>
  <group>syscheck</group>
  <alert_format>json</alert_format>
</integration>
```

Reinicia el gestor de Wazuh:

```bash
sudo systemctl restart wazuh-manager
```

### Paso 3: Prueba de detección con archivo EICAR

El archivo **EICAR** es un estándar inofensivo utilizado para validar motores antimalware. Descárgalo en el directorio monitoreado del agente (`srv-linux01`):

```bash
sudo curl -Lo /root/eicar.com [https://secure.eicar.org/eicar.com](https://secure.eicar.org/eicar.com)
```

En el **Wazuh Dashboard**, filtra por `rule.groups: virustotal`. Observarás una alerta con el enlace al reporte de VirusTotal y el conteo de motores que marcaron el archivo como malicioso:

```text
VirusTotal: Alert - /root/eicar.com - 64 engines detected this file
```

Una vez verificada la alerta, elimina el archivo de prueba:

```bash
sudo rm -f /root/eicar.com
```

> [!NOTE]
> **Respuesta Activa (Opcional):** Para configurar la eliminación automática de archivos maliciosos detectados por VirusTotal, sigue la [guía oficial de Active Response de Wazuh](https://documentation.wazuh.com/current/proof-of-concept-guide/detect-remove-malware-virustotal.html).

---

## 6. Próximos Pasos (Roadmap)

- [ ] **Despliegue de Shuffle SOAR:** Instalación mediante Docker y conexión con los webhooks de Wazuh para automatizar flujos de respuesta ante incidentes.

# Aigues Les Lloses — v8.0

Aplicación web para la gestión de consumos de agua, facturación y lectura
de sensores IoT vía MQTT — ahora con soporte para **múltiples fabricantes
de sensores a la vez**, gestionable desde la propia interfaz.

---

## Novedades v8.0 respecto a v7

**Antes (v7):** solo se podía configurar un broker + un topic MQTT fijo
(pensado únicamente para Dragino CPL03-NB). Añadir un fabricante nuevo
requería tocar el código del listener.

**Ahora (v8):** Configuración → Sesión técnica → **🧩 Tipos de sensor**
te deja añadir, editar y eliminar tipos de sensor directamente desde la
web, cada uno con:

- Un **nombre** (ej. "Dragino CPL03-NB", "Adeunis Pulse NB-IoT")
- Su propio **topic MQTT** (ej. `dragino/cpl/#`, `adeunis/pulse/#`)
- El **nombre del campo JSON** que identifica al sensor (ej. `IMEI`, o
  varios separados por coma si el fabricante usa nombres distintos)
- El **nombre del campo JSON** con el valor acumulado de pulsos (ej.
  `count_time1`, o varios separados por coma)

El listener MQTT se suscribe automáticamente a **todos los topics activos**
y, para cada mensaje que llega, detecta solo por el topic a qué tipo de
sensor pertenece, y usa el mapeo de campos correspondiente para leerlo.

**Añadir un fabricante nuevo mañana ya no requiere tocar código** — solo
rellenar un formulario en Configuración → Tipos de sensor.

Al actualizar desde v7, la app migra automáticamente el topic Dragino que
ya tuvieras configurado en una fila "Dragino CPL03-NB" — no hay que
volver a configurarlo a mano, ni se pierde nada de lo ya funcionando.

También se puede asignar (opcionalmente) qué tipo de sensor tiene cada
fila de la tabla de sensores, para verlo reflejado en la columna
"Fabricante" — esto es solo informativo, la detección real del fabricante
al recibir un mensaje MQTT se hace siempre por el topic, no por este campo.

---

## Cómo añadir un fabricante nuevo (ej. Adeunis)

1. Ve a **Configuración → Sesión técnica → 🧩 Tipos de sensor → Añadir tipo de sensor nuevo**
2. Rellena:
   - Nombre: `Adeunis Pulse NB-IoT`
   - Topic MQTT: `adeunis/pulse/#`
   - Campo ID sensor: el nombre exacto del campo del JSON que trae Adeunis
     (revisa un mensaje real capturado con `mosquitto_sub -v` para confirmarlo,
     por ejemplo podría ser `IMEI` o `deviceId`)
   - Campo de pulsos: el nombre del campo con el valor acumulado
     (por ejemplo `A1_index`)
3. Guarda — la app se reconecta sola al broker y empieza a escuchar
   también ese topic nuevo, sin reiniciar el servicio
4. Da de alta cada sensor Adeunis físico en **Añadir sensor**, igual que
   ya haces con los Dragino, indicando su ID (el valor real del campo
   configurado como "Campo ID sensor") y el vecino correspondiente

Si más adelante llega un tercer fabricante, se repite el mismo proceso:
una fila nueva en "Tipos de sensor", sin tocar nada de código ni reiniciar
el servicio manualmente.

---

## Contenido del paquete

```
lloses_app_v8.py        → Aplicación principal Streamlit v8.0
requirements.txt        → Dependencias Python
lloses.service           → Servicio systemd para arranque automático
nginx_lloses.conf        → Configuración Nginx (proxy inverso)
README.md                → Este archivo
```

---

## Requisitos del servidor

- Ubuntu 22.04 / 24.04 / 26.04
- Python 3.10 o superior
- Nginx (opcional, recomendado para producción)
- Broker Mosquitto activo (mismo broker para todos los fabricantes)

---

## Actualización desde v7 (servidor ya configurado)

Solo hay que reemplazar el archivo de la app y reiniciar el servicio.
La base de datos existente es completamente compatible — no hay que
borrar ni tocar `lloses.db`. La migración de la tabla de tipos de sensor
(incluyendo el topic Dragino que ya tenías) se hace sola al arrancar.

```bash
# 1. Backup de seguridad (por si acaso, antes de tocar nada)
cp /opt/lloses/lloses.db /opt/lloses/lloses_backup_$(date +%Y%m%d).db

# 2. Parar el servicio
sudo systemctl stop lloses

# 3. Desde tu Mac, subir el archivo nuevo
scp lloses_app_v8.py ubuntu@51.38.222.29:/opt/lloses/

# 4. Actualizar lloses.service para que apunte a lloses_app_v8.py
#    (edita la línea ExecStart si el nombre de archivo ha cambiado)
sudo nano /etc/systemd/system/lloses.service
sudo systemctl daemon-reload

# 5. Arrancar de nuevo
sudo systemctl start lloses
sudo systemctl status lloses
```

Verifica en los logs que arranca sin errores:
```bash
journalctl -u lloses -f
```

Y confirma en la interfaz (Configuración → Sesión técnica → Tipos de
sensor) que aparece la fila "Dragino CPL03-NB" con el topic que ya
tenías configurado — eso confirma que la migración ha ido bien.

---

## Instalación desde cero en el servidor OVH

### 1. Conectarse al servidor

```bash
ssh ubuntu@51.38.222.29
```

### 2. Instalar dependencias del sistema

```bash
sudo apt update
sudo apt install -y python3-pip python3-venv nginx
```

### 3. Crear directorio y subir archivos

```bash
sudo mkdir -p /opt/lloses
sudo chown ubuntu:ubuntu /opt/lloses
```

Desde tu Mac:

```bash
scp lloses_app_v8.py requirements.txt ubuntu@51.38.222.29:/opt/lloses/
```

### 4. Crear entorno virtual e instalar dependencias

```bash
cd /opt/lloses
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 5. Crear directorio de datos

```bash
mkdir -p /opt/lloses/data/facturas
```

### 6. Probar que arranca

```bash
cd /opt/lloses
source venv/bin/activate
streamlit run lloses_app_v8.py
```

Abre en el navegador: `http://51.38.222.29:8501`

---

## Configurar arranque automático (systemd)

```bash
sudo cp lloses.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable lloses
sudo systemctl start lloses
sudo systemctl status lloses
```

Comandos útiles:

```bash
sudo systemctl restart lloses   # Reiniciar la app
sudo systemctl stop lloses      # Parar la app
journalctl -u lloses -f         # Ver logs en tiempo real
```

---

## Configurar Nginx (proxy inverso — puerto 80)

```bash
sudo cp nginx_lloses.conf /etc/nginx/sites-available/lloses
sudo ln -s /etc/nginx/sites-available/lloses /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

---

## Primer acceso

**Usuario admin por defecto:**
- Usuario: `admin`
- Contraseña: `admin123`

> ⚠️ Cambiar la contraseña inmediatamente tras el primer acceso en Configuración → Usuarios.

**Contraseña de sesión técnica** (para Tipos de sensor, sensores, diagnóstico BD):
- `BoosterMindtech`

---

## Configuración de conexión MQTT (broker compartido)

Admin → **Configuración → Sesión técnica → 🔌 Configuración MQTT**:

| Campo | Valor |
|-------|-------|
| Broker MQTT | `51.38.222.29` |
| Puerto | `1883` |
| Usuario MQTT | `miusuario` |
| Contraseña MQTT | `12345` |
| MQTT activo | ✅ Activar |

Este broker es compartido por todos los fabricantes — los topics
concretos de cada uno se configuran en la sección de Tipos de sensor.

---

## Añadir un sensor físico

Admin → **Configuración → Sesión técnica → Añadir sensor**:

| Campo | Valor |
|-------|-------|
| ID Sensor | Identificador del dispositivo (IMEI para Dragino, o el campo equivalente de otros fabricantes) |
| Vecino | Seleccionar el vecino al que pertenece |
| Pulsos/m³ | Factor de conversión del contador (normalmente `100`) |
| Fabricante/tipo de sensor | (opcional) Solo informativo, para verlo en la tabla |

### Editar un sensor existente

Admin → **Configuración → Sesión técnica → Editar sensor** → selecciona
el sensor → cambia vecino, pulsos/m³ o fabricante → Guardar.

---

## Panel de diagnóstico (sección técnica)

Muestra en tiempo real:
- Número de vecinos registrados
- Sensores activos / total
- Consumos registrados con m³ > 0
- Último mensaje MQTT recibido
- Alertas: sensores sin vecino, vecinos sin sensor

---

## Editar o eliminar lecturas incorrectas

Admin → **Configuración → Sesión técnica → Editar o eliminar lecturas de consumo**:

1. Selecciona el vecino y el año
2. Verás todos los registros del mes con el valor en m³ y la fuente (mqtt / manual / manual_edit)
3. Selecciona el mes a corregir
4. Introduce el nuevo valor y haz clic en **Guardar cambio**
5. O haz clic en **Eliminar lectura** para borrar ese registro completamente

---

## Cómo funciona la lectura MQTT (v8, multi-fabricante)

Cada tipo de sensor configurado define su propio topic y sus propios
nombres de campo JSON. Ejemplo para Dragino CPL03-NB:

```json
{
  "IMEI": "868927086817264",
  "count_time1": 9,
  "count_time2": 0,
  "count_time3": 64,
  "battery": 3.55,
  "signal": 22,
  "time": "2026/06/01 09:02:13"
}
```

Con la configuración `campo_id=IMEI` y `campo_pulsos=count_time1`, la app
sabe que el identificador del sensor está en `IMEI` y el valor acumulado
de pulsos en `count_time1`, y aplica la misma lógica acumulativa de
siempre (diferencia con la lectura anterior, sumada al consumo del mes).

Para un fabricante nuevo con otro formato, por ejemplo:

```json
{
  "deviceId": "A1B2C3D4",
  "A1_index": 452
}
```

Bastaría con configurar `campo_id=deviceId` y `campo_pulsos=A1_index` en
su fila de "Tipos de sensor" — el resto de la lógica (acumulación,
consumo mensual, facturación) es exactamente la misma para todos los
fabricantes, sin duplicar código.

---

## Factores de conversión de contadores de agua

| Modelo contador | Pulsos/m³ |
|-----------------|-----------|
| Sensus 620 | 100 |
| Elster V100 | 100 |
| Itron Flostar M | 10 |
| Zenner MTKD-N | 100 |
| Maddalena CD-RF | 100 |

> Consultar la ficha técnica del contador si no está en la lista. El más habitual en España es **100 pulsos/m³**.

---

## Verificar que Mosquitto está activo

```bash
sudo systemctl status mosquitto
sudo tail -f /var/log/mosquitto/mosquitto.log
```

Si está caído:

```bash
sudo systemctl start mosquitto
sudo systemctl enable mosquitto
```

---

## Backup de la base de datos

Desde la interfaz web: Admin → **Configuración → Backup base de datos**.

Por línea de comandos:

```bash
cp /opt/lloses/lloses.db /opt/lloses/lloses_backup_$(date +%Y%m%d).db
```

---

## Solución de problemas

| Problema | Solución |
|----------|----------|
| La app no arranca | `journalctl -u lloses -f` para ver el error |
| No llegan datos de un fabricante nuevo | Verificar que su topic está activo en «Tipos de sensor» y que el nombre del campo ID/pulsos coincide exactamente con el JSON real (usa `mosquitto_sub -v` para comprobarlo) |
| No llegan datos del sensor (general) | Verificar MQTT activo en la app y que el sensor_id coincide con el campo ID configurado |
| Error autenticación MQTT | Verificar usuario/contraseña en config MQTT de la app |
| Sensor sin vecino en tabla | Usar Editar sensor para asignar vecino |
| Lectura incorrecta en consumos | Sesión técnica → Editar lecturas incorrectas |
| Base de datos bloqueada | `sudo systemctl restart lloses` |
| Puerto 8501 no accesible | `sudo ufw allow 8501` |

---

## Sensor Dragino CPL03-NB — Referencia rápida de comandos AT

| Comando | Valor |
|---------|-------|
| `AT+APN=iot.1nce.net` | APN de la SIM 1NCE |
| `AT+SERVADDR=51.38.222.29,1883` | Broker Mosquitto OVH |
| `AT+UNAME=miusuario` | Usuario MQTT |
| `AT+PWD=12345` | Contraseña MQTT |
| `AT+PUBTOPIC=dragino/cpl/IMEI` | Topic publicación |
| `AT+SUBTOPIC=dragino/cpl/down/IMEI` | Topic downlink |
| `AT+TDC=900` | Envío cada 15 min (pruebas) |
| `AT+TDC=3600` | Envío cada 1 hora (producción) |
| `AT+COUNTMOD=0` | Contador acumulativo |
| `AT+PRO=3,5` | MQTT + JSON |
| `AT+UNAME=?` | Consultar usuario guardado |
| `AT+PWD=?` | Consultar contraseña guardada |
| `ATZ` | Reiniciar sensor |
| `AT+FDR` | Restaurar fábrica |

Para enviar comandos remotamente al sensor:

```bash
mosquitto_pub -h 51.38.222.29 -p 1883 -u miusuario -P 12345 \
  -t "dragino/cpl/down/868927086817264" -m "AT+TDC=3600"
```

---

*Aigues Les Lloses v8.0 — 2026*

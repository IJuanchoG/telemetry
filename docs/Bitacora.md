# Bitácora Experimento - Observabilidad y Monitoreo

**Nombre del estudiante:** _____________________________  
---

## Tabla de Contenidos
- [Etapa 1: Preparación del Ambiente](#etapa-1-preparación-del-ambiente)
- [Etapa 2: Métricas Iniciales](#etapa-2-métricas-iniciales)
- [Etapa 2.1: Dashboard Base en Grafana](#etapa-21-dashboard-base-en-grafana)
- [Etapa 2.2: Propuesta de Métrica Personalizada](#etapa-22-propuesta-de-métrica-personalizada)
- [Etapa 3: Experimentación y Análisis del Sistema](#etapa-3-experimentación-y-análisis-del-sistema)

---

## Etapa 1: Preparación del Ambiente

### 1.1. Información de la instancia EC2
Todo bastante claro, es una guía clara sobre como levantar una instancia sin entrar en detalle de roles IAM, tipos de imágenes, ni grupos de seguridad
### 1.2. Verificación del despliegue
Tuve ciertos problemas con errores tontos, creo es importante los estudiantes si no están preparados a nivel técnico ejecuten los comandos uno por uno, para identificar errores.
**¿La aplicación se desplegó correctamente?** 

- [X] Sí
- [ ] No

**Captura de pantalla de la aplicación funcionando:**
> _![alt text](image.png)_
> _[Link Servicio](http://ec2-98-93-49-125.compute-1.amazonaws.com/api/)_

### 1.3. Observaciones y problemas encontrados

```
Error de ejecuciones tontos de permisos, archivos mal dirigidos, copia desde s3 a instancia
la solución fue agregar el --recursive al final del comando para que tome los objetos dentro del s3 y no la carpeta

sh-5.2$ sudo mkdir -p /usr/telemetry_lab && cd /usr/telemetry_lab && sudo aws s3 cp s3://eci-source-code-bucket-mr/juan.garcia-ga-code/ .
download failed: s3://eci-source-code-bucket-mr/juan.garcia-ga-code/ to ./ [Errno 20] Not a directory: '/usr/telemetry_lab/.bcA2Fc9c' -> '/usr/telemetry_lab/'

 sudo mkdir -p /usr/telemetry_lab && cd /usr/telemetry_lab && sudo aws s3 cp s3://eci-source-code-bucket-mr/juan.garcia-ga-code/ . --recursive
```

---

## Etapa 2: Métricas Iniciales

### 2.0.1. Generación de tráfico

**Endpoints probados:**

- [X] `GET /api/`
- [X] `POST /api/shorten`
- [X] `GET /api/{shortCode}`
- [X] `GET /api/urls`


### 2.0.2. Análisis de dos métricas relevantes

#### Métrica 1

**Nombre de la métrica:**  
```
jvm_gc_memory_promoted_bytes_total
```

**Tipo de métrica:** 
- [X] Counter
- [ ] Gauge 
- [ ] Histogram 
- [ ] Summary

**Descripción de qué información aporta:**
```
Describe la memoria recolectada por el Garbaje Collector lo cual ayuda a saber cuánta memoria se libera entre las peticiones


```

**Relación con otras métricas (si aplica):**
```
Ejemplo: Un aumento en peticiones HTTP podría influir en el uso de CPU
Un aumento en peticiones puede cargar el garbage collector y un consumo alto del CPU puede evitar que el GC funcione correctamente y se bloquee

```

**¿En que escenarios puede ayudar esta métrica?**
```

Si se identifican errores de memoria, de heap_size y relacionados a máximos de ejecución que no se esperaban en la aplicación

```

**¿Qué etiquetas (labels) se utilizan para agrupar los datos?**
```
Ejemplo: uri, method, status, instance, job, etc.
# TYPE


```

---

#### Métrica 2

**Nombre de la métrica:**  
```
process_cpu_usage 
```

**Tipo de métrica:** 
- [ ] Counter
- [X] Gauge 
- [ ] Histogram 
- [ ] Summary

**Descripción de qué información aporta:**
```

Uso reciente del CPU

```

**Relación con otras métricas (si aplica):**
```
Un aumento en peticiones HTTP podría influir en el uso de CPU


```

**¿En que escenarios puede ayudar esta métrica?**
```
Si hay picos en el consumo de CPU, un alto flujo de peticiones y la aplicación deja de responder de manera correcta


```

**¿Qué etiquetas (labels) se utilizan para agrupar los datos?**
```
Ejemplo: uri, method, status, instance, job, etc.

# TYPE

```

---

## Etapa 2.1: Dashboard Base en Grafana


### 2.1.1. Evidencia: Dashboard Base en Grafana con los 4 paneles iniciales

**Captura de pantalla del dashboard:**

> _[Inserta aquí la imagen del dashboard con los 4 paneles]_

### 2.1.2. Visualizaciónes Adicionales (Con las metricas actuales)

#### Visualización Adicional 1

**Propósito:**
```
¿Qué quieres analizar o mostrar? Menciona qué métrica(s) vas a mostrar


```

**Título del panel:**
```
Tasa de http_server_requests_seconds_sum
```

**Consulta (PromQL o LogQL):**
```
sum by (uri) (rate(http_server_requests_seconds_sum[1m]))

```

**Tipo de visualización:** 
- [X] Time series
- [ ] Gauge
- [ ] Bar chart
- [ ] Stat
- [ ] Logs
- [ ] Otro: _____

**Ajustes aplicados (colores, unidades, etc.):**
```
Ninguno

```

**Captura de pantalla:**

> _![alt text](image-1.png)_

**Análisis (2-3 frases):**
```
¿Qué conclusiones o patrones observas?

Es necesario revisar a más detalle cada log para saber cada cuánto pasa el recoelctor d basura

```

---

#### Visualización Adicional 2

**Propósito:**
```
¿Qué quieres analizar o mostrar? Menciona qué métrica(s) vas a mostrar
Quise agregar el urlsCreatedCounter como counter y un url_shortener_urls_stored como Gauge, ninguno está apareciendo, pero parece ser tema de que el ambiente no volvió a subirse correctamente


```

**Título del panel:**
```
era Contador de Urls Creadas
```

**Consulta (PromQL o LogQL):**
```
Consejo: Si usaste la interfaz de Grafana para crear el panel, puedes copiar la consulta que se muestra en la caja de texto de la seccion Code.
Era dummyCounter
sum by (uri) (rate(url_shortener_urls_stored[1m]))
![alt text](image-2.png)

```

**Tipo de visualización:** 
- [X] Time series
- [X] Gauge
- [ ] Bar chart
- [ ] Stat
- [ ] Logs
- [ ] Otro: _____

**Ajustes aplicados (colores, unidades, etc.):**
```
Ninguno

```

**Captura de pantalla:**
> _![alt text](image-3.png)_
> _[Inserta aquí la imagen del panel]_

**Análisis (2-3 frases):**
```
¿Qué conclusiones o patrones observas?



```

---

### 2.1.3. Análisis final del dashboard


**¿Qué indicadores te parecerían útiles para detectar fallos antes de que afecten a los usuarios?**
```



```

**¿Qué otros datos te gustaría visualizar si tuvieras más información disponible?**
```



```

---

## Etapa 2.2: Propuesta de Métrica Personalizada


### 2.2.1. Análisis y propuesta de la métrica propia (en Java)

**1. Nombre de la métrica:**
```
Ejemplo: url_shortener_urls_created_total

```

**2. Tipo de métrica:**
- [ ] Counter
- [ ] Gauge

**3. ¿Qué comportamiento mide?**
```



```

**4. ¿Por qué es relevante para el sistema?**
```



```

**5. ¿En qué punto del servicio tendría sentido capturarla?**
```
Ejemplo: Durante la creación de URLs, durante los accesos, etc.


```

---

### 2.2.2. Implementación de la métrica


**Captura del endpoint `/actuator/prometheus` mostrando la nueva métrica:**

> _[Inserta aquí la imagen del endpoint mostrando tu métrica]_

---

### 2.2.3. Visualización en Grafana

**1. ¿Qué tipo de panel usaste en Grafana?**

- [ ] Time series  
- [ ] Gauge  
- [ ] Stat  
- [ ] Bar chart  
- [ ] Otro: _____

**2. ¿Qué consulta PromQL vas a utilizar?**
```promql



```

**3. ¿Qué información esperas ver en ese panel?**
```
Provee una interpretación en palabras con el propósito de la visualización. Que te interesa ver en el panel?



```

---

### 2.2.4. Panel creado en Grafana

**Captura de pantalla del panel en Grafana:**

> _[Inserta aquí la imagen del panel mostrando la métrica visualizada]_

---

## Etapa 3: Experimentación y Análisis del Sistema

### 3.1. Detección de anomalías y puntos de interés

**1. Como describirias la anomalía?**

```


```

**2. Que paneles te ayudaron a identificarlo?**

``` 


```

**3. Cual podria ser la causa de la anomalía?**

``` 


```

**Captura de pantalla del dashboard mostrando la anomalía:**

> _[Inserta aquí la imagen]_

---

### 3.2. Intento de corrección de anomalías


#### 3.2.1. Modificación del código

**Endpoint o funcionalidad afectada:**
```

```

**Descripción del ajuste realizado:**
```
Ejemplo: Mejorar validaciones, ajustar lógica interna, refactorizar, etc.




```

#### 3.2.2. Resultados después del despliegue

**¿El ajuste surtió efecto?**
- [ ] Sí 
- [ ] No 
- [ ] Parcialmente


**Captura de pantalla del dashboard después del ajuste:**

> _[Inserta aquí la imagen del estado del dashboard posterior al ajuste]_

**Análisis del impacto:**
```
¿La latencia cambió? ¿Los errores disminuyeron? ¿Los logs muestran un comportamiento más estable?




```

---

### 5.7. Reflexión final

**¿Qué panel te resultó más útil para detectar problemas?**
```



```

**¿Qué métrica aporta mayor valor para monitorear un sistema real?**
```



```

**¿Qué agregarías o mejorarías en tu dashboard?**
```

![alt text](image-4.png)


```

**Fin de la bitácora**

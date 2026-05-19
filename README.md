# Proyecto-bases-de-datos-distribuidas
## PLANTEAMIENTO DEL PROBLEMA

Realizar una base de datos para gestionar los equipos en base a scores.

Para ello se necesitan los cumplir los siguientes requisitos:
 * Cada equipo se integra por 3 personas
 * Cada equipo tiene un coach
 * Es opcional tener un co-coach
 * Es opcional tener un suplente 
 * De los participantes se tiene que registrar: nombre completo, correo, fecha de inicio de estudios, fecha de termino de estudios, edad.
 * Las fechas de los torneos se clasifican de la siguiente forma: Es una fecha de prueba, tres fechas clasificatorias y una fecha de repechaje.
 * De los problemas hay que guardar el nombre, descripcion y teoria del problema, adicional hay que guardar la posición y el puntaje.

## 1. Modelo Entidad-Relación (Lógica)

<img width="895" height="444" alt="image" src="https://github.com/user-attachments/assets/09aa2b3d-696b-4c5f-b31f-fd1720f05e26" />

## 2. Scripts para crear base de datos

```sql
-- Crear base de datos
CREATE DATABASE icpc;

-- Crear tablas
CREATE TABLE Equipo (
    id_equipo INT AUTO_INCREMENT PRIMARY KEY,
    Nombre VARCHAR(50) NOT NULL
);

CREATE TABLE Fechas (
    id_fecha INT AUTO_INCREMENT PRIMARY KEY,
    Fecha DATE NOT NULL,
    Tipo_ronda VARCHAR(50)
);


CREATE TABLE Participantes (
    id_participantes INT AUTO_INCREMENT PRIMARY KEY,
    Nombre VARCHAR(50) NOT NULL,
    Correo VARCHAR(50),
    Fecha_inicio DATE,
    Fecha_fin DATE,
    Edad INT,
    Rol VARCHAR(50),
    id_equipo INT,
    CONSTRAINT fk_equipo_part FOREIGN KEY (id_equipo) REFERENCES Equipo(id_equipo)
);

CREATE TABLE Problemas (
    id_problema INT AUTO_INCREMENT PRIMARY KEY,
    Nombre VARCHAR(50),
    Descripcion TEXT,
    Teoria TEXT,
    id_fecha INT,
    CONSTRAINT fk_fecha_prob FOREIGN KEY (id_fecha) REFERENCES Fechas(id_fecha)
);

CREATE TABLE Ranking (
    id_ranking INT AUTO_INCREMENT PRIMARY KEY,
    Posicion INT,
    Puntaje DECIMAL(10,2),
    id_fecha INT,
    id_equipo INT,
    CONSTRAINT fk_fecha_rank FOREIGN KEY (id_fecha) REFERENCES Fechas(id_fecha),
    CONSTRAINT fk_equipo_rank FOREIGN KEY (id_equipo) REFERENCES Equipo(id_equipo)
);

```
## 3. Scripts para poblar la base de datos

```sql

-- 1. Insertar Equipos
INSERT INTO Equipo (Nombre) VALUES
('Alpha Tech'),
('Beta Coders');

-- Insertar datos en la tabla Fechas
INSERT INTO Fechas (Fecha, Tipo_ronda) 
VALUES
('2026-05-10', 'Prueba'),
('2026-06-15', 'Clasificatoria'),
('2026-07-23', 'Repechaje');

-- Insertar Participantes
INSERT INTO Participantes (Nombre, Correo, Fecha_inicio, Fecha_fin, Edad, Rol, id_equipo)
VALUES 
('Julian Garcia', 'julian.g@example.com', '2024-01-10', NULL, 20, 'Concursante', 1),
('Fernanda Islas', 'fer.islas@example.com', '2024-01-10', NULL, 21, 'Concursante', 1),
('Ricardo Slim', 'r.slim@example.com', '2024-01-11', NULL, 19, 'Concursante', 1),
('Roberto Mendoza', 'mendoza.coach@example.com', NULL, NULL, 45, 'Coach', 1),
('Elena Torres', 'e.torres@example.com', NULL, NULL, 38, 'Cocoach', 1),
('Mario Duarte', 'm.duarte@example.com', '2024-01-15', NULL, 20, 'Suplente', 1),

('Sofia Valenzuela', 'sofia.v@example.com', '2024-01-12', NULL, 22, 'Concursante', 2),
('Alberto Cano', 'a.cano@example.com', '2024-01-12', NULL, 23, 'Concursante', 2),
('Lucia Mendez', 'lucia.m@example.com', '2024-01-13', NULL, 21, 'Concursante', 2),
('Mtro. Saul Mendez', 'saul.m@example.com', NULL , NULL, 50, 'Coach', 2),
('Kevin Ortega', 'k.ortega@example.com', '2024-01-20', NULL, 19, 'Suplente', 2);

-- Insertar Problemas
INSERT INTO Problemas (Nombre, Descripcion, Teoria, id_fecha)
VALUES 
('Suma de Subarreglos', 'Encontrar la suma maxima de un subarreglo contiguo.', 'Algoritmos Voraces', 1),
('Validacion de Parentesis', 'Verificar si una cadena de parentesis esta balanceada.', 'Estructuras de Datos (Pilas)', 1),
('FizzBuzz Enterprise', 'Implementar una logica de divisibilidad con salida en XML.', 'Logica de Programacion', 1),
('Laberinto Inteligente', 'Encontrar la salida de un laberinto dado en una matriz.', 'Busqueda en Profundidad (DFS)', 1),
('Compresion de Datos', 'Implementar un algoritmo basico de Run-Length Encoding.', 'Manejo de Strings', 1),
('Frecuencia de Palabras', 'Contar palabras unicas en un texto de 1 millon de lineas.', 'Tablas Hash', 1),

('Ruta Optima de Entrega', 'Calcular la ruta mas corta visitando 5 puntos clave.', 'Algoritmo de Dijkstra', 2),
('Simulador de Inventario', 'Gestionar entradas y salidas con concurrencia.', 'Sistemas Transaccionales', 2),

('Cifrado de Mensajes', 'Romper un codigo basado en cifrado Cesar avanzado.', 'Criptografia Basica', 3),
('Optimizacion de Red', 'Maximizar el flujo de datos en una red con nodos limitados.', 'Teoria de Flujo Maximo', 3);

-- Ranking (Puntuaciones)
INSERT INTO Ranking (Posicion, Puntaje, id_fecha, id_equipo)
VALUES 
(1, 95.50, 1, 1),
(2, 50, 1, 2),
(1, 88.25, 2, 1),
(2, 85, 2, 2),
(1, 92.00, 3, 2),
(2, 37.8, 3, 1);

```

## REPLICACIÓN DE LA BASE DE DATOS: ARQUITECTURA MAESTRO-MAESTRO-ESCLAVO

REQUISITOS:

Mysql version 8.0.12.0

Tailscale version 1.96.3

Tres computadoras: 

   *Dos actuaran como Maestro que podran hacer modificaciones a la base de datos.  
   *La tercera sera el Esclavo donde solo se visualiza la información.

Conexión a la misma red mediante la herramienta tailscale

Identificar las Direcciones IP:
    
    Maestro 1: 100.126.146.72
    Maestro 2: 100.97.224.17
    Esclavo: 100.65.209.58 
    
Desactivar firewall

## Configuración para maestro 1

Paso 1: Abrir el archivo de configuración de mysql my.init

       C:\ProgramData\MySQL\MySQL Server 8.0\my.ini

Añadir al final del archivo lo siguiente:

```sql
#Identificacion única del servidor
server-id = 1

#Habilitar el registro binario para la replicacion
log_bin = mysql-bin
binlog_format = ROW

#Permitir que este esclavo registre en su propio binlog los cambios que recibe del otro maestro
log_slave_updates = ON

#Evitar conflictos de llaves primarias auto-incrementables
auto_increment_increment = 2
auto_increment_offset = 1

#Enlazar MySQL a la interfaz de Tailscale
bind-address = 0.0.0.0

```
Paso 2: Reinicia el servicio de MySQL

Paso 3: Crear usuario de replicación

Crear usuario en cada servidor con permisos específicos para que el otro nodo pueda conectarse a leer los registros de transacciones (binlogs).

Abrir la consola de mysql y ejecuta el siguiente codigo:

```sql
CREATE USER 'replica_user'@'100.97.224.17' IDENTIFIED WITH mysql_native_password BY '123456';
GRANT REPLICATION SLAVE ON *.* TO 'replica_user'@'100.97.224.17';
FLUSH PRIVILEGES;
```
Paso 4: Obtener las coordenadas del Binlog

Para enlazar los servidores de forma exacta, necesitamos saber en qué posición del archivo binario está cada uno antes de empezar a replicar.

En la consola de mysql hay que ejecutar:

```sql
SHOW MASTER STATUS;
```
Hay que guardar los valores que nos proporcione ya que despues los vamos a utilizar.

| File             | Position | Binlog_Do_DB | Binlog_Ignore_DB | Executed_Gtid_Set |
|------------------|----------|--------------|------------------|-------------------|
| mysql-bin.000005 |     1644 |              |                  |                   |

Paso 5: Configurar los enlaces de replicación

El maestro 1 debe apuntar al maestro 2 para ello se usan los datos de File y Position del maestro 2:
```sql
CHANGE REPLICATION SOURCE TO
    SOURCE_HOST='100.07.224.17',
    SOURCE_USER='replica_user',
    SOURCE_PASSWORD='123456',
    SOURCE_LOG_FILE='mysql-bin.000002',
    SOURCE_LOG_POS=1204;
```
Con el siguiente comando iniciamos la replica

```sql
START SLAVE;
```

Paso 6: Verificar el estado de la replicación

Se ejecuta el siguiente comando para validar que el canal de comunicación esté activo y saludable:

```sql
SHOW SLAVE STATUS \G;
```

Nos arrojara el siguiente resultado, para corroborar que la conexión ha sido exitosa Slave_IO_Running y Slave_SQL_Running deben decir Yes
```sql

*************************** 1. row ***************************
               Slave_IO_State: Connecting to master
                  Master_Host: 100.126.146.72
                  Master_User: replica_user
                  Master_Port: 3306
                Connect_Retry: 60
              Master_Log_File: mysql-bin.000002
          Read_Master_Log_Pos: 1644
               Relay_Log_File: DESKTOP-16e6rdf-relay-bin.000002
                Relay_Log_Pos: 1204
        Relay_Master_Log_File: mysql-bin.000002
             Slave_IO_Running: Yes
            Slave_SQL_Running: Yes
            ........................
```


## Configuración para maestro 2

Paso 1: Abrir el archivo de my.init

       C:\ProgramData\MySQL\MySQL Server 8.0\my.ini

Añadir al final del archivo de configuración lo siguiente:

```sql
#Identificacion unica del servidor
server-id = 2

#Habilitar el registro binario para la replicacion
log_bin = mysql-bin
binlog_format = ROW

#Permitir que este esclavo registre en su propio binlog los cambios que recibe del otro maestro
log_slave_updates = ON

#Evitar conflictos de llaves primarias auto-incrementables
auto_increment_increment = 2
auto_increment_offset = 2

#Enlazar MySQL a la interfaz de Tailscale
bind-address = 0.0.0.0

```

Paso 2: Reinicia el servicio de MySQL

Paso 3: Crear usuario de replicación

Abrir la consola de mysql y ejecuta el siguiente código:

```sql
CREATE USER 'replica_user'@'100.126.146.72' IDENTIFIED WITH mysql_native_password BY '123456';
GRANT REPLICATION SLAVE ON *.* TO 'replica_user'@'100.126.146.72';
FLUSH PRIVILEGES;
```

Paso 4: Obtener las coordenadas del Binlog

En la consola de mysql hay que ejecutar:
```sql
SHOW MASTER STATUS;
```
Hay que guardar los valores que nos proporcione ya que despues los vamos a utilizar.

| File             | Position | Binlog_Do_DB | Binlog_Ignore_DB | Executed_Gtid_Set |
|------------------|----------|--------------|------------------|-------------------|
| mysql-bin.000002 |     1204 |              |                  |                   |

Paso 5: Configurar los enlaces de replicación

El maestro 2 debe apuntar al maestro 2 para ello se usan los datos de File y Position del maestro 1:

```sql
CHANGE REPLICATION SOURCE TO
    SOURCE_HOST='100.97.224.17',
    SOURCE_USER='replica_user',
    SOURCE_PASSWORD='123456',
    SOURCE_LOG_FILE='mysql-bin.000005',
    SOURCE_LOG_POS=1644;
```
Con el siguiente comando iniciamos la replica

```sql
START SLAVE;
```

Paso 6: Verificar el estado de la replicación

Se ejecuta el siguiente comando para validar que el canal de comunicación esté activo y saludable:

```sql
SHOW SLAVE STATUS \G;
```
Nos arrojara el siguiente resultado, para corroborar que la conexión ha sido exitosa Slave_IO_Running y Slave_SQL_Running deben decir Yes
```sql

*************************** 1. row ***************************
               Slave_IO_State: Connecting to master
                  Master_Host: 100.126.146.72
                  Master_User: replica_user
                  Master_Port: 3306
                Connect_Retry: 60
              Master_Log_File: mysql-bin.000005
          Read_Master_Log_Pos: 1644
               Relay_Log_File: DESKTOP-50A1T48-relay-bin.000002
                Relay_Log_Pos: 1204
        Relay_Master_Log_File: mysql-bin.000005
             Slave_IO_Running: Yes
            Slave_SQL_Running: Yes
            ........................
```

Paso 7: Agregar un nuevo usuario para el esclavo:

```sql
CREATE USER 'replicador_esclavo'@'%' IDENTIFIED WITH mysql_native_password BY '123456';
```

## Configuración para esclavo

Paso 1: Abrir el archivo de my.init

       C:\ProgramData\MySQL\MySQL Server 8.0\my.ini

Añadir al final del archivo de configuración lo siguiente:

```sql
server-id=3
log-bin=mysql-bin
read-only=1
slave-skip-errors = 1032
```
Paso 2: Reinicia el servicio de MySQL

Paso 3: Configurar el enlace de replicación en el Esclavo:

```sql
CHANGE REPLICATION SOURCE TO
    SOURCE_HOST='100.97.224.17',
    SOURCE_USER='replica_user',
    SOURCE_PASSWORD='123456',
    SOURCE_LOG_FILE='mysql-bin.000005', -- El archivo que te dio el Maestro 2
    SOURCE_LOG_POS=1644;                 -- La posición que te dio el Maestro 2
```
Paso 4: Inicia la replicación en el Esclavo

```sql
START SLAVE;
```

Paso 5: Verificar el estado del esclavo:

```sql
SHOW SLAVE STATUS \G;
```
Nos arrojara el siguiente resultado, para corroborar que la conexión ha sido exitosa Slave_IO_Running y Slave_SQL_Running deben decir Yes

## Reconexión de la replicación 

Al apagar y enceder las maquinas hay un par de reglas a seguir para que no se corrompan o pierdan los datos 

1. Deten la replicación antes de apagar la máquina

```sql
STOP SLAVE;
```

2. Cuando vuelvas a encender todo, el orden ideal es: Primero el Maestro, luego el Esclavo.

Como se ejecuta STOP SLAVE antes de apagar, inicia el hilo de nuevo:

```sql
START SLAVE;
```

Revisa el estado:

```sql
SHOW SLAVE STATUS\G
```


## Creación de pagina web

Parar crear una interfaz donde los usuarios finales puedan interactuar con la base de datos se creo una página web.

Requisitos:

Node js.
Express
Mysq12
Html
Css

La página web cuenta con dos usuarios, un administrador que puede modificar cualquier registro de la base de datos y con un usuario el cual solo puede visualizar los dichos datos. El código utilizado es el siguiente:

https://github.com/brensan21/icpc.git


Estructura del proyecto

```
icpc-project/
├── backend/
│   ├── server.js        ← API REST con Express + MySQL2
│   └── package.json
└── frontend/
    ├── index.html       ← Estructura principal
    ├── css/
    │   └── style.css    ← Todos los estilos
    └── js/
        ├── api.js       ← Comunicación con el backend
        ├── ui.js        ← Utilidades de UI compartidas
        ├── tables.js    ← Visor de tablas + CRUD
        ├── sql.js       ← SQL Terminal
        ├── schema.js    ← Vista de esquema
        ├── dashboard.js ← Dashboard estadístico
        └── app.js       ← Controlador principal (login, tabs)
```

---

Paso 1 — Configura el backend

Abre `backend/server.js` y ajusta tu contraseña de MySQL:

```js
const dbConfig = {
  host:     'localhost',
  port:     3306,
  user:     'root',
  password: '123456',   // <-- cambia esto
  database: 'icpc',
};
```

Paso 2 — Instala dependencias y arranca el backend

```bash
cd icpc-project/backend
npm install
node server.js
```

Deberías ver:
```
✅ Conectado a MySQL → localhost:3306/icpc
🚀 Servidor corriendo en http://localhost:3001
```

Paso 3 — Abre el frontend

Abre el archivo `frontend/index.html` directamente en tu navegador
(doble clic, o arrástralo a Chrome/Firefox).

> ⚠️ El backend debe estar corriendo antes de abrir el frontend.


Credenciales de acceso

| Rol           | Contraseña | Permisos                          |
|---------------|------------|-----------------------------------|
| Administrador | `admin123` | Ver, insertar, editar, eliminar   |
| Usuario       | `user123`  | Solo SELECT (lectura)             |

Puedes cambiar las contraseñas en `backend/server.js`:
```js
const CREDENTIALS = {
  admin: 'admin123',
  user:  'user123',
};
```

Solución de problemas

**"No se pudo conectar al backend"**
→ Verifica que `node server.js` esté corriendo en la terminal.

**"Error conectando a MySQL"**
→ Revisa host, puerto, usuario y contraseña en `server.js`.
→ Asegúrate de que MySQL esté activo (`mysql -u root -p`).

**La página no carga el frontend**
→ Usa un servidor local si hay problemas con CORS en file:///:
```bash
cd frontend
npx serve .
# Abre http://localhost:3000
```


#CONCLUSIÓN:
El desarrollo de esta página web representó un reto metodológico y técnico significativo, al ser ejecutado por un equipo de dos integrantes con diferentes niveles de experiencia en programación y sin conocimientos previos en la arquitectura de datos Maestro-Maestro-Esclavo. Sin embargo, la adopción del modelo cliente-servidor permitió estructurar el proyecto de forma intuitiva junto a la arquitectura multimaestro. La implementación final requiere de varios ajustes sin embargo para ser la primera vez que se desarrolla un proyecto de este tipo permitió la adquisición de nuevos conocimientos que serán de utilidad en un futuro cercano.













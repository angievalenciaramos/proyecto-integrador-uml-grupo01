# Persistencia — SIGAU (3FN)

- **Entidades:** `usuario`, `rol`, `permiso`, `solicitud`, `cita`, `historial_solicitud`, `notificacion`.
- **Relaciones N:M:** `usuario_rol` (`id_usuario`, `id_rol`) y `rol_permiso` (`id_rol`, `id_permiso`).

CREATE TABLE usuario (
  id_usuario INT AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(120) NOT NULL,
  correo VARCHAR(120) NOT NULL UNIQUE
);

CREATE TABLE rol (
  id_rol INT AUTO_INCREMENT PRIMARY KEY,
  nombre_rol VARCHAR(60) NOT NULL UNIQUE
);

CREATE TABLE permiso (
  id_permiso INT AUTO_INCREMENT PRIMARY KEY,
  codigo_permiso VARCHAR(60) NOT NULL UNIQUE
);

CREATE TABLE usuario_rol (
  id_usuario INT NOT NULL,
  id_rol INT NOT NULL,
  PRIMARY KEY (id_usuario, id_rol),
  FOREIGN KEY (id_usuario) REFERENCES usuario(id_usuario),
  FOREIGN KEY (id_rol) REFERENCES rol(id_rol)
);

CREATE TABLE rol_permiso (
  id_rol INT NOT NULL,
  id_permiso INT NOT NULL,
  PRIMARY KEY (id_rol, id_permiso),
  FOREIGN KEY (id_rol) REFERENCES rol(id_rol),
  FOREIGN KEY (id_permiso) REFERENCES permiso(id_permiso)
);

CREATE TABLE solicitud (
  id_solicitud INT AUTO_INCREMENT PRIMARY KEY,
  id_solicitante INT NOT NULL,
  estado VARCHAR(30) NOT NULL,
  FOREIGN KEY (id_solicitante) REFERENCES usuario(id_usuario)
);

CREATE TABLE cita (
  id_cita INT AUTO_INCREMENT PRIMARY KEY,
  id_solicitud INT NOT NULL,
  inicio DATETIME NOT NULL,
  fin DATETIME NOT NULL,
  FOREIGN KEY (id_solicitud) REFERENCES solicitud(id_solicitud)
);

CREATE TABLE historial_solicitud (
  id_historial INT AUTO_INCREMENT PRIMARY KEY,
  id_solicitud INT NOT NULL,
  accion VARCHAR(80) NOT NULL,
  FOREIGN KEY (id_solicitud) REFERENCES solicitud(id_solicitud)
);

CREATE TABLE notificacion (
  id_notificacion INT AUTO_INCREMENT PRIMARY KEY,
  id_solicitud INT,
  canal VARCHAR(30) NOT NULL,
  mensaje TEXT NOT NULL,
  FOREIGN KEY (id_solicitud) REFERENCES solicitud(id_solicitud)
);

# Módulo Frontend - Estadísticas URL Shortener

## Autor
Jonathan David Montiel Villegas

---

# Descripción

Este módulo corresponde al frontend del sistema de acortamiento de URLs.

La aplicación permite visualizar estadísticas relacionadas con las URLs acortadas, mostrando información dinámica obtenida desde los servicios backend desplegados en AWS.

El frontend consume APIs REST mediante peticiones HTTP y presenta la información de manera interactiva para el usuario.

---

# Tecnologías utilizadas

- Angular
- TypeScript
- HTML5
- CSS3
- Node.js
- AWS Lambda
- Amazon API Gateway
- Amazon DynamoDB
- Terraform
- AWS SDK

---

# Arquitectura

```text
Usuario
   ↓
Frontend Angular
   ↓
API Gateway
   ↓
AWS Lambda
   ↓
DynamoDB
```

---

# Responsabilidades del módulo

Este frontend tiene las siguientes responsabilidades:

- Consumir servicios REST del backend
- Mostrar estadísticas de URLs acortadas
- Visualizar información dinámica
- Gestionar peticiones HTTP
- Presentar datos de manera amigable
- Integrarse con servicios desplegados en AWS

---

# Estructura del proyecto

```bash
url-shortener-stats-frontend/

├── src/
│   ├── app/
│   │   ├── components/
│   │   ├── services/
│   │   ├── pages/
│   │   └── models/
│   │
│   ├── assets/
│   ├── environments/
│   └── styles/
│
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   └── terraform.tfvars
│
├── package.json
├── tsconfig.json
├── angular.json
└── README.md
```

---

# Instalación del proyecto

## Clonar repositorio

```bash
git clone URL_REPOSITORIO
```

---

## Entrar al proyecto

```bash
cd url-shortener-stats-frontend
```

---

## Instalar dependencias

```bash
npm install
```

---

## Ejecutar aplicación

```bash
ng serve
```

---

# Ejecución

Abrir en navegador:

```text
http://localhost:4200
```

---

# Funcionalidades

✅ Visualización de estadísticas

✅ Consumo de APIs REST

✅ Interfaz dinámica e interactiva

✅ Gestión de peticiones HTTP

✅ Arquitectura basada en AWS

✅ Integración con DynamoDB

✅ Comunicación con AWS Lambda

---

# Infraestructura AWS

La infraestructura cloud del proyecto se encuentra definida mediante Terraform.

Servicios utilizados:

- AWS Lambda
- Amazon API Gateway
- Amazon DynamoDB

---

# Despliegue Terraform

Entrar a la carpeta Terraform:

```bash
cd terraform
```

Inicializar Terraform:

```bash
terraform init
```

Aplicar infraestructura:

```bash
terraform apply
```

---

# Variables Terraform

Archivo:

```text
terraform.tfvars
```

Ejemplo:

```tf
region = "us-east-1"

lambda_name = "url-shortener-stats"

table_name = "urls"
```

---

# Resultado esperado

El sistema permite:

✅ Visualizar estadísticas de URLs acortadas

✅ Consumir datos desde APIs REST

✅ Mostrar información dinámica

✅ Integrarse con infraestructura AWS

✅ Desplegar servicios mediante Terraform

---

# Observaciones

Este módulo corresponde únicamente al frontend del sistema distribuido de acortamiento de URLs y hace parte de una arquitectura basada en microservicios utilizando servicios AWS.
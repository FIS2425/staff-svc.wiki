# Wiki para Staff Microservice⚕️ y Alert Microservice 📧
Esto es la Wiki para ambos microservicios, es decir, tanto [alert](https://github.com/FIS2425/alert-svc) como [staff](https://github.com/FIS2425/staff-svc) son parte de nuestro trabajo como pareja Carlos Baquero Villena (carbaqvil) y Aitor Rodríguez Dueñas (aitorddue). Pertenecemos al grupo de **CloudMedix**.

## **Nivel de Acabado**
|         Tipo              | Nivel |
|-------------------------------|----------|
| Microservicio (Pareja [Staff & Alert]) |    Avanzado - 10|
| Aplicación Completa | Avanzado - 10   |

## **Descripción del Microservicio de Staff 👨‍⚕️**
El microservicio de Staff se encarga de la creación y gestión de los doctores de las clínicas.

### **Descripción de la API**
Documentación en: 

- **Endpoints:**

  1. **POST /staff/register**
     - **Description:** Register a new doctor.
     - **Request Body:**
       ```json
       {
         "name": "string",
         "surname": "string",
         "specialty": "string",
         "dni": "string",
         "clinicId": "string",
         "password": "string",
         "email": "string"
       }
       ```
     - **Responses:**
       - `201`: Doctor created successfully
       - `400`: Bad request

  2. **GET /staff/{doctorId}**
     - **Description:** Retrieve doctor details by ID.
     - **Path Parameter:**
       - `doctorId` (string, required): The ID of the doctor.
     - **Responses:**
       - `200`: Doctor retrieved successfully
       - `404`: Doctor not found

  3. **PUT /staff/{doctorId}**
     - **Description:** Update a doctor’s specialty.
     - **Path Parameter:**
       - `doctorId` (string, required): The ID of the doctor.
     - **Request Body:**
       ```json
       {
         "specialty": "string"
       }
       ```
     - **Responses:**
       - `200`: Specialty updated successfully
       - `404`: Doctor not found

  4. **DELETE /staff/{doctorId}**
     - **Description:** Delete a doctor.
     - **Path Parameter:**
       - `doctorId` (string, required): The ID of the doctor.
     - **Responses:**
       - `204`: Doctor deleted successfully
       - `404`: Doctor not found

  5. **GET /staff/clinic/{clinicId}/speciality/{speciality}**
     - **Description:** Retrieve doctors by specialty in a clinic.
     - **Path Parameters:**
       - `clinicId` (string, required): The ID of the clinic.
       - `speciality` (string, optional): The specialty of the doctors.
     - **Responses:**
       - `200`: List of doctors
       - `404`: No doctors found

  6. **GET /staff/me**
     - **Description:** Retrieve authenticated doctor details.
     - **Responses:**
       - `200`: Authenticated doctor retrieved successfully
       - `404`: Authenticated doctor not found
       - `400`: Error retrieving authenticated doctor

## **Descripción del Microservicio de Alert❗**
### **Descripción de la API**
Documentación en: 
- **Endpoints:**

  1. **POST /alert/alert-appointment**
     - **Description:** Send a medical appointment alert.
     - **Request Body:**
       ```json
       {
         "email": "string",
         "clinic": "string",
         "dateAppointment": "string",
         "doctorName": "string"
       }
       ```
     - **Responses:**
       - `200`: Email sent and scheduled successfully
       - `400`: Missing required fields
       - `500`: Internal server error
       - `503`: Email service temporarily unavailable

## **Justificación**
### Microservicio Básico
|          Criterio                                                    | Cumplido |        Evidencia       |
|----------------------------------------------------------------------|----------|------------------------|
| API REST implementando métodos GET, POST, PUT y DELETE               |    ✔️   | [API](https://github.com/FIS2425/staff-svc/blob/main/openapi.yaml)|
| Mecanismo de autenticación                                           |    ✔️   | [Integración con Auth](https://github.com/FIS2425/authorization-svc)|
| Frontend que permita operaciones de la API                           |    ✔️   | [Frontend](https://github.com/FIS2425/frontend)|
| Despliegue accesible desde la nube                                   |    ✔️   | [Frontend](https://github.com/FIS2425/frontend) y [API-gateway](https://github.com/FIS2425/api-gateway)|
| API accesible en una dirección bien versionada                       |    ✔️   | [OPENAPI.YAML](https://github.com/FIS2425/staff-svc/blob/main/openapi.yaml)|
| Documentación completa de operaciones, peticiones y respuestas       |    ✔️   | [OPENAPI.YAML](https://github.com/FIS2425/staff-svc/blob/main/openapi.yaml)|
| Persistencia con MongoDB u otra base de datos no SQL                 |    ✔️   | [MONGO](https://github.com/FIS2425/staff-svc/blob/main/src/config/index.js)           |
| Validación de datos antes de almacenarlos (e.g., Mongoose)           |    ✔️   | [Schema validado](https://github.com/FIS2425/staff-svc/blob/main/src/schemas/Doctor.js)|
| Código fuente gestionado con GitHub y uso de integración continua    |    ✔️   | [Repo en Github](https://github.com/FIS2425/staff-svc) y [Actions(CI)](https://github.com/FIS2425/staff-svc/actions)          |
| Imagen Docker definida                                               |    ✔️   | [Imagen de Docker](https://hub.docker.com/r/cloudmedix/staff)|
| Pruebas de componente con Jest o similar                             |    ✔️   | [Tests de componentes](https://github.com/FIS2425/staff-svc/blob/main/tests/unit/controllers/staff.test.js)           |
| Pruebas de integración con la base de datos                          |    ✔️   | [Test de Integración](https://github.com/FIS2425/staff-svc/blob/main/tests/integration/db.test.js)           |

### Microservicio Avanzado
|          Criterio                                                    | Cumplido |        Evidencia       |
|----------------------------------------------------------------------|----------|------------------------|
| Frontend con rutas y navegación                                      |    ✔️   | [Frontend](https://github.com/FIS2425/frontend)|
| Pruebas en la interfaz de usuario                                    |       |            |
| Patrón materialized view para mantener estado                        |       |            |
| Cachés o mecanismos de optimización de acceso a datos                |      | |
| Consumo de API externa o almacenamiento en la nube                   |    ✔️   | [SendGrid](https://github.com/FIS2425/alert-svc/blob/8d00bf4040474ac19e1e31e69b208a4aff37056c/src/controllers/alertController.js#L2)           |
| Mecanismo de autenticación basado en JWT o equivalente               |      |           |
| Implementación del patrón "circuit breaker"                          |    ✔️   | [Opossum](https://github.com/FIS2425/alert-svc/blob/8d00bf4040474ac19e1e31e69b208a4aff37056c/src/controllers/alertController.js#L3C1-L3C38)           |
| Microservicio adicional con arquitectura serverless                  |    ✔️   | [Alert con Knative](https://github.com/FIS2425/alert-svc/blob/main/kubernetes/alert-svc-service.yaml)           |
| Gestión de capacidad como throttling o feature toggles               |       |            |
| Otras extensiones acordadas con el profesor                          |       |            |

### App Básica
|          Criterio                                                    | Cumplido |        Evidencia       |
|----------------------------------------------------------------------|----------|------------------------|
| Interacción completa entre los microservicios                       |    ✔️   | [Microservicios](https://github.com/FIS2425)           |
| Integración realizada a través del backend                          |    ✔️   | [Microservicios](https://github.com/FIS2425)           |

### App Avanzada
|          Criterio                                                    | Cumplido |        Evidencia       |
|----------------------------------------------------------------------|----------|------------------------|
| Frontend común que integre los microservicios                       |    ✔️   | [Frontend](https://github.com/FIS2425/frontend)           |
| Pruebas de integración automatizadas con otros microservicios       |       | [          |
| Uso de API Gateway con funcionalidad avanzada                       |    ✔️   | [Api-Gateway](url)           |
| Comunicación asíncrona con sistema de cola de mensajes              |    ✔️   | [link](url)           |
| Mecanismo para deshacer transacciones distribuidas                  |    ✔️   | [link](url)           |
| Otras extensiones acordadas con el profesor                         |    ✔️   | [link](url)           |

### Hasta 5 ptos
|          Criterio                                                    | Cumplido |        Evidencia       |
|----------------------------------------------------------------------|----------|------------------------|
| Interacción completa entre los microservicios                       |    ✔️   | [Microservicios](https://github.com/FIS2425)           |


### Hasta 7 ptos
|          Criterio                                                    | Cumplido |        Evidencia       |
|----------------------------------------------------------------------|----------|------------------------|
| Interacción completa entre los microservicios                       |    ✔️   | [Microservicios](https://github.com/FIS2425)           |


### Hasta 9 ptos
|          Criterio                                                    | Cumplido |        Evidencia       |
|----------------------------------------------------------------------|----------|------------------------|
| Interacción completa entre los microservicios                       |    ✔️   | [Microservicios](https://github.com/FIS2425)           |


### Hasta 10 ptos
|          Criterio                                                    | Cumplido |        Evidencia       |
|----------------------------------------------------------------------|----------|------------------------|
| Interacción completa entre los microservicios                       |    ✔️   | [Microservicios](https://github.com/FIS2425)           |


## **Clockify Tracking**
- **Contribuciones:**
  - **Carlos Baquero Villena:** .
  - **Aitor Rodríguez Dueñas:** .

## **DEMO**
- **Link:** [Insert a link to the video showing the microservice in action]

---


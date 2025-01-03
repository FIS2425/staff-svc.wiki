![logo cloudmedix](https://avatars.githubusercontent.com/u/186869766?s=200&v=4)
# Wiki for Staff Management Microservice

### **Level of Completion**
- **Current Status:** Production-Ready - **Release 1.0.5** 🚀 
- **Key Features Implemented:**
  - Staff registration
  - Retrieve staff details by ID
  - Update staff specialty
  - Delete staff
  - Retrieve doctors by specialty and clinic
  - Retrieve authenticated doctor details
- **Integration:**
  - With authorization microservice.

### **Overview of Staff (Doctor) Entity**

The **Doctor** entity represents the healthcare professionals in the system. Below is a detailed explanation of the schema used to model a doctor:
### **Field Descriptions:**

- **_id:**
  - Type: String (UUID)
  - Auto-generated unique identifier for the doctor.

- **name:**
  - Type: String
  - Required field representing the doctor’s first name.

- **surname:**
  - Type: String
  - Required field representing the doctor’s last name.

- **specialty:**
  - Type: String
  - Required field indicating the doctor’s area of specialization.
  - Acceptable values: A predefined list of specialties such as `family_medicine`, `cardiology`, `neurology`, etc.

- **dni:**
  - Type: String
  - Required and unique identifier for the doctor (specific to certain regions).
  - Validated against a specific format (`NNNNNNNNL`).

- **clinicId:**
  - Type: String (UUID)
  - Required field linking the doctor to a specific clinic.

- **active:**
  - Type: Boolean
  - Indicates whether the doctor is currently active in the system.
  - Default value: `true`.

- **userId:**
  - Type: String (UUID)
  - Unique identifier for the associated user account.

- **timestamps:**
  - Automatically managed fields for `createdAt` and `updatedAt`.


### **API Description**
- **Base URLs:**
  - Development: `http://localhost:3007/api/v1`
  - Production: `/api/v1`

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


### **Justification and Evidence**
- **Why a Microservice?**
  - **Modularity:** Separates staff management logic for better maintainability.
  - **Scalability:** Can scale independently based on demand.
  - **Reliability:** Focused error handling specific to staff operations.
- **Supporting Evidence:**
  - Decoupled architecture promotes agility and minimizes dependencies.
  - RESTful API design ensures extensibility and ease of integration.

### **Clockify Tracking**
- **Team Member Contributions:**
  - **Carlos Baquero Villena:** X hours logged.
  - **Aitor Rodríguez Dueñas:** X hours logged.

### **Demonstration Video**
- **Link:** [Insert a link to the video showing the microservice in action]

---

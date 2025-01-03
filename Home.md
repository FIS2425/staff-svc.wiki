Welcome to the staff-svc wiki!
# Wiki for Staff Management Microservice

### **Level of Completion**
- **Current Status:** Production-Ready
- **Key Features Implemented:**
  - Staff registration
  - Retrieve staff details by ID
  - Update staff specialty
  - Delete staff
  - Retrieve doctors by specialty and clinic
  - Retrieve authenticated doctor details
- **Pending Tasks:**
  - Implement additional analytics features
  - Enhance logging and monitoring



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
  - **Person A:** 20 hours logged - API design and implementation.
  - **Person B:** 15 hours logged - Database schema and validation logic.

### **Demonstration Video**
- **Link:** [Insert a link to the video showing the microservice in action]

---

**Doctor Schema (Mongoose):**
```javascript
import mongoose from 'mongoose';
import { validate as uuidValidate, v4 as uuidv4 } from 'uuid';

const doctorSchema = new mongoose.Schema({
  _id: {
    type: String,
    default: () => uuidv4(),
    validate: {
      validator: uuidValidate,
      message: (props) => `${props.value} is not a valid UUID!`,
    },
  },
  name: {
    type: String,
    required: true
  },
  surname: {
    type: String,
    required: true
  },
  specialty: {
    type: String,
    required: true,
    enum: ['family_medicine', 'nursing', 'physiotherapy', 'gynecology', 'pediatrics', 
      'dermatology', 'cardiology', 'neurology', 'orthopedics', 'psychiatry', 'endocrinology', 
      'oncology', 'radiology', 'surgery', 'ophthalmology', 'urology', 
      'anesthesiology', 'otolaryngology', 'gastroenterology', 'other'],
  },
  dni: {
    type: String,
    required: true,
    unique: true,
    validate: {
      validator: function(v) {
        const dniRegex = /^[0-9]{8}[A-Z]$/;
        if (!dniRegex.test(v)) {
          return false;
        }
        const letters = 'TRWAGMYFPDXBNJZSQVHLCKE';
        const number = v.slice(0, 8);
        const letter = v.slice(8, 9);
        return letters[number % 23] === letter;
      },
      message: props => `${props.value} is not a valid DNI number!`
    }
  },
  clinicId: {
    type: String,
    default: () => uuidv4(),
    validate: {
      validator: uuidValidate,
      message: (props) => `${props.value} is not a valid UUID!`,
    },
    required: true
  },
  active: {
    type: Boolean,
    default: true
  },
  userId: {
    type: String,
    default: () => uuidv4(),
    validate: {
      validator: uuidValidate,
      message: (props) => `${props.value} is not a valid UUID!`,
    },
    required: true,
    unique: true
  }
}, {
  timestamps: true
});

const Doctor = mongoose.models.Doctor || mongoose.model('Doctor', doctorSchema);
export default Doctor;
```


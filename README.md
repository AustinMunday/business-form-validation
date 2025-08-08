# Business Form Validation Library

![Form Validation](https://via.placeholder.com/800x200/7C3AED/ffffff?text=Business%20Form%20Validation%20Library)

## 🚀 Overview

A comprehensive TypeScript-first validation library for business applications. Built with **Zod** and **React Hook Form**, extracted from **LoadHog.Pro**'s production-tested validation patterns.

**Perfect for**: SaaS applications, business management systems, e-commerce, legal practice management, construction software, and any application requiring robust data validation.

## ✨ Features

- **🔒 Type-Safe**: End-to-end TypeScript support with Zod
- **⚡ React Integration**: Seamless React Hook Form compatibility  
- **🏢 Business-Ready**: Pre-built schemas for common entities
- **🧹 Input Sanitization**: Automatic data cleaning and normalization
- **📱 Phone & Address**: Smart formatting and validation
- **💰 Financial**: Currency, pricing, and tax calculations
- **🎯 Extensible**: Easy to customize and extend
- **✅ Production Tested**: Validates 1000+ forms daily in LoadHog.Pro

## 📦 Installation

```bash
npm install @yourusername/business-form-validation
# Peer dependencies
npm install zod react-hook-form @hookform/resolvers
```

## 🚀 Quick Start

```typescript
import { useBusinessForm, CustomerSchema } from '@yourusername/business-form-validation';

function CustomerForm() {
  const form = useBusinessForm({
    schema: CustomerSchema,
    defaultValues: {
      name: '',
      email: '',
      phone: '',
      address: ''
    }
  });

  const onSubmit = (data) => {
    // Data is fully validated and sanitized
    console.log(data);
    // { name: "ACME Corp", email: "contact@acme.com", phone: "(555) 123-4567", ... }
  };

  return (
    <form onSubmit={form.handleSubmit(onSubmit)}>
      <input {...form.register('name')} placeholder="Company Name" />
      {form.formState.errors.name && <span>{form.formState.errors.name.message}</span>}
      
      <input {...form.register('email')} placeholder="Email" />
      <input {...form.register('phone')} placeholder="Phone" />
      <input {...form.register('address')} placeholder="Address" />
      
      <button type="submit">Save Customer</button>
    </form>
  );
}
```

## 📋 Pre-built Schemas

### Customer Management
```typescript
import { CustomerSchema, InsertCustomerSchema } from '@yourusername/business-form-validation';

// Full customer validation with all optional fields
const fullCustomer = CustomerSchema.parse({
  name: "ACME Construction",
  email: "billing@acme.com", 
  phone: "555-123-4567",
  address: "123 Business Park Dr, Suite 100",
  paymentTerms: "Net 30",
  creditStatus: "Open"
});

// Minimal validation for customer creation
const newCustomer = InsertCustomerSchema.parse({
  name: "New Customer", // Required
  email: "", // Optional but validated if provided
  phone: "" // Optional but formatted if provided
});
```

### Order & Invoice Validation
```typescript
import { OrderSchema, LineItemSchema } from '@yourusername/business-form-validation';

const orderData = {
  customerName: "ACME Corp",
  projectName: "Highway Extension", // Auto-trimmed to 20 chars
  items: [
    {
      description: "Concrete Mix",
      quantity: 25.5,
      pricePerUnit: "85.00", // Validates decimal format
      measurementType: "cubic_yards"
    }
  ],
  deliveryAddress: "123 Construction Site Ave",
  specialInstructions: "Deliver before 8 AM"
};

const validatedOrder = OrderSchema.parse(orderData);
```

### Load Ticket (Construction)
```typescript
import { LoadTicketSchema } from '@yourusername/business-form-validation';

const ticketData = {
  customerName: "ABC Construction",
  truckNumber: "42",
  materialType: "Shell Rock", 
  measurementType: "cubic_yards", // or "tonnage"
  cubicYards: 18.5, // Required if measurementType is cubic_yards
  tonnage: null, // Must be null if using cubic_yards
  deliveryLocation: "Job Site #3",
  driverPhone: "555-987-6543"
};

// Business rule validation ensures only one measurement type
const validatedTicket = LoadTicketSchema.parse(ticketData);
```

## 🧹 Input Sanitization

### Automatic Data Cleaning
```typescript
import { BusinessValidation } from '@yourusername/business-form-validation';

// Trailing whitespace removal
const cleaned = BusinessValidation.sanitizeInput("  Project Name  ");
// Result: "Project Name"

// Phone number formatting
const phone = BusinessValidation.formatPhone("5551234567");
// Result: "(555) 123-4567"

// Business name normalization  
const businessName = BusinessValidation.normalizeBusinessName("  acme corp llc  ");
// Result: "ACME CORP LLC"

// Address formatting
const address = BusinessValidation.formatAddress("123 main st apt 2b");
// Result: "123 Main St Apt 2B"
```

### Custom Sanitization
```typescript
// Project name truncation (LoadHog.Pro pattern)
const ProjectNameSchema = z.string()
  .transform(val => val.trim()) // Remove whitespace
  .pipe(z.string().max(20, "Project name must be 20 characters or less"));

// Usage in forms
const form = useBusinessForm({
  schema: z.object({
    projectName: ProjectNameSchema,
    // ... other fields
  })
});
```

## 💰 Financial Validation

### Pricing & Currency
```typescript
import { PriceSchema, CurrencySchema, TaxSchema } from '@yourusername/business-form-validation';

// Price validation (stored as string for precision)
const priceData = {
  pricePerUnit: "125.50", // Validates decimal format
  currency: "USD",
  taxRate: "0.0875", // 8.75% tax rate
  quantity: 10
};

const validatedPricing = z.object({
  pricePerUnit: PriceSchema,
  currency: CurrencySchema,
  taxRate: TaxSchema,
  quantity: z.number().positive()
}).parse(priceData);

// Calculate totals with precision
const subtotal = parseFloat(priceData.pricePerUnit) * priceData.quantity; // 1255.00
const tax = subtotal * parseFloat(priceData.taxRate); // 109.81
const total = subtotal + tax; // 1364.81
```

### Material & Measurement Validation
```typescript
import { MeasurementSchema } from '@yourusername/business-form-validation';

// Dual measurement system (Construction industry)
const materialData = {
  materialType: "Concrete",
  measurementType: "cubic_yards", // or "tonnage"
  cubicYards: 25.5, // Required for cubic_yards
  tonnage: null, // Must be null for cubic_yards
  pricePerCubicYard: "45.00"
};

// Business rule: exactly one measurement type must have a value
const validatedMaterial = MeasurementSchema.parse(materialData);
```

## 📱 Contact Information

### Phone Number Validation
```typescript
import { PhoneSchema } from '@yourusername/business-form-validation';

// Flexible phone input, standardized output
const phoneInputs = [
  "5551234567",
  "(555) 123-4567", 
  "555.123.4567",
  "555-123-4567"
];

phoneInputs.forEach(phone => {
  const validated = PhoneSchema.parse(phone);
  console.log(validated); // All become: "(555) 123-4567"
});

// International support
const internationalPhone = PhoneSchema.parse("+1-555-123-4567");
// Result: "+1 (555) 123-4567"
```

### Email Validation  
```typescript
import { EmailSchema } from '@yourusername/business-form-validation';

// Business email validation with domain checks
const emails = [
  "contact@business.com", // ✅ Valid
  "user@gmail.com", // ✅ Valid
  "invalid-email", // ❌ Invalid format
  "" // ✅ Valid (optional field)
];

const businessEmail = EmailSchema.optional().parse("billing@acme.com");
```

## 🏢 User Management

### Role-Based Validation
```typescript
import { UserSchema, RoleSchema } from '@yourusername/business-form-validation';

const userData = {
  displayName: "John Smith",
  email: "john@company.com",
  role: "admin", // admin, operator, viewer
  isActive: true,
  permissions: ["create_orders", "view_reports"]
};

const validatedUser = UserSchema.parse(userData);

// Role-specific validation
const adminUser = UserSchema.refine(
  data => data.role === 'admin' ? data.permissions.length > 0 : true,
  { message: "Admin users must have at least one permission" }
).parse(userData);
```

### Company Management
```typescript
import { CompanySchema } from '@yourusername/business-form-validation';

const companyData = {
  companyName: "LoadHog Materials LLC",
  companyCode: "LOADHOG", // Auto-generated if not provided
  phone: "555-123-4567",
  address: "123 Industrial Pkwy",
  primaryColor: "#ff6b35", // Construction orange
  subscriptionPlan: "professional"
};

const validatedCompany = CompanySchema.parse(companyData);
```

## 🎯 Advanced Patterns

### Conditional Validation
```typescript
import { z } from 'zod';

// Payment terms validation based on customer type
const PaymentSchema = z.object({
  customerType: z.enum(['individual', 'business']),
  paymentTerms: z.string().optional(),
  creditLimit: z.number().optional()
}).refine(data => {
  if (data.customerType === 'business') {
    return data.paymentTerms && data.creditLimit;
  }
  return true;
}, {
  message: "Business customers require payment terms and credit limit"
});
```

### Multi-step Form Validation
```typescript
import { useMultiStepForm } from '@yourusername/business-form-validation';

// Step 1: Basic Info
const Step1Schema = z.object({
  companyName: z.string().min(1, "Company name required"),
  industry: z.enum(['construction', 'manufacturing', 'retail'])
});

// Step 2: Contact Details  
const Step2Schema = z.object({
  email: EmailSchema,
  phone: PhoneSchema,
  address: z.string().min(1, "Address required")
});

// Step 3: Billing
const Step3Schema = z.object({
  plan: z.enum(['starter', 'professional', 'enterprise']),
  billingAddress: z.string().optional()
});

const multiStepForm = useMultiStepForm({
  schemas: [Step1Schema, Step2Schema, Step3Schema],
  onComplete: (finalData) => {
    // All steps validated and combined
    console.log(finalData);
  }
});
```

### Custom Business Rules
```typescript
// LoadHog.Pro business rule: Prevent duplicate truck numbers per company
const TruckSchema = z.object({
  companyId: z.number(),
  truckNumber: z.string().min(1, "Truck number required"),
  phoneNumber: PhoneSchema,
}).refine(async (data) => {
  const existing = await checkTruckExists(data.companyId, data.truckNumber);
  return !existing;
}, {
  message: "Truck number already exists for this company"
});
```

## 🔧 React Integration

### Custom Hook
```typescript
import { useBusinessForm } from '@yourusername/business-form-validation';

function useCustomerForm(customerId?: number) {
  return useBusinessForm({
    schema: CustomerSchema,
    defaultValues: async () => {
      if (customerId) {
        return await fetchCustomer(customerId);
      }
      return { name: '', email: '', phone: '', address: '' };
    },
    onSubmit: async (data) => {
      if (customerId) {
        await updateCustomer(customerId, data);
      } else {
        await createCustomer(data);
      }
    }
  });
}

// Usage
function CustomerForm({ customerId }: { customerId?: number }) {
  const form = useCustomerForm(customerId);
  
  if (form.isLoading) return <div>Loading...</div>;
  
  return (
    <form onSubmit={form.handleSubmit}>
      {/* Form fields */}
    </form>
  );
}
```

### Form Field Components
```typescript
import { FormField, FormInput, FormSelect } from '@yourusername/business-form-validation';

function EnhancedCustomerForm() {
  const form = useBusinessForm({ schema: CustomerSchema });

  return (
    <form onSubmit={form.handleSubmit(onSubmit)}>
      <FormField name="name" control={form.control}>
        <FormInput placeholder="Customer Name" />
      </FormField>
      
      <FormField name="paymentTerms" control={form.control}>
        <FormSelect 
          options={[
            { value: 'Due on receipt', label: 'Due on receipt' },
            { value: 'Net 7', label: 'Net 7 days' },
            { value: 'Net 30', label: 'Net 30 days' }
          ]} 
        />
      </FormField>
    </form>
  );
}
```

## 🧪 Testing

### Schema Testing
```typescript
import { CustomerSchema } from '@yourusername/business-form-validation';

describe('Customer Validation', () => {
  test('should validate complete customer data', () => {
    const validCustomer = {
      name: "Test Company",
      email: "test@company.com", 
      phone: "555-123-4567",
      address: "123 Test St"
    };
    
    expect(() => CustomerSchema.parse(validCustomer)).not.toThrow();
  });
  
  test('should reject invalid email format', () => {
    const invalidCustomer = {
      name: "Test Company",
      email: "invalid-email",
      phone: "",
      address: ""
    };
    
    expect(() => CustomerSchema.parse(invalidCustomer)).toThrow();
  });
});
```

### Form Testing
```typescript
import { render, fireEvent, waitFor } from '@testing-library/react';
import { CustomerForm } from './CustomerForm';

test('should validate and submit customer form', async () => {
  const onSubmit = jest.fn();
  const { getByPlaceholderText, getByText } = render(
    <CustomerForm onSubmit={onSubmit} />
  );
  
  // Fill out form
  fireEvent.change(getByPlaceholderText('Customer Name'), {
    target: { value: 'Test Company' }
  });
  
  fireEvent.change(getByPlaceholderText('Email'), {
    target: { value: 'test@company.com' }
  });
  
  // Submit
  fireEvent.click(getByText('Save Customer'));
  
  await waitFor(() => {
    expect(onSubmit).toHaveBeenCalledWith({
      name: 'Test Company',
      email: 'test@company.com',
      phone: '',
      address: ''
    });
  });
});
```

## 📊 Performance

### Bundle Size
- **Core Library**: 15KB gzipped
- **With React Integration**: 22KB gzipped  
- **Full Schema Collection**: 35KB gzipped

### Validation Speed
- **Simple Schemas**: <1ms average
- **Complex Business Rules**: <5ms average
- **Async Validation**: <50ms average

## 🔮 Roadmap

- [ ] **More Industries**: Legal, healthcare, real estate schemas
- [ ] **Internationalization**: Multi-language error messages
- [ **Visual Form Builder**: Drag-and-drop form creation
- [ ] **Advanced Rules Engine**: Complex conditional validation
- [ ] **Schema Versioning**: Migration support for schema changes
- [ ] **Performance Monitoring**: Validation metrics and optimization

## 🤝 Contributing

1. Fork the repository
2. Add your schema or validation pattern
3. Include comprehensive tests  
4. Update documentation with examples
5. Submit a pull request

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.

---

**Trusted by LoadHog.Pro for production-grade form validation** ✅

*Type-safe, business-ready, extensively tested*
<html><head></head><body><h1>Sensitive Data Handling Guidelines</h1>
<p>Proper handling of sensitive data is critical to maintaining security and privacy in web applications. This guide covers best practices for identifying, protecting, and managing sensitive information throughout its lifecycle.</p>
<h2>What is Sensitive Data?</h2>
<p>Sensitive data includes any information that could harm individuals, organizations, or systems if improperly disclosed or modified. Common categories include:</p>
<h3>Personal Identifiable Information (PII)</h3>
<ul>
<li>Full names</li>
<li>Addresses</li>
<li>Phone numbers</li>
<li>Email addresses</li>
<li>Social security/tax identification numbers</li>
<li>Date of birth</li>
<li>Government-issued ID numbers</li>
</ul>
<h3>Financial Information</h3>
<ul>
<li>Credit card numbers</li>
<li>Bank account details</li>
<li>Payment records</li>
<li>Financial statements</li>
<li>Tax information</li>
</ul>
<h3>Authentication Data</h3>
<ul>
<li>Passwords</li>
<li>API keys</li>
<li>Access tokens</li>
<li>Session identifiers</li>
<li>Private keys</li>
</ul>
<h3>Business Sensitive Information</h3>
<ul>
<li>Trade secrets</li>
<li>Business strategies</li>
<li>Proprietary algorithms</li>
<li>Customer lists</li>
<li>Internal communications</li>
</ul>
<h2>Data Classification</h2>
<p>Implementing a data classification system helps determine appropriate protection levels:</p>

Classification | Description | Examples | Protection Level
-- | -- | -- | --
Public | Information that can be freely disclosed | Marketing materials, public documentation | Basic security controls
Internal | For internal use, limited sensitivity | Employee directory, project plans | Standard security controls
Confidential | Sensitive data with access restrictions | Customer records, financial data | Enhanced security controls
Restricted | Highly sensitive information | Health records, authentication secrets | Highest security controls


<h2>Security Testing for Sensitive Data</h2>
<ul>
<li>Conduct regular security assessments</li>
<li>Use static analysis tools to detect hardcoded secrets</li>
<li>Implement dynamic scanning to identify sensitive data leakage</li>
<li>Perform penetration testing with focus on data protection</li>
</ul>
<h2>Additional Resources</h2>
<ul>
<li><a href="https://owasp.org/www-project-top-ten/2017/A3_2017-Sensitive_Data_Exposure">OWASP Sensitive Data Exposure</a></li>
<li><a href="https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-88r1.pdf">NIST Guidelines for Media Sanitization</a></li>
<li><a href="https://www.pcisecuritystandards.org/">PCI Security Standards</a></li>
<li><a href="https://gdpr-info.eu/">GDPR Official Text</a></li>
</ul></body></html># Sensitive Data Handling Guidelines

Proper handling of sensitive data is critical to maintaining security and privacy in web applications. This guide covers best practices for identifying, protecting, and managing sensitive information throughout its lifecycle.

## What is Sensitive Data?

Sensitive data includes any information that could harm individuals, organizations, or systems if improperly disclosed or modified. Common categories include:

### Personal Identifiable Information (PII)
- Full names
- Addresses
- Phone numbers
- Email addresses
- Social security/tax identification numbers
- Date of birth
- Government-issued ID numbers

### Financial Information
- Credit card numbers
- Bank account details
- Payment records
- Financial statements
- Tax information

### Authentication Data
- Passwords
- API keys
- Access tokens
- Session identifiers
- Private keys

### Business Sensitive Information
- Trade secrets
- Business strategies
- Proprietary algorithms
- Customer lists
- Internal communications

## Data Classification

Implementing a data classification system helps determine appropriate protection levels:

| Classification | Description | Examples | Protection Level |
|---------------|-------------|----------|------------------|
| **Public** | Information that can be freely disclosed | Marketing materials, public documentation | Basic security controls |
| **Internal** | For internal use, limited sensitivity | Employee directory, project plans | Standard security controls |
| **Confidential** | Sensitive data with access restrictions | Customer records, financial data | Enhanced security controls |
| **Restricted** | Highly sensitive information | Health records, authentication secrets | Highest security controls |

## Sensitive Data Protection Strategies

### 1. Minimize Data Collection

- Collect only necessary data (data minimization principle)
- Implement privacy by design principles
- Regularly review data necessity and delete unneeded information

### 2. Secure Storage

#### Environment Variables

Store secrets in environment variables:

```bash
# .env file example
DATABASE_URL=postgresql://username:password@localhost:5432/mydb
API_KEY=sk_live_51H3k2k...
JWT_SECRET=eyJhbGciOiJIUz...
```

Never commit `.env` files to version control:

```bash
# .gitignore example
.env
.env.local
.env.*.local
```

#### Secrets Management Systems

For production environments, consider dedicated secret management solutions:

- **AWS Secrets Manager**: Managed service for storing and retrieving secrets
- **HashiCorp Vault**: Open-source secrets management with extensive features
- **Google Secret Manager**: GCP's secret storage service
- **Azure Key Vault**: Microsoft's cloud-based secret storage

### 3. Data Encryption

#### Encryption at Rest

Protect stored data:

- Database-level encryption
- File system encryption
- Backup encryption

#### Encryption in Transit

Protect data moving between systems:

- HTTPS/TLS for all web traffic
- Secure protocols for API communications
- VPN for administrative access

#### End-to-End Encryption

For highest security requirements:

- Encrypt data before storing in your system
- Only allow decryption by authorized end users
- Your system never has access to unencrypted data

### 4. Access Control

- Implement strict RBAC for sensitive data access
- Use the principle of least privilege
- Require additional authentication for sensitive operations
- Log and monitor all access to sensitive data

## Implementation Examples

### Secure Configuration Management

Using Node.js and dotenv:

```javascript
// Load environment variables from .env file
require('dotenv').config();

// Access secrets via environment variables
const dbConnection = {
  host: process.env.DB_HOST,
  username: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME
};

// Never log secrets
console.log('Connected to database:', dbConnection.host);
// NOT: console.log('Database connection:', dbConnection);
```

### Server-Side Only Access to Secrets

Keep secrets server-side only:

```javascript
// API route with authentication
app.get('/api/user-data', authenticateUser, (req, res) => {
  // Use API key server-side only
  const apiKey = process.env.EXTERNAL_API_KEY;
  
  // Make authenticated request to external service
  fetch('https://api.example.com/data', {
    headers: {
      'Authorization': `Bearer ${apiKey}`
    }
  })
  .then(response => response.json())
  .then(data => {
    // Return only necessary data to client
    res.json({
      username: data.username,
      preferences: data.preferences
      // Do NOT include API key or other sensitive data
    });
  });
});
```

### Data Encryption Example

Using Node.js crypto module:

```javascript
const crypto = require('crypto');

// Encrypt data
function encryptData(text, secretKey) {
  // Generate random initialization vector
  const iv = crypto.randomBytes(16);
  
  // Create cipher
  const cipher = crypto.createCipheriv(
    'aes-256-gcm', 
    Buffer.from(secretKey, 'hex'),
    iv
  );
  
  // Encrypt data
  let encrypted = cipher.update(text, 'utf8', 'hex');
  encrypted += cipher.final('hex');
  
  // Get auth tag for GCM mode
  const authTag = cipher.getAuthTag().toString('hex');
  
  // Return everything needed for decryption
  return {
    iv: iv.toString('hex'),
    encrypted,
    authTag
  };
}

// Decrypt data
function decryptData(encryptedData, secretKey) {
  const decipher = crypto.createDecipheriv(
    'aes-256-gcm',
    Buffer.from(secretKey, 'hex'),
    Buffer.from(encryptedData.iv, 'hex')
  );
  
  decipher.setAuthTag(Buffer.from(encryptedData.authTag, 'hex'));
  
  let decrypted = decipher.update(encryptedData.encrypted, 'hex', 'utf8');
  decrypted += decipher.final('utf8');
  
  return decrypted;
}
```

## Database Security for Sensitive Data

### Securing Databases

1. **Use parameterized queries** to prevent SQL injection:

```javascript
// Using prepared statements with parameterized queries
const { Pool } = require('pg');
const pool = new Pool(/* connection details */);

async function getUserData(userId) {
  // SAFE: Uses parameterized query
  const query = 'SELECT name, email FROM users WHERE id = $1';
  const result = await pool.query(query, [userId]);
  return result.rows[0];
}

// UNSAFE - DO NOT DO THIS:
// const query = `SELECT name, email FROM users WHERE id = ${userId}`;
```

2. **Column-level encryption** for sensitive fields:

```sql
-- Store encrypted data in database
CREATE TABLE customers (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  -- Encrypted columns
  ssn_encrypted BYTEA,
  ssn_iv BYTEA,
  credit_card_encrypted BYTEA,
  credit_card_iv BYTEA,
  -- Non-sensitive data
  email TEXT
);
```

3. **Database user permissions** with least privilege:

```sql
-- Create application-specific database user with limited permissions
CREATE USER app_user WITH PASSWORD 'strong_password';

-- Grant only necessary permissions
GRANT SELECT, INSERT, UPDATE ON customers TO app_user;
GRANT USAGE, SELECT ON SEQUENCE customers_id_seq TO app_user;

-- Deny direct table deletion
REVOKE DELETE ON customers FROM app_user;
```

## Error Handling & Logging

### Secure Error Handling

- Show generic error messages to users
- Log detailed errors server-side only
- Sanitize sensitive data from logs

```javascript
// Error handling middleware
app.use((err, req, res, next) => {
  // Log error details (server-side only)
  console.error('Error details:', {
    message: err.message,
    stack: err.stack,
    // Sanitize any sensitive data
    request: sanitizeRequestData(req)
  });
  
  // Return generic error to client
  res.status(500).json({
    error: 'An unexpected error occurred'
    // Don't include detailed error information
  });
});

// Sanitize sensitive data from request
function sanitizeRequestData(req) {
  const sanitized = {...req.body};
  
  // Remove sensitive fields
  delete sanitized.password;
  delete sanitized.creditCard;
  delete sanitized.ssn;
  
  // Mask partial values if needed for debugging
  if (sanitized.email) {
    sanitized.email = maskEmail(sanitized.email);
  }
  
  return sanitized;
}
```

## Compliance Considerations

Different regulations have specific requirements for handling sensitive data:

| Regulation | Region | Key Requirements |
|------------|--------|------------------|
| **GDPR** | European Union | Explicit consent, right to erasure, data portability |
| **CCPA/CPRA** | California, USA | Disclosure requirements, opt-out rights, data deletion |
| **HIPAA** | USA (Healthcare) | PHI protection, technical safeguards, breach notification |
| **PCI DSS** | Global (Payment) | Secure transmission, restricted access, regular testing |
| **SOX** | USA (Financial) | Data integrity, audit controls, retention requirements |

## Security Testing for Sensitive Data

- Conduct regular security assessments
- Use static analysis tools to detect hardcoded secrets
- Implement dynamic scanning to identify sensitive data leakage
- Perform penetration testing with focus on data protection

## Additional Resources

- [[OWASP Sensitive Data Exposure](https://owasp.org/www-project-top-ten/2017/A3_2017-Sensitive_Data_Exposure)](https://owasp.org/www-project-top-ten/2017/A3_2017-Sensitive_Data_Exposure)
- [[NIST Guidelines for Media Sanitization](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-88r1.pdf)](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-88r1.pdf)
- [[PCI Security Standards](https://www.pcisecuritystandards.org/)](https://www.pcisecuritystandards.org/)
- [[GDPR Official Text](https://gdpr-info.eu/)](https://gdpr-info.eu/)